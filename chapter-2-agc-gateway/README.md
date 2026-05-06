# Chapter 2: Gateway API with Application Gateway for Containers (External)

In this chapter, you'll configure **Application Gateway for Containers (AGC)** as a Gateway API implementation using an **external load balancer**. Traffic is accessible from the public internet.

## 🎯 Learning Objectives

- Deploy the ALB Controller for Application Gateway for Containers
- Create the ApplicationLoadBalancer custom resource
- Configure Gateway API resources with AGC
- Implement path-based routing to two different service versions
- Verify external accessibility

## 📚 Prerequisites

- Completed [Chapter 0: Setup and Prerequisites](../chapter-0-setup/README.md)
- AKS cluster with workload identity enabled
- Demo application deployed in the `demo` namespace
- ALB subnet created and delegated (`alb-subnet`)

## 🔄 Load Your Configuration

```powershell
# Load your lab configuration
. .\lab-config.ps1

# Verify workload identity is enabled
az aks show `
  --resource-group $RESOURCE_GROUP `
  --name $CLUSTER_NAME `
  --query "oidcIssuerProfile.enabled" -o tsv
```

Expected output: `true`

## 📖 Understanding Application Gateway for Containers

Application Gateway for Containers (AGC) is Azure's cloud-native Layer 7 load balancer for Kubernetes workloads. It uses the **ALB Controller** to watch for Gateway API resources and automatically provisions Azure networking infrastructure.

**Architecture:**

```
Internet → Public IP → AGC (Azure-managed) → AKS Pods
              ↑
    ALB Controller manages lifecycle
```

## 🔧 Step 1: Install the ALB Controller Add-on

Enable the ALB Controller add-on on the AKS cluster:

```powershell
az aks update `
  --resource-group $RESOURCE_GROUP `
  --name $CLUSTER_NAME `
  --enable-alb

Write-Host "⏳ Waiting for ALB controller to be ready..."
Start-Sleep -Seconds 60
```

Verify the ALB controller pods are running:

```powershell
kubectl get pods -n azure-alb-system

# Wait until all pods show Running
kubectl wait --for=condition=ready pod --all -n azure-alb-system --timeout=120s
```

## 🔑 Step 2: Configure Identity and Permissions

The ALB Controller needs permissions to manage AGC resources and join the ALB subnet:

```powershell
# Get the managed cluster resource group (MC_ resource group)
$MC_RESOURCE_GROUP = az aks show `
  --resource-group $RESOURCE_GROUP `
  --name $CLUSTER_NAME `
  --query "nodeResourceGroup" -o tsv

$MC_RESOURCE_GROUP_ID = az group show --name $MC_RESOURCE_GROUP --query id -o tsv

# Get the ALB controller managed identity principal ID
$ALB_IDENTITY_PRINCIPAL_ID = az identity list `
  --resource-group $MC_RESOURCE_GROUP `
  --query "[?starts_with(name, 'azure-alb-identity')].principalId" -o tsv

# If the identity was created with a different name pattern, try:
if (-not $ALB_IDENTITY_PRINCIPAL_ID) {
    $ALB_IDENTITY_PRINCIPAL_ID = az aks show `
      --resource-group $RESOURCE_GROUP `
      --name $CLUSTER_NAME `
      --query "ingressProfile.webAppRouting.identity.objectId" -o tsv
}

# Alternative: get from the alb-controller pod's service account
if (-not $ALB_IDENTITY_PRINCIPAL_ID) {
    $ALB_IDENTITY_PRINCIPAL_ID = az identity list `
      --resource-group $MC_RESOURCE_GROUP `
      --query "[?contains(name, 'alb')].principalId | [0]" -o tsv
}

Write-Host "ALB Identity Principal: $ALB_IDENTITY_PRINCIPAL_ID"

# Assign 'AppGw for Containers Configuration Manager' role to MC resource group
az role assignment create `
  --assignee-object-id $ALB_IDENTITY_PRINCIPAL_ID `
  --assignee-principal-type ServicePrincipal `
  --scope $MC_RESOURCE_GROUP_ID `
  --role "fbc52c3f-28ad-4303-a892-8a056630b8f1"

# Assign 'Network Contributor' role to the ALB subnet
az role assignment create `
  --assignee-object-id $ALB_IDENTITY_PRINCIPAL_ID `
  --assignee-principal-type ServicePrincipal `
  --scope $ALB_SUBNET_ID `
  --role "4d97b98b-1d4f-4787-a291-c67834d212e7"

Write-Host "✅ Role assignments created"
Write-Host "⏳ Waiting 30 seconds for role propagation..."
Start-Sleep -Seconds 30
```

## 🏗️ Step 3: Create the ApplicationLoadBalancer Resource

This Kubernetes custom resource tells the ALB Controller to provision an Application Gateway for Containers instance in Azure:

```powershell
# Create namespace for ALB infrastructure
kubectl create namespace alb-infra

# Create the ApplicationLoadBalancer resource
@"
apiVersion: alb.networking.azure.io/v1
kind: ApplicationLoadBalancer
metadata:
  name: agc-gateway
  namespace: alb-infra
spec:
  associations:
  - $ALB_SUBNET_ID
"@ | kubectl apply -f -

Write-Host "⏳ Provisioning Application Gateway for Containers (5-6 minutes)..."
```

## ✅ Step 4: Wait for AGC Provisioning

```powershell
# Watch the provisioning status
kubectl get applicationloadbalancer agc-gateway -n alb-infra -o yaml

# Wait until Deployment condition shows 'Ready'
# Check periodically:
$maxRetries = 20
$retryCount = 0
do {
    $status = kubectl get applicationloadbalancer agc-gateway -n alb-infra `
      -o jsonpath='{.status.conditions[?(@.type=="Deployment")].status}'
    Write-Host "Deployment status: $status (attempt $($retryCount + 1)/$maxRetries)"
    if ($status -eq "True") { break }
    Start-Sleep -Seconds 30
    $retryCount++
} while ($retryCount -lt $maxRetries)

if ($status -eq "True") {
    Write-Host "✅ Application Gateway for Containers is ready!"
} else {
    Write-Host "⚠️ AGC still provisioning. Check status with:"
    Write-Host "   kubectl get applicationloadbalancer agc-gateway -n alb-infra -o yaml"
}
```

## 🌐 Step 5: Create Gateway Resource

Create a Gateway that uses the AGC (via the `azure-alb-external` GatewayClass):

```powershell
@"
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: agc-external-gateway
  namespace: demo
  annotations:
    alb.networking.azure.io/alb-namespace: alb-infra
    alb.networking.azure.io/alb-name: agc-gateway
spec:
  gatewayClassName: azure-alb-external
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    allowedRoutes:
      namespaces:
        from: Same
"@ | kubectl apply -f -

# Wait for the gateway to get an IP
Write-Host "⏳ Waiting for external IP assignment..."
Start-Sleep -Seconds 60

# Get the external IP/FQDN
$AGC_FQDN = kubectl get gateway agc-external-gateway -n demo `
  -o jsonpath='{.status.addresses[0].value}'

Write-Host "AGC Frontend: $AGC_FQDN"
```

## 🛣️ Step 6: Create HTTPRoute for Path-Based Routing

Create an HTTPRoute that routes traffic to two different versions based on the URL path:

- `/v1/*` → app-v1 (Version 1)
- `/v2/*` → app-v2 (Version 2)
- `/` → Split 80/20 between v1 and v2 (canary pattern)

```powershell
@"
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: agc-demo-routing
  namespace: demo
spec:
  parentRefs:
  - name: agc-external-gateway
    namespace: demo
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /v1
    backendRefs:
    - name: app-v1
      port: 80
  - matches:
    - path:
        type: PathPrefix
        value: /v2
    backendRefs:
    - name: app-v2
      port: 80
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: app-v1
      port: 80
      weight: 80
    - name: app-v2
      port: 80
      weight: 20
"@ | kubectl apply -f -

# Verify route
kubectl get httproute agc-demo-routing -n demo
```

### Routing Rules Explained

| Path | Destination | Description |
|------|-------------|-------------|
| `/v1` | app-v1 | Always routes to Version 1 |
| `/v2` | app-v2 | Always routes to Version 2 |
| `/` | 80% v1, 20% v2 | Canary deployment pattern |

## 🧪 Step 7: Test the Routing (From the Internet)

Since AGC provides an external endpoint, you can test directly from your machine:

```powershell
# Get the gateway address
$AGC_FQDN = kubectl get gateway agc-external-gateway -n demo `
  -o jsonpath='{.status.addresses[0].value}'

Write-Host "Testing gateway at: http://$AGC_FQDN"

# Test V1 endpoint
Write-Host "`n--- Testing /v1 endpoint ---"
curl "http://$AGC_FQDN/v1/"

# Test V2 endpoint
Write-Host "`n--- Testing /v2 endpoint ---"
curl "http://$AGC_FQDN/v2/"

# Test traffic split on root path
Write-Host "`n--- Testing / endpoint (80/20 split) ---"
for ($i = 1; $i -le 10; $i++) {
    $response = curl -s "http://$AGC_FQDN/"
    Write-Host "Request $i : $response"
}
```

Expected results:
- `/v1/` → Always returns "Version 1 endpoint"
- `/v2/` → Always returns "Version 2 endpoint"
- `/` → Mostly returns "Hello from V1" (~80%), occasionally "Hello from V2" (~20%)

## 🔍 Step 8: Inspect AGC Status

```powershell
# Gateway status details
kubectl describe gateway agc-external-gateway -n demo

# HTTPRoute status
kubectl describe httproute agc-demo-routing -n demo

# ApplicationLoadBalancer status
kubectl describe applicationloadbalancer agc-gateway -n alb-infra

# ALB Controller logs (for troubleshooting)
kubectl logs -n azure-alb-system -l app=alb-controller --tail=20
```

## 🔄 Step 9: Experiment — Change Traffic Weights

Try adjusting the traffic split to simulate a canary rollout:

```powershell
# Update to 50/50 split
@"
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: agc-demo-routing
  namespace: demo
spec:
  parentRefs:
  - name: agc-external-gateway
    namespace: demo
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /v1
    backendRefs:
    - name: app-v1
      port: 80
  - matches:
    - path:
        type: PathPrefix
        value: /v2
    backendRefs:
    - name: app-v2
      port: 80
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: app-v1
      port: 80
      weight: 50
    - name: app-v2
      port: 80
      weight: 50
"@ | kubectl apply -f -

Write-Host "Traffic split updated to 50/50. Test again:"
Write-Host "  curl http://$AGC_FQDN/"
```

## 🎓 Summary

You have successfully:
- ✅ Installed the ALB Controller add-on
- ✅ Configured identity and permissions for AGC
- ✅ Provisioned an Application Gateway for Containers resource
- ✅ Created a Gateway with a public endpoint
- ✅ Configured path-based routing with HTTPRoute
- ✅ Implemented weighted traffic splitting (canary pattern)
- ✅ Verified traffic is accessible from the public internet

## 📝 Key Takeaways

- **AGC** is Azure's cloud-native L7 load balancer for containers
- The **ALB Controller** manages AGC lifecycle based on Kubernetes resources
- **GatewayClass `azure-alb-external`** creates public-facing gateways
- **HTTPRoute** works identically regardless of the gateway implementation
- Traffic weights enable canary deployments without service mesh complexity

## 🚀 Next Steps

- **[Chapter 3: Cleanup](../chapter-3-cleanup/README.md)** — Remove all lab resources

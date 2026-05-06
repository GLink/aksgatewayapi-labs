# Chapter 1: Gateway API with Istio Service Mesh (Internal)

In this chapter, you'll configure the **Istio service mesh add-on** as a Gateway API implementation using an **internal load balancer**. Traffic is only accessible from within the cluster's virtual network.

## 🎯 Learning Objectives

- Enable an internal Istio ingress gateway
- Configure Gateway API resources (Gateway + HTTPRoute)
- Implement path-based routing to two different service versions
- Verify internal-only accessibility

## 📚 Prerequisites

- Completed [Chapter 0: Setup and Prerequisites](../chapter-0-setup/README.md)
- AKS cluster with Istio add-on enabled
- Demo application deployed in the `demo` namespace

## 🔄 Load Your Configuration

```powershell
# Load your lab configuration
. .\lab-config.ps1

# Verify Istio is active
az aks show `
  --resource-group $RESOURCE_GROUP `
  --name $CLUSTER_NAME `
  --query "serviceMeshProfile.mode" -o tsv
```

Expected output: `Istio`

## 📖 Understanding Istio Gateway API

The AKS Istio add-on supports the Kubernetes Gateway API as a routing mechanism. When you enable an ingress gateway, Istio creates a load-balanced service that acts as the entry point. The Gateway API resources then define how traffic is routed to backend services.

**Architecture:**

```
Client (inside VNet) → Internal LB → Istio Ingress Gateway → HTTPRoute → Services
```

## 🔧 Step 1: Enable Internal Ingress Gateway

The AKS Istio add-on provides a managed command to enable an internal (private) ingress gateway:

```powershell
az aks mesh enable-ingress-gateway `
  --resource-group $RESOURCE_GROUP `
  --name $CLUSTER_NAME `
  --ingress-gateway-type internal

Write-Host "⏳ Waiting for internal ingress gateway to be ready..."
Start-Sleep -Seconds 30
```

## ✅ Step 2: Verify the Internal Gateway Service

```powershell
# Check the ingress gateway service
kubectl get svc aks-istio-ingressgateway-internal -n aks-istio-ingress

# Get the internal IP
$INTERNAL_IP = kubectl get svc aks-istio-ingressgateway-internal `
  -n aks-istio-ingress `
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}'

Write-Host "Internal Gateway IP: $INTERNAL_IP"
```

Expected: A `LoadBalancer` type service with a **private** IP address (e.g., `10.x.x.x`).

## 🌐 Step 3: Configure Gateway Resource

Create a Gateway resource that uses the Istio internal ingress gateway:

```powershell
@"
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: istio-internal-gateway
  namespace: demo
  annotations:
    networking.istio.io/service-type: ClusterIP
spec:
  gatewayClassName: istio
  listeners:
  - name: http
    protocol: HTTP
    port: 80
    allowedRoutes:
      namespaces:
        from: Same
"@ | kubectl apply -f -

# Verify gateway status
kubectl get gateway istio-internal-gateway -n demo
```

> **Note**: The `gatewayClassName: istio` tells Kubernetes to use the Istio implementation for this Gateway.

## 🛣️ Step 4: Create HTTPRoute for Path-Based Routing

Create an HTTPRoute that routes traffic to two different versions based on the URL path:

- `/v1/*` → app-v1 (Version 1)
- `/v2/*` → app-v2 (Version 2)
- `/` → Split 50/50 between v1 and v2

```powershell
@"
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: demo-routing
  namespace: demo
spec:
  parentRefs:
  - name: istio-internal-gateway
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

# Verify route
kubectl get httproute demo-routing -n demo
```

### Routing Rules Explained

| Path | Destination | Description |
|------|-------------|-------------|
| `/v1` | app-v1 | Always routes to Version 1 |
| `/v2` | app-v2 | Always routes to Version 2 |
| `/` | 50% v1, 50% v2 | Traffic split between both versions |

## 🧪 Step 5: Test the Routing (From Inside the Cluster)

Since this is an internal gateway, we need to test from within the cluster or VNet:

```powershell
# Get the gateway service IP
$GATEWAY_IP = kubectl get svc istio-internal-gateway -n demo `
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}'

Write-Host "Gateway IP: $GATEWAY_IP"

# Test from inside the cluster using a temporary pod
# Route to V1
Write-Host "`n--- Testing /v1 endpoint ---"
kubectl run curl-test --rm -i --restart=Never --image=curlimages/curl -n demo -- `
  curl -s "http://$GATEWAY_IP/v1/"

# Route to V2
Write-Host "`n--- Testing /v2 endpoint ---"
kubectl run curl-test2 --rm -i --restart=Never --image=curlimages/curl -n demo -- `
  curl -s "http://$GATEWAY_IP/v2/"

# Test traffic split on root path (run multiple times)
Write-Host "`n--- Testing / endpoint (traffic split) ---"
for ($i = 1; $i -le 6; $i++) {
    kubectl run "curl-split-$i" --rm -i --restart=Never --image=curlimages/curl -n demo -- `
      curl -s "http://$GATEWAY_IP/"
    Start-Sleep -Seconds 2
}
```

Expected results:
- `/v1/` → Always returns "Version 1 endpoint"
- `/v2/` → Always returns "Version 2 endpoint"
- `/` → Alternates between "Hello from V1" and "Hello from V2"

## 🔍 Step 6: Verify Internal-Only Access

Confirm the gateway is NOT accessible from the public internet:

```powershell
# This should time out or fail (internal IP not routable from internet)
Write-Host "Attempting to reach internal IP from outside (should fail)..."
Write-Host "Internal IP: $GATEWAY_IP"
Write-Host "This IP is only reachable from within the VNet."

# Verify the service type shows internal annotation
kubectl get svc aks-istio-ingressgateway-internal -n aks-istio-ingress -o yaml | Select-String "azure-load-balancer-internal"
```

## 📊 Step 7: Inspect Gateway Status

```powershell
# Detailed gateway status
kubectl describe gateway istio-internal-gateway -n demo

# HTTPRoute status (shows if routes are attached)
kubectl describe httproute demo-routing -n demo

# Istio ingress gateway pods
kubectl get pods -n aks-istio-ingress
```

## 🎓 Summary

You have successfully:
- ✅ Enabled the Istio internal ingress gateway on AKS
- ✅ Created a Gateway resource using the Gateway API
- ✅ Configured path-based routing with HTTPRoute
- ✅ Implemented traffic splitting (50/50) on the root path
- ✅ Verified traffic is only accessible internally

## 📝 Key Takeaways

- The **Istio add-on** provides a fully managed service mesh with Gateway API support
- **Internal gateways** use Azure Internal Load Balancers (private IPs)
- **HTTPRoute** supports path-based routing, header matching, and weighted traffic splitting
- The `gatewayClassName: istio` binds the Gateway to the Istio controller

## 🚀 Next Steps

- **[Chapter 2: AGC Gateway (External)](../chapter-2-agc-gateway/README.md)** — Set up an external gateway using Application Gateway for Containers
- **[Chapter 3: Cleanup](../chapter-3-cleanup/README.md)** — Remove all lab resources

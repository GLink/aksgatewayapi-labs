# Chapter 0: Setup and Prerequisites

In this chapter, you'll create an AKS cluster configured for both Gateway API implementations used in this lab.

## 📋 Prerequisites

### Required Tools

1. **Azure CLI** (version 2.56.0 or later)
   - Verify: `az --version`

2. **kubectl**
   - Verify: `kubectl version --client`

### Azure Requirements

- Active Azure subscription
- Permissions to create:
  - Resource Groups
  - AKS Clusters
  - Managed Identities
  - Virtual Networks / Subnets
  - Role Assignments

## 🎯 Learning Objectives

- Set up student-specific naming conventions
- Create an AKS cluster with Azure CNI and the Istio add-on enabled
- Verify cluster readiness for Gateway API labs

## 📝 Step 1: Set Your Student Initials

```powershell
# Set your initials (use 2-4 lowercase letters)
$STUDENT_INITIALS = "abc"  # CHANGE THIS to your initials

Write-Host "Your initials: $STUDENT_INITIALS"
```

## 📦 Step 2: Define Resource Names

```powershell
$LOCATION = "swedencentral"
$RESOURCE_GROUP = "rg-gwapi-lab-$STUDENT_INITIALS"
$CLUSTER_NAME = "aks-gwapi-$STUDENT_INITIALS"
$VNET_NAME = "vnet-gwapi-$STUDENT_INITIALS"

Write-Host "Resource Configuration:"
Write-Host "  Location: $LOCATION"
Write-Host "  Resource Group: $RESOURCE_GROUP"
Write-Host "  Cluster Name: $CLUSTER_NAME"
Write-Host "  VNet Name: $VNET_NAME"
```

## 🔐 Step 3: Login to Azure

```powershell
az login

# Set subscription if needed
# az account set --subscription "YOUR-SUBSCRIPTION-ID"

az account show --query "{Name:name, SubscriptionId:id}" --output table
```

## 🏗️ Step 4: Create Resource Group

```powershell
az group create `
  --name $RESOURCE_GROUP `
  --location $LOCATION

Write-Host "✅ Resource group created: $RESOURCE_GROUP"
```

## 🌐 Step 5: Create Virtual Network

We create a VNet with two subnets:
- **aks-subnet** — for AKS nodes
- **alb-subnet** — for Application Gateway for Containers (Chapter 2)

```powershell
# Create VNet
az network vnet create `
  --resource-group $RESOURCE_GROUP `
  --name $VNET_NAME `
  --address-prefix "10.0.0.0/16" `
  --location $LOCATION

# Create AKS subnet
az network vnet subnet create `
  --resource-group $RESOURCE_GROUP `
  --vnet-name $VNET_NAME `
  --name "aks-subnet" `
  --address-prefixes "10.0.0.0/22"

# Create ALB subnet (for AGC) with delegation
az network vnet subnet create `
  --resource-group $RESOURCE_GROUP `
  --vnet-name $VNET_NAME `
  --name "alb-subnet" `
  --address-prefixes "10.0.4.0/24" `
  --delegations "Microsoft.ServiceNetworking/trafficControllers"

# Get subnet IDs
$AKS_SUBNET_ID = az network vnet subnet show `
  --resource-group $RESOURCE_GROUP `
  --vnet-name $VNET_NAME `
  --name "aks-subnet" `
  --query id -o tsv

$ALB_SUBNET_ID = az network vnet subnet show `
  --resource-group $RESOURCE_GROUP `
  --vnet-name $VNET_NAME `
  --name "alb-subnet" `
  --query id -o tsv

Write-Host "✅ VNet created with AKS and ALB subnets"
```

## ☸️ Step 6: Create AKS Cluster

We create an AKS cluster with:
- Azure CNI Overlay networking
- Istio service mesh add-on enabled
- OIDC issuer and workload identity (for AGC)

```powershell
az aks create `
  --resource-group $RESOURCE_GROUP `
  --name $CLUSTER_NAME `
  --location $LOCATION `
  --node-count 3 `
  --node-vm-size Standard_D4s_v5 `
  --network-plugin azure `
  --network-plugin-mode overlay `
  --vnet-subnet-id $AKS_SUBNET_ID `
  --enable-oidc-issuer `
  --enable-workload-identity `
  --enable-azure-service-mesh `
  --enable-gateway-api `
  --generate-ssh-keys

Write-Host "⏳ AKS cluster creation in progress (this takes 5-10 minutes)..."
```

### Cluster Configuration Explained

| Parameter | Purpose |
|-----------|---------|
| `--network-plugin azure --network-plugin-mode overlay` | Azure CNI Overlay for flexible networking |
| `--enable-azure-service-mesh` | Enables the managed Istio add-on (control plane) |
| `--enable-gateway-api` | Installs managed Gateway API CRDs (Gateway, HTTPRoute, etc.) |
| `--enable-oidc-issuer` | Required for workload identity (AGC) |
| `--enable-workload-identity` | Required for ALB Controller identity |
| `--vnet-subnet-id` | Places nodes in our custom VNet |

### Alternative: Enable on an Existing Cluster

If you already have an AKS cluster and want to enable the required features:

```powershell
# Enable Istio service mesh
az aks mesh enable `
  --resource-group $RESOURCE_GROUP `
  --name $CLUSTER_NAME

# Enable Gateway API CRDs
az aks update `
  --resource-group $RESOURCE_GROUP `
  --name $CLUSTER_NAME `
  --enable-gateway-api

# Enable workload identity (if not already enabled)
az aks update `
  --resource-group $RESOURCE_GROUP `
  --name $CLUSTER_NAME `
  --enable-oidc-issuer `
  --enable-workload-identity

Write-Host "⏳ Cluster update in progress (this may take a few minutes)..."
```

> **Note**: If your existing cluster does not use Azure CNI Overlay or is not in a custom VNet with an ALB subnet, you will need to create the ALB subnet separately (see Step 5 above) or skip Chapter 2 (AGC).

## 🔌 Step 7: Configure kubectl Access

```powershell
az aks get-credentials `
  --resource-group $RESOURCE_GROUP `
  --name $CLUSTER_NAME `
  --overwrite-existing

Write-Host "✅ kubectl configured for cluster: $CLUSTER_NAME"
```

## ✅ Step 8: Verify Cluster and Istio

```powershell
# Check nodes
kubectl get nodes -o wide

# Verify Istio control plane is running
kubectl get pods -n aks-istio-system

# Check Istio is installed
az aks show `
  --resource-group $RESOURCE_GROUP `
  --name $CLUSTER_NAME `
  --query "serviceMeshProfile" -o json
```

Expected output:
- 3 nodes in "Ready" state
- Istio control plane pods (`istiod`) running in `aks-istio-system`
- Service mesh profile shows `mode: Istio`

## 🚀 Step 9: Deploy Demo Application

We'll deploy a simple NGINX-based application with two versions to demonstrate traffic routing in both chapters.

```powershell
# Create namespace for demo apps
kubectl create namespace demo

# Deploy version 1 (returns "Hello from V1")
@"
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-v1
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-app
      version: v1
  template:
    metadata:
      labels:
        app: demo-app
        version: v1
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        volumeMounts:
        - name: html
          mountPath: /usr/share/nginx/html
      initContainers:
      - name: setup
        image: busybox
        command: ['sh', '-c', 'echo "Hello from V1 - Pod: $HOSTNAME" > /html/index.html && mkdir -p /html/v1 && echo "Version 1 endpoint" > /html/v1/index.html']
        volumeMounts:
        - name: html
          mountPath: /html
      volumes:
      - name: html
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: app-v1
  namespace: demo
spec:
  selector:
    app: demo-app
    version: v1
  ports:
  - port: 80
    targetPort: 80
"@ | kubectl apply -f -

# Deploy version 2 (returns "Hello from V2")
@"
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-v2
  namespace: demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-app
      version: v2
  template:
    metadata:
      labels:
        app: demo-app
        version: v2
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        volumeMounts:
        - name: html
          mountPath: /usr/share/nginx/html
      initContainers:
      - name: setup
        image: busybox
        command: ['sh', '-c', 'echo "Hello from V2 - Pod: $HOSTNAME" > /html/index.html && mkdir -p /html/v2 && echo "Version 2 endpoint" > /html/v2/index.html']
        volumeMounts:
        - name: html
          mountPath: /html
      volumes:
      - name: html
        emptyDir: {}
---
apiVersion: v1
kind: Service
metadata:
  name: app-v2
  namespace: demo
spec:
  selector:
    app: demo-app
    version: v2
  ports:
  - port: 80
    targetPort: 80
"@ | kubectl apply -f -

# Wait for pods to be ready
kubectl wait --for=condition=ready pod -l app=demo-app -n demo --timeout=120s

# Verify
kubectl get pods -n demo
kubectl get svc -n demo
```

## 📊 Step 10: Save Your Configuration

```powershell
@"
# Gateway API Lab Configuration for student: $STUDENT_INITIALS
`$STUDENT_INITIALS = "$STUDENT_INITIALS"
`$LOCATION = "$LOCATION"
`$RESOURCE_GROUP = "$RESOURCE_GROUP"
`$CLUSTER_NAME = "$CLUSTER_NAME"
`$VNET_NAME = "$VNET_NAME"
`$AKS_SUBNET_ID = "$AKS_SUBNET_ID"
`$ALB_SUBNET_ID = "$ALB_SUBNET_ID"

Write-Host "Configuration loaded for student: `$STUDENT_INITIALS"
"@ | Set-Content -Path .\lab-config.ps1

Write-Host "✅ Configuration saved to lab-config.ps1"
Write-Host "   Load it in future sessions with: . .\lab-config.ps1"
```

## 🎓 Summary

You have successfully:
- ✅ Created a VNet with AKS and ALB subnets
- ✅ Deployed an AKS cluster with Istio and workload identity
- ✅ Deployed a demo application with two versions
- ✅ Verified cluster readiness

## 🚀 Next Steps

Choose your path:
- **[Chapter 1: Istio Gateway (Internal)](../chapter-1-istio-gateway/README.md)** — Set up internal routing with the Istio add-on
- **[Chapter 2: AGC Gateway (External)](../chapter-2-agc-gateway/README.md)** — Set up external routing with Application Gateway for Containers

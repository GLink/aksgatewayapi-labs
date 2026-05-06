# Chapter 3: Cleanup

Remove all resources created during this lab.

## 🗑️ Remove Kubernetes Resources

```powershell
# Load configuration
. .\lab-config.ps1

# Delete HTTPRoutes and Gateways
kubectl delete httproute --all -n demo
kubectl delete gateway --all -n demo

# Delete AGC resources
kubectl delete applicationloadbalancer agc-gateway -n alb-infra 2>$null
kubectl delete namespace alb-infra 2>$null

# Delete demo application
kubectl delete namespace demo

Write-Host "✅ Kubernetes resources removed"
```

## 🗑️ Disable Add-ons

```powershell
# Disable Istio internal ingress gateway
az aks mesh disable-ingress-gateway `
  --resource-group $RESOURCE_GROUP `
  --name $CLUSTER_NAME `
  --ingress-gateway-type internal

Write-Host "✅ Istio internal ingress gateway disabled"
```

## 🗑️ Delete All Azure Resources

**⚠️ WARNING: This deletes EVERYTHING including the AKS cluster!**

```powershell
# Delete the entire resource group
az group delete `
  --name $RESOURCE_GROUP `
  --yes `
  --no-wait

Write-Host "🗑️ Resource group deletion initiated: $RESOURCE_GROUP"
Write-Host "   This runs in the background and may take a few minutes."
```

## ✅ Verify Cleanup

```powershell
# Check if resource group still exists (should eventually show nothing)
az group show --name $RESOURCE_GROUP --query "properties.provisioningState" -o tsv 2>$null

# Clean up local config
Remove-Item .\lab-config.ps1 -ErrorAction SilentlyContinue
Write-Host "✅ Local configuration file removed"
```

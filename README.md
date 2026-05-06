# Gateway API in AKS - Hands-on Lab (PowerShell)

This lab explores the **Kubernetes Gateway API** on Azure Kubernetes Service using two different implementations:

1. **Istio Service Mesh Add-on** — Internal load balancer for in-cluster/VNet traffic
2. **Application Gateway for Containers (AGC)** — External load balancer for public traffic

Both sections deploy a demo application with traffic routing to two different endpoints.

## 📚 Chapters

| # | Chapter | Description | Link |
|---|---------|-------------|------|
| 0 | Setup and Prerequisites | Create AKS cluster with required features | [README](./chapter-0-setup/README.md) |
| 1 | Istio Gateway (Internal) | Enable Istio add-on, deploy internal gateway with routing | [README](./chapter-1-istio-gateway/README.md) |
| 2 | AGC Gateway (External) | Deploy Application Gateway for Containers with public routing | [README](./chapter-2-agc-gateway/README.md) |
| 3 | Cleanup | Remove all lab resources | [README](./chapter-3-cleanup/README.md) |

## 🔧 Requirements

- **PowerShell 7+** (Windows PowerShell or PowerShell Core)
- **Azure CLI** (`az`) version 2.56.0 or later
- **kubectl**
- Active Azure subscription with permissions to create AKS, networking, and managed identity resources

## 🚀 Getting Started

Start with **[Chapter 0: Setup and Prerequisites](./chapter-0-setup/README.md)** and then choose either or both gateway implementations.

> **Note**: Chapters 1 and 2 are independent — you can complete them in any order or skip one entirely.

## 📖 Background: What is the Gateway API?

The [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/) is the next-generation standard for managing traffic routing in Kubernetes, designed to replace the Ingress resource with a more expressive, role-oriented model.

Key concepts:
- **GatewayClass** — Defines the controller implementation (Istio, AGC, etc.)
- **Gateway** — Represents the load balancer / entry point
- **HTTPRoute** — Defines routing rules (path-based, header-based, traffic splitting)

## 🆚 Istio vs AGC Comparison

| Feature | Istio Add-on | Application Gateway for Containers |
|---------|-------------|-----------------------------------|
| Load Balancer | Internal (private IP) | External (public IP) |
| Management | AKS-managed Istio control plane | Azure ALB Controller |
| Gateway API Support | Via Istio's implementation | Native Azure implementation |
| Use Case | East-west + internal north-south | External north-south traffic |
| Additional Features | mTLS, observability, traffic policies | WAF integration, SSL offload |

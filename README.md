# Using Azure Key Vault Provider with Secrets Store CSI Driver in AKS

## 📌 Overview
This guide explains how to use **Azure Key Vault** with the **Secrets Store CSI Driver** in an **Azure Kubernetes Service (AKS)** cluster.  
It helps you **securely fetch secrets, keys, and certificates** from Azure Key Vault into your Kubernetes workloads without storing them in plaintext.

---

## 🔑 Key Components

### 1. Azure Kubernetes Service (AKS)
- Managed Kubernetes service on Azure.
- Runs your containerized workloads.

### 2. Container Storage Interface (CSI)
- Standard API for Kubernetes to integrate external storage systems.
- CSI drivers allow plugins to connect external services like Key Vault.

### 3. Secrets Store CSI Driver
- A CSI driver that mounts secrets from external vaults into pods.
- Supported providers: Azure Key Vault, AWS Secrets Manager, GCP Secret Manager.
- Benefits:
  - Secrets aren’t stored in etcd.
  - They are mounted dynamically in pods.
  - Supports secret rotation.

### 4. Azure Key Vault
- Secure storage for:
  - **Secrets** (passwords, tokens, API keys)
  - **Keys** (encryption keys, RSA)
  - **Certificates** (TLS/SSL)
- Provides centralized management and auditing.

### 5. Azure Key Vault Provider for CSI Driver
- Plugin for the CSI driver to connect with Azure Key Vault.
- Fetches secrets directly from Key Vault into Kubernetes pods.

### 6. Managed Identity
- Azure AD identity automatically managed by Azure.
- Allows AKS to access Key Vault **without credentials**.
- Types:
  - **System-assigned**: tied to a resource.
  - **User-assigned**: reusable across resources.

### 7. Service Principal
- Azure AD application identity (older method).
- Requires manual secret or certificate management.
- Managed Identity is now preferred.

### 8. Azure RBAC (Role-Based Access Control)
- Controls access to Azure resources.
- AKS’s managed identity needs the **Key Vault Secrets User** role.

### 9. SecretProviderClass
- A Kubernetes **Custom Resource**.
- Defines:
  - Which Key Vault to connect to
  - Which secrets/keys/certs to fetch
  - How to expose them inside pods

### 10. Pod Volume Mounts (CSI Volumes)
- Kubernetes volumes where secrets are mounted.
- Example: `/mnt/secrets/` inside the container.

---

## ⚙️ How It Works (Flow)

1. You create an AKS cluster.  
2. Install the **Secrets Store CSI Driver** and the **Azure Key Vault provider**.  
3. Assign a **Managed Identity** to the cluster or node pool.  
4. Give the identity permissions (RBAC) to read Key Vault secrets.  
5. Define a **SecretProviderClass** in Kubernetes.  
6. Mount the CSI volume in your Pod/Deployment.  
7. The pod retrieves secrets from Key Vault at runtime.  
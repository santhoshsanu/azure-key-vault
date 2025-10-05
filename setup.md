# AKS Setup with Azure Key Vault Integration (Using CLI)

This guide walks through setting up an Azure Kubernetes Service (AKS) cluster with Azure Key Vault integration using the Secrets Store CSI Driver and Workload Identity.

---

## 1. Create Azure Resource Group

```bash
az group create --name keyvault-demo --location eastus
```

---

## 2. Create AKS Cluster (with Key Vault Integration)

Create an AKS cluster with Key Vault CSI Driver and Workload Identity enabled:

```bash
az aks create --name keyvault-demo-cluster -g test-rg   --node-count 1   --enable-addons azure-keyvault-secrets-provider   --enable-oidc-issuer --enable-workload-identity
```

Get AKS credentials:

```bash
az aks get-credentials --resource-group test-rg --name keyvault-demo-cluster
```

Verify Secrets Store CSI Driver pods:

```bash
kubectl get pods -n kube-system -l 'app in (secrets-store-csi-driver,secrets-store-provider-azure)' -o wide
```

---

## 3. Create Key Vault with Azure RBAC Enabled

```bash
az keyvault create -n aks-demo-sanu -g test-rg -l eastus --enable-rbac-authorization
```

---

## 4. Configure Workload Identity

Set environment variables:

```bash
export SUBSCRIPTION_ID=<subscription-id>
export RESOURCE_GROUP=test-rg
export UAMI=azurekeyvaultsecretsprovider-keyvault-demo-cluster
export KEYVAULT_NAME=aks-demo-sanu
export CLUSTER_NAME=keyvault-demo-cluster

az account set --subscription $SUBSCRIPTION_ID
```

Create User Assigned Managed Identity:

```bash
az identity create --name $UAMI --resource-group $RESOURCE_GROUP
```

Export required values:

```bash
export USER_ASSIGNED_CLIENT_ID="$(az identity show -g $RESOURCE_GROUP --name $UAMI --query 'clientId' -o tsv)"
export IDENTITY_TENANT=$(az aks show --name $CLUSTER_NAME --resource-group $RESOURCE_GROUP --query identity.tenantId -o tsv)
export KEYVAULT_SCOPE=$(az keyvault show --name $KEYVAULT_NAME --query id -o tsv)
```

Grant Key Vault access:

```bash
az role assignment create --role "Key Vault Administrator" --assignee $USER_ASSIGNED_CLIENT_ID --scope $KEYVAULT_SCOPE
```

---

## 5. Create k8s Service Account for Workload Identity

```bash
export AKS_OIDC_ISSUER="$(az aks show --resource-group $RESOURCE_GROUP --name $CLUSTER_NAME --query "oidcIssuerProfile.issuerUrl" -o tsv)"
export SERVICE_ACCOUNT_NAME="workload-identity-sa"
export SERVICE_ACCOUNT_NAMESPACE="default"
```

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ServiceAccount
metadata:
  annotations:
    azure.workload.identity/client-id: ${USER_ASSIGNED_CLIENT_ID}
  name: ${SERVICE_ACCOUNT_NAME}
  namespace: ${SERVICE_ACCOUNT_NAMESPACE}
EOF
```

---

## 6. Setup Federated Identity

```bash
export FEDERATED_IDENTITY_NAME="aksfederatedidentity"

az identity federated-credential create   --name $FEDERATED_IDENTITY_NAME   --identity-name $UAMI   --resource-group $RESOURCE_GROUP   --issuer ${AKS_OIDC_ISSUER}   --subject system:serviceaccount:${SERVICE_ACCOUNT_NAMESPACE}:${SERVICE_ACCOUNT_NAME}
```

---

## 7. Create SecretProviderClass

```bash
cat <<EOF | kubectl apply -f -
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: azure-kvname-wi
spec:
  provider: azure
  parameters:
    usePodIdentity: "false"
    clientID: "${USER_ASSIGNED_CLIENT_ID}"
    keyvaultName: ${KEYVAULT_NAME}
    cloudName: ""
    objects:  |
      array:
        - |
          objectName: mysecret
          objectType: secret
          objectVersion: ""
        - |
          objectName: key1
          objectType: key
          objectVersion: ""
    tenantId: "${IDENTITY_TENANT}"
EOF
```

---

## 8. Deploy Test Pod & Verify Secret Access

Deploy sample pod:

```bash
cat <<EOF | kubectl apply -f -
kind: Pod
apiVersion: v1
metadata:
  name: busybox-secrets-store-inline-wi
  labels:
    azure.workload.identity/use: "true"
spec:
  serviceAccountName: "workload-identity-sa"
  containers:
    - name: busybox
      image: registry.k8s.io/e2e-test-images/busybox:1.29-4
      command:
        - "/bin/sleep"
        - "10000"
      volumeMounts:
      - name: secrets-store01-inline
        mountPath: "/mnt/secrets-store"
        readOnly: true
  volumes:
    - name: secrets-store01-inline
      csi:
        driver: secrets-store.csi.k8s.io
        readOnly: true
        volumeAttributes:
          secretProviderClass: "azure-kvname-wi"
EOF
```

Check secrets:

```bash
kubectl exec busybox-secrets-store-inline-wi -- ls /mnt/secrets-store/
kubectl exec busybox-secrets-store-inline-wi -- cat /mnt/secrets-store/my-secret
```
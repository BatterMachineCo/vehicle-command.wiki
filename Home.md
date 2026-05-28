# Vehicle Command Deployment Manual

This page explains why Vehicle Command is managed in a separate repository and how to deploy it using GitHub Actions.

---

## 1) Why we created a separate repository
- To integrate **Kubernetes automated deployments** (CI/CD) more cleanly.
- When adding a new deployment target, the process is simple:
  - Add a new **workflow file** (reuse an existing template) with minimal changes.

---

## 2) Deployment status
- Global: `vehicle-command.drev.ai`
- China: `vehicle-command.drev.asia`
- Test: `vehicle-command.drev.kr` (deployed to a separate test cluster - 'test-telemetry') -> Disable since it is not currently in use

---

## 3) Requirements

### Infrastructure
- **Azure Kubernetes Cluster** (target Kubernetes cluster for deployment)
- **Azure Container Registry (ACR)** (container image registry)

### Dependencies
- **API** and **Telemetry** services deployed in the same domain/environment

### SSL / TLS
- SSL certificate files for the target domain: `tls.crt`, `tls.key`
  - After issuing the certificate, it must be registered as a Kubernetes Secret
  - Reference: [SSL issuance/update guide](https://github.com/BatterMachineCo/drev-k8s-system/wiki/9.-Secret-%EA%B4%80%EB%A6%AC-(SSL,-Key))

### Tesla Private Key

The Tesla Private Key must exist in the same namespace as tesla-key-secret under the name private_key.
---

## 4) Deployment method (GitHub Actions)

### 4.1 Reuse existing workflows
- In the Vehicle Command repository, check the existing workflows:
  - https://github.com/BatterMachineCo/vehicle-command (see `.github/workflows/`)

<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/35c9e126-c029-4fce-8b44-9a2296890f78" />

---

### 4.2 Add a new deployment to an existing cluster
To add another deployment target in the same cluster:
1. Copy an existing workflow file.
2. Update only the values needed for your deployment:
   - `DEPLOYMENT_MANIFEST_PATH`
   - `NAMESPACE`
3. Commit and push to `main` (or run manually via `workflow_dispatch`).

Example workflow environment section:
    on:
      push:
        branches: [main]
      workflow_dispatch:

    env:
      ACR_RESOURCE_GROUP: drev-kube-kr
      AZURE_CONTAINER_REGISTRY: drevkubeacr
      CONTAINER_NAME: vehicle-command-proxy
      CLUSTER_NAME: drev-kube-kr
      CLUSTER_RESOURCE_GROUP: drev-kube-kr
      CLUSTER_RESOURCE_TYPE: Microsoft.ContainerService/managedClusters
      DEPLOYMENT_MANIFEST_PATH: ./manifests/china
      DOCKER_FILE: ./Dockerfile
      BUILD_CONTEXT_PATH: ./
      NAMESPACE: drev-china
      ENABLENAMESPACECREATION: false
      AUTH_TYPE: SERVICE_PRINCIPAL

---

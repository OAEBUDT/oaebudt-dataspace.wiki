# OAEBUDT Dataspace Administration Guide

This guide provides administrators with a comprehensive overview of the **OAEBUDT Dataspace** infrastructure, deployment, and operational procedures. It covers the core components, architectural structure, and key deployment strategies, enabling effective management and troubleshooting.

> **Prerequisite:** Familiarity with cloud infrastructure (especially AWS), Kubernetes, Helm, Terraform, and DevOps practices is recommended.

## Project Structure

The repository is organized as follows:

- **[`connector/`](https://github.com/OAEBUDT/oaebudt-dataspace/tree/develop/connector)**  
  Contains the Eclipse Dataspace Connector setup and custom extensions.  
  Packaged as a Helm chart for streamlined deployment and management in Kubernetes.

- **[`infrastructure/`](https://github.com/OAEBUDT/oaebudt-dataspace/tree/develop/infrastructure)**  
  Includes Terraform modules and configuration files for provisioning AWS infrastructure.  
  Follows modular, reusable, and environment-specific patterns for maintainability.

- **[`docs/`](https://github.com/OAEBUDT/oaebudt-dataspace/tree/develop/infrastructure/docs/)**  
  Documentation assets, including architecture diagrams and guides.

## Infrastructure Architecture & Administration

OAEBUDT Dataspace is designed to be technology-agnostic, supporting multiple implementations.  
This deployment uses an **Amazon EKS cluster** to host technical components. Worker nodes are placed in private subnets for security.

![EKS Architecture](https://github.com/OAEBUDT/oaebudt-dataspace/blob/main/docs/OAEBUDT%20Infrastructure%20architecture.png)

**Key Points:**
- Infrastructure is provisioned using Terraform modules.
- Networking, IAM, and storage are managed as code.
- Private subnets enhance security for worker nodes.

For detailed provisioning and administration steps, see [infrastructure/README.md](https://github.com/OAEBUDT/oaebudt-dataspace/blob/develop/infrastructure/README.md).

## Deployment Architecture & Administration

The [deployment architecture diagram](https://github.com/OAEBUDT/oaebudt-dataspace/blob/develop/docs/PoC-AWS-Deployment-architecture.png) illustrates component deployment on EKS.

- **Dataspace Connector:**  
  Deploy using the Helm chart in `connector/charts/oaebudt-connector/` for each pilot partner.

- **DID Issuer:**  
  Deploy using the chart in `connector/charts/oaebudt-issuer/`.

For Helm chart structure and deployment process, refer to [connector/README.md](https://github.com/OAEBUDT/oaebudt-dataspace/blob/develop/connector/README.md).

---

## Continuous Integration & Continuous Deployment

### Continuous Integration

- **GitHub Actions** automate build and test processes.
- Workflows are in `.github/workflows/`:
  - `connector-build.yml`: Builds and pushes connector images to AWS ECR.
  - `connector-pr-validation.yml`: Runs unit and end-to-end tests on pull requests.

> **Tip:** GitHub OIDC is used for secure authentication with AWS ECR.  
> See configuration in `infrastructure/base/`.

### Continuous Deployment

- **Argo CD** (configured in `infrastructure/argocd/`) automates deployment to EKS.
- On new connector builds in ECR, Argo CD updates deployments in:
  - The **sandbox connectors** and The **partner connectors** are defined in `infrastructure/argocd/applications.tf`

## How to Add a New Connector

Follow these steps to deploy a new connector:

### 1. Define Helm Values File

- Create a new encrypted **Helm values file** in:  
  `connector/charts/oaebudt-connector/values/`
- Encrypt using [SOPS](https://github.com/getsops/sops?tab=readme-ov-file#encrypting-using-age) with the **Age plugin**.
- The private Age key is stored in AWS Secrets Manager:  
  `dev-oaebudt-ds-eks-helm-secret-age-key`

**Encrypt:**
```bash
sops --encrypt --age <public-key> -i values-<release-name>-enc.yaml
```
**Decrypt:**
```bash
sops --decrypt values-<release-name>-enc.yaml > values-<release-name>.yaml
```
> Ensure SOPS is configured with the correct Age keys.

- Define DID Verifiable Credentials in the values file.  
  See: [EDC Credential Issuance Guide](https://github.com/eclipse-edc/MinimumViableDataspace/tree/main?tab=readme-ov-file#103-credential-issuance)

### 2. Update Vault Configuration

Add the new connector namespace to `infrastructure/eks/vault.tf`:

```hcl
vault_servers_namespaces = [
  // ...existing namespaces...
  "<new-namespace>"
]
```
> This provisions a DynamoDB database for the new connector's vault.

### 3. Update Argo CD Applications

Add the new connector namespace to `infrastructure/argocd/applications.tf` to enable automatic deployment.

## EKS Cluster Administration

- Manage connectors using `kubectl` in the EKS cluster.
- The **sandbox environment** includes two connectors in the `sandbox` namespace:
  - `publisher`
  - `recipient`

**Useful commands:**
```bash
kubectl get pods -n <namespace>
kubectl logs <pod-name> -n <namespace>
kubectl rollout restart deployment <deployment-name> -n <namespace>
```


## References & Further Reading

- [OAEBUDT Dataspace GitHub Repository](https://github.com/OAEBUDT/oaebudt-dataspace)
- [MinimumViableDataspace](https://github.com/eclipse-edc/MinimumViableDataspace)
- [Helm Documentation](https://helm.sh/docs/)
- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Argo CD Documentation](https://argo-cd.readthedocs.io/en/stable/)
- [SOPS Documentation](https://github.com/getsops/sops)


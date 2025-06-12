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

![EKS Architecture](https://github.com/user-attachments/assets/96d3959c-8a0d-407a-867c-dc0b6dfb44fd)

**Key Points:**
- Infrastructure is provisioned using Terraform modules.
- Networking, IAM, and storage are managed as code.
- Private subnets enhance security for worker nodes.

For detailed provisioning and administration steps, see [infrastructure/README.md](https://github.com/OAEBUDT/oaebudt-dataspace/blob/develop/infrastructure/README.md).

## Deployment Architecture & Administration

The [deployment architecture diagram](https://github.com/OAEBUDT/oaebudt-dataspace/blob/develop/docs/PoC-AWS-Deployment-architecture.png) illustrates component deployment on EKS.

- **Connector:**  
  Deploy using the Helm chart in `connector/charts/oaebudt-connector/` for each pilot partner.

- **DID Issuer:**  
  Deploy using the chart in `connector/charts/oaebudt-issuer/`.

For Helm chart structure and deployment process, refer to [connector/README.md](https://github.com/OAEBUDT/oaebudt-dataspace/blob/develop/connector/README.md).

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
- The pair Age key are stored in AWS Secrets Manager:  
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

```hcl
oaebudt_connector_release_names = [
  // ...existing namespaces...
  "<new-namespace>"
  ]
```

## Identity provision

This section describes how to add users to the identity provider component, **Keycloak**.

As mentioned in the [User Guide](https://github.com/OAEBUDT/oaebudt-dataspace/wiki/User-guide#authentication-and-token-retrieval), each participant has its own Keycloak instance. To provision additional users, the administrator must access the relevant Keycloak instance using administrative credentials.

**Important:** The Think-it team should share the admin credentials with the coordinating office.

The following information is required to add a new user:

* Username – A unique identifier for the user (used for login)
* Password – The user's secure login password
* Email – A valid email address associated with the user
* First Name
* Last Name

**How to Add a User in Keycloak**

**Login as Admin**

Login with the admin user at:

```bash
https://<participant-domain-name>/admin/master/console/#/<participant-realm>
```
> You need to replace `<participant-domain-name>` and `<participant-realm>` with the appropriate values.

> Note: You may see a message stating:
> "You are logged in as a temporary admin user. To harden security, create a permanent admin account and delete the temporary one."
> This message can be safely ignored. The current admin account is stable and functional for configuration purposes.

**Navigate to the Users Section**

After successfully logging in with your admin credentials:

1. In the left sidebar, click **Users**.

**Add a New User**

1. Click the **Add user** button (blue).
2. Fill out the following fields:
   - Username
   - Email
   - First name
   - Last name
3. Click **Create**.

**Set the User's Password**

1. You'll be redirected to the User Details page.
2. Click on the **Credentials** tab.
3. Click **Set password**.
4. Enter the desired password.
5. Disable the **Temporary** option.
6. Click **Save password** (blue button then red button).

**User Access**

The user can now log in using their credentials and interact with the connectors and APIs.

**Test access** by following the [token retrieval guide](https://github.com/OAEBUDT/oaebudt-dataspace/wiki/User-guide#token-retrieval-using-curl-and-jq), replacing the example credentials with the newly created user's:  

```bash
curl -X POST 'https://<your-dataspace-domain-name>/realms/<realm-name>/protocol/openid-connect/token' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=password' \
  -d 'client_id=<your-client-id>' \
  -d 'client_secret=<your-client-secret>' \
  -d 'username=<your-username>' \
  -d 'password=<your-password>' | jq
```
> **Important:**
> The `client_id` and `client_secret` are shared across all participant users.
> They are linked to the participant realm or instance, not to any specific user.

## Sandbox Environment

The **Sandbox environment** is an *isolated dataspace* designed to provide a safe and controlled setting for testing and demonstration purposes. It includes two connectors—**Publisher** and **Recipient**—that use the same technology stack as the **OAEBUDT participants' dataspaces** (production environments).

**Purpose**

This environment allows users to experiment and validate their integrations **before** start using their own connectors in a live setting. It helps ensure compatibility, troubleshoot issues, and build confidence in the OAEBUDT data space platform.

**Getting Started (Recommended)**

* **Create user accounts** for those who will use the Sandbox environment. The Coordinating Office should create a user either on the **Publisher** connector or the **Recipient** connector of the Sandbox environment. Refer to the documentation on provisioning identities for detailed instructions on setting this up.  
* **Begin testing** in the Sandbox environment with these configured identities, simulating real-world data exchange scenarios.

You can fully test both **Publisher** and **Recipient** roles and explore the interaction workflows between them.

> **Note:**  
> Apart from being isolated from production, the Sandbox environment mirrors the exact setup and functionality of a participant’s connector in the OAEBUDT dataspace. This means all instructions in the [User Guide](https://github.com/OAEBUDT/oaebudt-dataspace/wiki) and the Identity Configuration Guide apply equally here.

## References & Further Reading

- [OAEBUDT Dataspace GitHub Repository](https://github.com/OAEBUDT/oaebudt-dataspace)
- [MinimumViableDataspace](https://github.com/eclipse-edc/MinimumViableDataspace)
- [Helm-secrets](https://github.com/jkroepke/helm-secrets)
- [SOPS Documentation](https://github.com/getsops/sops?tab=readme-ov-file#encrypting-using-age)


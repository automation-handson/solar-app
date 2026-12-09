# Solar System Nodejs Application
An end-to-end DevOps ecosystem that shows my experience on how to build devops ecosystem from scratch leveraging the GitOps approach

This Repo Serves as the Application Repo (1/3) for the DevOps ecosystem:

1. [solar-app](https://github.com/automation-handson/solar-app)
2. [solar-infra](https://github.com/automation-handson/solar-infra)
3. [solar-gitops](https://github.com/automation-handson/solar-gitops)

## Application Stack
1. NodeJS
2. ExpressJS
3. Mongodb
4. Mocha, Chai, Chai-http, and nyc for Testing
5. Docker

## DevOps EcoSystem
1. Terraform
2. AWS --> Cloud Infrastructure
3. Docker --> Containerization
4. Kubernetes --> Container Orchestration
5. Helm --> Argocd Source
6. Jenkins --> CD/CD Pipeline
7. ArgoCD --> GitOps auto-deployment
8. Hashicorp Vault --> Secrets Management
9. Sonarqube --> Code Quality & vulnerability check
10. Postgres --> Sonarqube backend
11. Trivy --> Docker Images Vulnerability check
12. Kaniko --> Build Container Images
13. Prometheus, and Grafana --> Monitoring Stack

# Solar AWS and Kubernetes High-Level Design

## 1. Purpose and scope

This document describes the AWS infrastructure defined in this repository and the
day-0 and Argo CD configuration in `solar-gitops`. It is based on the checked-in
Terraform and Kubernetes configuration; it does not assert that every resource
has been deployed or is currently healthy.

Included:

- `solar-infra` Terraform root and modules
- `solar-gitops/tf-day0-gitops` (the directory referred to as `tf-day0`)
- `solar-gitops/argocd`

The other `solar-gitops` directories, including `old-argo`, are outside the
design scope. The PostgreSQL Argo CD application is currently commented out and
is not treated as an active deployed component.

## 2. Architecture at a glance

```mermaid
flowchart TB
    Internet --> R53[Route 53 hosted zone]
    R53 --> ALB[Internet-facing AWS Load Balancer]
    ACM[ACM wildcard certificate] --> ALB
    ALB --> LBC[AWS Load Balancer Controller on EKS]
    LBC --> Ingress[Kubernetes Ingress resources]
    Ingress --> Apps[Solar app, Vault, Jenkins, SonarQube]

    subgraph AWS["AWS account and region configured by Terraform"]
        VPC[VPC across three Availability Zones]
        Pub[Public subnets and Internet Gateway]
        Priv[Private subnets and NAT egress]
        EKS[EKS control plane]
        Nodes[Managed EC2 node group]
        EBS[Amazon EBS via EBS CSI]
        KMS[AWS KMS key for Vault auto-unseal]
        R53
        ACM
        ALB
        VPC --- Pub
        VPC --- Priv
        EKS --- Nodes
        Nodes --- EBS
        Nodes --- KMS
        Nodes --- LBC
    end

    subgraph Cluster["Kubernetes workloads"]
        Argo[Argo CD]
        Vault[Vault Enterprise HA: 3 Raft servers]
        VSO[Vault Secrets Operator]
        Apps
        Mongo[MongoDB]
        Argo --> Apps
        VSO --> Vault
        VSO --> Apps
        Apps --> Mongo
    end

    Git[solar-gitops Git repository] --> Argo
    TF[Terraform: solar-infra] --> AWS
    TF --> Argo
    Day0[Terraform: tf-day0-gitops] --> Vault
```

The diagram is logical rather than a live topology export. Terraform manages
the AWS foundation, EKS, controllers, and initial Argo CD Application;
Argo CD then reconciles the workloads from the GitOps repository.

## 3. AWS infrastructure

### Network and ingress

- Terraform creates a DNS-enabled VPC with public and private subnets distributed
  across three configured Availability Zones.
- Public subnets are Internet Gateway routed and tagged for external load
  balancers. Private subnets have no public IP assignment and share a private
  route table to a NAT Gateway for outbound access.
- The current Terraform configuration creates one NAT Gateway in the first
  public subnet. This centralizes egress but is an Availability Zone and
  availability dependency.
- EKS control-plane ENIs and the managed worker node group are placed in private
  subnets. The EKS API has both private and public endpoint access enabled; the
  allowed public CIDRs are supplied by Terraform variables.
- The AWS Load Balancer Controller provisions internet-facing ALBs for
  Kubernetes Ingress resources. External DNS uses Route 53 to publish records
  based on Ingress hostname annotations. ACM supplies a DNS-validated wildcard
  certificate for the configured subdomain.

### EKS and AWS integrations

- One EKS cluster and one managed node group are declared. Cluster version,
  instance types, and scaling limits are configured through input variables.
- EKS control-plane logging is enabled for API, audit, authenticator,
  controller-manager, and scheduler events.
- Managed add-ons include the EKS Pod Identity Agent, VPC CNI, CoreDNS,
  kube-proxy, and EBS CSI driver.
- EKS Pod Identity associates narrowly intended Kubernetes service accounts
  with IAM roles for add-ons, External DNS, the load-balancer controller, and
  configured application identities.
- A customer-managed KMS key is created for Vault. The Vault pod identity role
  is permitted to use the key; Vault configuration selects AWS KMS auto-unseal.
- Terraform creates Route 53 hosted-zone resources and the ACM validation
  records. A root zone may be created or an existing root zone may be used,
  depending on inputs.

## 4. Kubernetes platform and applications

### Argo CD delivery model

Terraform installs Argo CD from the Argo Helm chart, configures its ingress,
and creates the initial `solar-app-of-apps` Application. The root Application
tracks the `main` branch of `solar-gitops` at `argocd/argocd-apps`. Child
Applications also track `main` and use automated sync, pruning, and self-heal.

Application sync waves sequence storage and platform services ahead of the
application workloads. Helm-based child applications use upstream charts with
values stored in the GitOps repository.

### Workloads in the scoped Argo CD configuration

| Workload | Kubernetes configuration and role |
|---|---|
| Solar application | Separate `dev-solar-app` and `prod-solar-app` namespaces; each Deployment requests three replicas and obtains its MongoDB URI from a Kubernetes Secret. |
| MongoDB | `mongodb` namespace; one-replica Deployment, ClusterIP Service, and 10 GiB PVC. |
| Vault Enterprise | `vault` namespace; three-replica StatefulSet using Raft, TLS, persistent data and audit storage, and KMS auto-unseal. The Vault UI/service configuration is also present. |
| Vault Secrets Operator | Reads Vault secrets and synchronizes them into Kubernetes Secrets used by application and platform workloads. |
| Jenkins | `jenkins` namespace; Helm deployment with persistent storage and an internet-facing Ingress. |
| SonarQube | `sonarqube` namespace; Helm deployment with persistence and an internet-facing Ingress. |
| Storage class | `solar-sc` uses the EBS CSI provisioner, waits for first consumer, and retains volumes on PVC deletion; it is not marked default. |

The Solar application Ingresses and supporting public services use the
`devops-tools` ALB group in their values/manifests where configured. The
application backends use HTTP behind HTTPS ALB listeners; Vault is configured
for HTTPS to its backend.

### Vault bootstrap and secret flow

1. `solar-infra` creates the `vault` namespace and a Kubernetes Secret containing
   the Vault license, TLS materials, and KMS key identifier from local inputs.
2. Argo CD deploys Vault using that Secret for license, TLS, and seal settings.
3. `tf-day0-gitops` connects to Vault and declares child namespaces, ACL
   policies, and KV secrets-engine mounts.
4. Argo CD deploys VaultAuth and VaultStaticSecret resources. The Vault Secrets
   Operator reads the configured KV-v2 paths and creates Kubernetes Secrets.
5. Solar application pods read the MongoDB URI from the synchronized Secret;
   supporting workloads use the corresponding secrets configured for them.

The Terraform-managed Kubernetes Secret contains sensitive material. Terraform
state and the local certificate/license inputs therefore require restricted
access and secure storage.

## 5. Terraform state and ownership

Both Terraform roots declare an S3 backend in `eu-central-1` with distinct state
keys and S3 lock-file locking. The `solar-infra` root owns AWS resources and
initial cluster wiring; `tf-day0-gitops` owns Vault bootstrap configuration.
Argo CD owns ongoing reconciliation of the child applications and Kubernetes
workloads under `solar-gitops/argocd`.

The backend configuration alone does not establish whether the state bucket has
versioning, encryption, or restrictive access policies; verify those controls
in the AWS account.

## 6. Availability, security, and operational considerations

These are items visible in the configuration to validate during deployment and
operations; they are not claims about the effective live settings:

- **Network resilience:** the single NAT Gateway is not a multi-AZ egress design.
  Consider per-AZ NAT or an explicit accepted egress failure domain.
- **Cluster API exposure:** the EKS public endpoint is enabled. The variable
  default for allowed source ranges is `0.0.0.0/0`; confirm the effective
  variable value is restricted to approved administrator networks.
- **Network policy boundaries:** the source defaults include broad NACL ingress
  entries. Review the effective rules and security groups against required
  traffic before production use.
- **Vault quorum:** Vault is configured for three Raft replicas while its
  autopilot configuration sets `min_quorum` to five. Confirm that this is
  intentional and compatible with the intended recovery and availability
  behavior.
- **State and secret handling:** Terraform's `sensitive` marking suppresses
  routine output but does not remove secret values from state. Protect both
  Terraform state backends and source inputs accordingly.
- **Storage/backup:** MongoDB is configured as a single replica with a retained
  EBS volume. The manifests do not define a database backup/restore process or
  multi-replica database topology.
- **Vault Kubernetes authentication:** the GitOps VaultAuth resources expect a
  Kubernetes auth mount and named Vault roles. The active day-0 Terraform root
  declares namespaces, policies, and KV mounts, but does not configure that
  auth method or those roles. Confirm these are provisioned by a separate
  controlled step. The `oidc_auth_method` directory is not invoked by the
  active day-0 root.
- **Configuration drift:** EKS add-on versions are selected as the most recent
  compatible versions; pin versions if deterministic upgrades are required.
- **Workload lifecycle:** MongoDB uses the `mongo:latest` image tag; pin an
  explicit version to make upgrades repeatable.
- **Application/database boundary:** the app namespaces and MongoDB namespace
  are distinct. Verify the configured MongoDB endpoint, secret permissions,
  and required network access for both environments.
- **Public services:** Jenkins, SonarQube, Vault, Argo CD, and Solar app
  Ingresses are configured for external ALB access. Confirm DNS, certificate
  selection, authentication, and access restrictions for each endpoint.

## 7. Source map

- AWS foundation and cluster composition: [`main.tf`](./main.tf),
  [`modules/networking`](./modules/networking/),
  [`modules/eks`](./modules/eks/)
- DNS, certificate, and identity integrations:
  [`modules/hosted-zone`](./modules/hosted-zone/),
  [`modules/acm-certificate`](./modules/acm-certificate/),
  [`modules/external-dns`](./modules/external-dns/),
  [`modules/pod-identity-association`](./modules/pod-identity-association/),
  [`modules/kms-key`](./modules/kms-key/)
- Day-0 Vault bootstrap: [`tf-day0-gitops/main.tf`](../solar-gitops/tf-day0-gitops/main.tf),
  its [`modules/`](../solar-gitops/tf-day0-gitops/modules/) and
  [`policies/`](../solar-gitops/tf-day0-gitops/policies/) directories
- Argo CD root and child applications:
  [`argocd-apps/`](../solar-gitops/argocd/argocd-apps/)
- Kubernetes workload manifests and Helm values:
  [`k8s-apps/`](../solar-gitops/argocd/k8s-apps/)






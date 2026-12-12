# Terraform — Phase 01: Fundamentals & Environment Setup

> DevOps | Cloud Engineering | Platform Engineering | SRE

**Status:** Completed ✅  
**Learning environment:** CentOS Stream 9 (VirtualBox)  
**Lab:** Local Terraform resources — no cloud infrastructure charges

## Table of Contents

| No. | Topic |
|---:|---|
| 01 | [Infrastructure as Code](#01-infrastructure-as-code-iac) |
| 02 | [Terraform Introduction](#02-terraform-introduction) |
| 03 | [Terraform vs Ansible](#03-terraform-vs-ansible) |
| 04 | [Declarative vs Imperative](#04-declarative-vs-imperative) |
| 05 | [Mutable vs Immutable Infrastructure](#05-mutable-vs-immutable-infrastructure) |
| 06 | [Terraform Architecture](#06-terraform-architecture) |
| 07 | [Terraform Providers](#07-terraform-providers) |
| 08 | [Terraform State](#08-terraform-state) |
| 09 | [Terraform Workflow and Plan Symbols](#09-terraform-workflow-and-plan-symbols) |
| 10 | [Installation on CentOS Stream 9](#10-installation-on-centos-stream-9) |
| 11 | [Practical Lab](#11-practical-lab) |
| 12 | [Terraform Files and Git](#12-terraform-files-and-git) |
| 13 | [Cloud Authentication](#13-cloud-authentication-optional) |
| 14 | [Command Reference](#14-command-reference) |
| 15 | [Production Best Practices](#15-production-best-practices) |
| 16 | [Interview Questions](#16-interview-questions) |
| 17 | [Learning Outcomes](#17-learning-outcomes) |
| 18 | [References](#18-references) |

## 01. Infrastructure as Code (IaC)

Infrastructure as Code is the practice of defining, provisioning and managing infrastructure using configuration files instead of manual operations.

| Traditional infrastructure | Infrastructure as Code |
|---|---|
| Manual provisioning | Automated provisioning |
| Difficult to reproduce | Repeatable deployments |
| Limited change tracking | Git version control and review |
| Inconsistent configurations | Standardized configurations |
| Manual environment creation | Reusable infrastructure definitions |

Benefits: automation, consistency, reproducibility, collaboration, auditability and reduced manual errors.

## 02. Terraform Introduction

Terraform is a declarative Infrastructure as Code tool developed by HashiCorp. It uses HashiCorp Configuration Language (HCL) to define desired infrastructure and providers to manage resources through APIs.

Terraform supports AWS, Azure, GCP, Kubernetes, VMware, GitHub and many other platforms.

| Tool | Primary purpose |
|---|---|
| Terraform | Multi-provider infrastructure lifecycle management |
| Ansible | Configuration management and task automation |
| AWS CloudFormation | AWS-native infrastructure as code |
| Azure Bicep | Azure-native infrastructure as code |

## 03. Terraform vs Ansible

| Feature | Terraform | Ansible |
|---|---|---|
| Primary purpose | Infrastructure provisioning and lifecycle | Configuration management |
| Language | HCL | YAML |
| Approach | Declarative | Primarily task-oriented |
| State | Maintains resource state | No equivalent central Terraform-style state |
| Communication | Provider APIs | SSH, WinRM, APIs and modules |
| Typical usage | VMs, networks, storage, IAM | Packages, services, OS configuration |

Example DevOps workflow:

```mermaid
flowchart TD
    A[Terraform] --> B[Provision cloud infrastructure]
    B --> C[Ansible]
    C --> D[Configure OS and services]
    D --> E[Deploy applications through CI/CD]
```

Both tools have overlapping capabilities; they are commonly used together.

## 04. Declarative vs Imperative

**Imperative:** specify how to perform a task, step by step.

```bash
mkdir -p /opt/application
touch /opt/application/config.txt
chmod 644 /opt/application/config.txt
```

**Declarative:** specify the desired outcome.

```hcl
resource "azurerm_resource_group" "example" {
  name     = "devops-rg"
  location = "East US"
}
```

Terraform determines which operations are needed. The Azure snippet is illustrative; it also requires provider configuration and authentication to run.

## 05. Mutable vs Immutable Infrastructure

| Mutable | Immutable |
|---|---|
| Modify existing infrastructure | Replace infrastructure with a new version |
| Patch a running VM | Deploy a VM from an updated image |
| May accumulate configuration drift | Encourages consistent deployments |

Terraform supports both patterns depending on the resource and its attributes.

## 06. Terraform Architecture

```mermaid
flowchart TD
    A[HCL Configuration] --> B[Terraform Core]
    B <--> C[Terraform State]
    B <--> D[AWS Provider]
    B <--> E[Azure Provider]
    B <--> F[Other Providers]
    D <--> G[AWS API]
    E <--> H[Azure API]
    F <--> I[Other APIs]
```

| Component | Responsibility |
|---|---|
| Configuration | Defines desired infrastructure |
| Terraform Core | Evaluates configuration, builds dependency graphs and coordinates planning and execution |
| Providers | Implement resource types and communicate with external systems |
| State | Maps resource addresses to managed objects and records resource information |

Terraform normally communicates with cloud APIs, so SSH access or an agent on each server is not required for normal cloud provisioning.

## 07. Terraform Providers

Providers are plugins that expose resource types and data sources to Terraform.

| Provider | Purpose |
|---|---|
| `azurerm` | Azure infrastructure |
| `aws` | AWS infrastructure |
| `google` | Google Cloud infrastructure |
| `kubernetes` | Kubernetes resources |
| `helm` | Helm releases |
| `local` | Local machine resources |
| `random` | Random values |
| `github` | GitHub resources |
| `terraform.io/builtin/terraform` | Built-in Terraform functionality, including `terraform_data` |

```bash
terraform providers
```

The Terraform Registry contains provider documentation and reusable modules: <https://registry.terraform.io/>.

## 08. Terraform State

Terraform state tracks resources managed by Terraform. With the default local backend, it is stored in `terraform.tfstate`.

Terraform uses configuration, state and refreshed resource information to determine proposed changes. State is not necessarily a perfectly current picture of actual infrastructure.

Example: if configuration declares five VMs and three matching VMs are already managed, Terraform plans to create the remaining two.

```bash
terraform state list
terraform state show terraform_data.demo
terraform show
```

State can contain sensitive values. Never commit it to Git or manually edit it during routine operations. Remote state, locking and recovery will be covered in Phase 05.

## 09. Terraform Workflow and Plan Symbols

```mermaid
flowchart LR
    A[Write HCL] --> B[Init]
    B --> C[Format]
    C --> D[Validate]
    D --> E[Plan]
    E --> F[Review]
    F --> G[Apply]
    G --> H[Verify]
```

| Command | Purpose |
|---|---|
| `terraform init` | Initialize backend, providers and modules |
| `terraform fmt` | Format HCL code |
| `terraform validate` | Check configuration validity |
| `terraform plan` | Preview proposed changes |
| `terraform apply` | Execute proposed changes |
| `terraform show` | Inspect state or a saved plan |
| `terraform destroy` | Destroy managed resources when intended |

| Plan symbol | Meaning |
|---|---|
| `+` | Create |
| `~` | Update in place |
| `-` | Destroy |
| `-/+` | Destroy then create replacement |
| `+/-` | Create replacement then destroy |
| `<=` | Read data source |

## 10. Installation on CentOS Stream 9

```bash
cat /etc/os-release
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
sudo dnf install -y terraform
terraform version
```

Optional shell autocompletion (Bash):

```bash
terraform -install-autocomplete
exec bash
```

## 11. Practical Lab

The `terraform_data` resource uses Terraform's built-in provider. It stores data through Terraform without provisioning external cloud resources. No cloud account is required.

### Task 01 — Create a working directory

```bash
mkdir -p ~/terraform-learning/phase-01
cd ~/terraform-learning/phase-01
pwd
vim main.tf
```

### Task 02 — Create the first resource

`main.tf`:

```hcl
resource "terraform_data" "demo" {
  input = "Hello Terraform - Phase 01"
}
```

| Element | Meaning |
|---|---|
| `resource` | Block type |
| `terraform_data` | Resource type |
| `demo` | Logical resource name |
| `input` | Argument |
| `terraform_data.demo` | Resource address |

### Task 03 — Initialize, validate, plan and apply

```bash
terraform init
terraform providers
terraform fmt
terraform validate
terraform plan
terraform apply
```

Review the apply plan and enter `yes` when prompted.

Expected initial result:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
```

### Task 04 — Inspect the resource and state

```bash
terraform show
terraform state list
terraform state show terraform_data.demo
ls -al
```

Expected resource address:

```text
terraform_data.demo
```

For this non-sensitive local lab only, the raw state can also be inspected:

```bash
cat terraform.tfstate
```

Prefer `terraform show` and `terraform state show` for normal inspection. Do not share raw state files.

### Task 05 — Verify idempotency

```bash
terraform plan
```

Expected result:

```text
No changes. Your infrastructure matches the configuration.
```

Idempotency means repeated execution against an already satisfied desired state should not cause unnecessary changes.

### Task 06 — Update an existing resource

Edit `main.tf`:

```hcl
resource "terraform_data" "demo" {
  input = "Terraform for DevOps Engineers"
}
```

```bash
terraform plan
terraform apply
terraform show
```

Expected plan:

```text
Plan: 0 to add, 1 to change, 0 to destroy.
```

### Task 07 — Manage multiple resources

Keep `demo` and add another resource:

```hcl
resource "terraform_data" "demo" {
  input = "Terraform for DevOps Engineers"
}

resource "terraform_data" "platform" {
  input = "Platform Engineering"
}
```

```bash
terraform fmt
terraform validate
terraform plan
terraform apply
terraform state list
```

Expected plan, assuming `demo` is unchanged and already applied:

```text
Plan: 1 to add, 0 to change, 0 to destroy.
```

Additional independent exercise: create `terraform_data.devops` in a clean lab, set its input to `DevOps Learning`, update it to `Production Infrastructure`, verify idempotency and clean up.

### Task 08 — Destroy and verify cleanup

```bash
terraform plan -destroy
terraform destroy
terraform state list
terraform show
```

After confirming destruction, no managed resources should remain. The configuration file remains on disk and can be used to recreate resources.

### Additional command options

```bash
terraform apply -help
terraform state
```

The following are valid command examples for reference; the saved-plan example corrects the incomplete `terraform plan -out` command from the lab history:

```bash
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
```

A saved plan can contain sensitive data. Protect it and do not commit it to Git.

```bash
terraform apply -auto-approve
```

`-auto-approve` skips interactive approval. It is suitable for controlled automation or disposable labs, not unreviewed production changes.

## 12. Terraform Files and Git

| File / directory | Purpose | Commit to Git? |
|---|---|---|
| `*.tf` | Terraform configuration | Yes |
| `terraform.tfstate` | Local state | No |
| `terraform.tfstate.backup` | Local state backup | No |
| `.terraform/` | Local initialization data and provider/module cache | No |
| `.terraform.lock.hcl` | Provider dependency selections and checksums, when generated | Yes |
| `*.tfvars` | Input values; may contain secrets | Only if intentionally non-sensitive |
| `tfplan` | Saved execution plan | No |

The built-in-only lab may not generate an external-provider lock file or cache.

Suggested `.gitignore` for the learning repository:

```gitignore
**/.terraform/*
*.tfstate
*.tfstate.*
*.tfplan
**/tfplan
*.tfvars
*.tfvars.json
crash.log
crash.*.log
```

Do not ignore `.terraform.lock.hcl`. Use a sanitized `terraform.tfvars.example` to document required input values.

## 13. Cloud Authentication (Optional)

Cloud authentication is preparation for later phases, not required for this local lab.

### Azure CLI

```bash
az version
az login --use-device-code
az account list --output table
az account set --subscription "SUBSCRIPTION-ID"
az account show --output table
```

### AWS CLI (IAM Identity Center / SSO)

```bash
aws --version
aws configure sso --profile devops-lab
aws sso login --profile devops-lab
aws sts get-caller-identity --profile devops-lab
```

Use approved authentication and a sandbox account or subscription. Production CI/CD should use short-lived credentials or workload identity federation where supported.

## 14. Command Reference

Cleaned reference based on the lab commands and covered workflow; repeated commands, shell-history numbers, typos and unrelated terminal commands are omitted.

| Command | Purpose |
|---|---|
| `terraform version` | Check installed version |
| `terraform -help` | List available commands |
| `terraform init` | Initialize configuration |
| `terraform providers` | Display provider requirements |
| `terraform fmt` | Format configuration |
| `terraform validate` | Validate configuration |
| `terraform plan` | Preview changes |
| `terraform plan -out=tfplan` | Save an execution plan |
| `terraform apply -help` | Display apply options |
| `terraform apply` | Apply configuration with review and confirmation |
| `terraform apply tfplan` | Apply a saved plan |
| `terraform apply -auto-approve` | Apply without interactive approval |
| `terraform show` | Display state |
| `terraform show tfplan` | Display a saved plan |
| `terraform state` | List state subcommands |
| `terraform state list` | List managed resource addresses |
| `terraform state show terraform_data.demo` | Inspect one managed resource |
| `terraform plan -destroy` | Preview destruction |
| `terraform destroy` | Destroy managed resources |

## 15. Production Best Practices

- Review every plan, especially resource replacements and deletions.
- Verify the target account, subscription and environment before applying.
- Use isolated sandbox environments for learning.
- Do not hardcode credentials or publish state and saved plans.
- Commit Terraform configuration and provider lock files to Git.
- Do not manually edit state or bypass approval for unreviewed changes.
- Use remote state, locking and controlled CI/CD for team workflows (later phases).
- Remember that `terraform validate` checks configuration but does not guarantee cloud permissions, quotas or successful deployment.

## 16. Interview Questions

| Question | Short answer |
|---|---|
| What is Terraform? | A declarative IaC tool for managing infrastructure lifecycle. |
| What is the difference between Terraform and Ansible? | Terraform primarily provisions infrastructure; Ansible primarily configures systems. |
| What is a provider? | A plugin that implements resources and interacts with external systems. |
| What is Terraform state? | A record mapping Terraform resource addresses to managed objects. |
| What is the difference between plan and apply? | Plan previews changes; apply executes them. |
| What does init do? | Initializes the backend, providers and referenced modules. |
| What is idempotency? | Repeated operations against a satisfied desired state should not cause unnecessary changes. |
| Can Terraform manage multiple clouds? | Yes, using multiple providers. |
| Does Terraform need a server agent? | Generally no for cloud API-based provisioning. |
| Does validate guarantee deployment success? | No; runtime API, quota and permission failures remain possible. |

## 17. Learning Outcomes

- [x] Understood IaC, Terraform architecture, providers and state.
- [x] Understood Terraform vs Ansible and declarative vs imperative approaches.
- [x] Understood mutable and immutable infrastructure.
- [x] Installed Terraform and prepared the local environment.
- [x] Created and inspected Terraform resources.
- [x] Practiced init, format, validate, plan and apply.
- [x] Updated resources and verified idempotency.
- [x] Practiced managing multiple resources.
- [x] Destroyed resources and verified cleanup.

Phase completion is based on successful completion reported by the learner. Example configurations and expected outputs are illustrative, not captured terminal output. Optional cloud authentication and saved-plan examples are reference material, not verified lab results.

**Next:** Phase 02 — HCL, Providers, Resources, Dependencies and Terraform Configuration Files.

## 18. References

- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Terraform Installation](https://developer.hashicorp.com/terraform/install)
- [Terraform Registry](https://registry.terraform.io/)
- [Terraform CLI Commands](https://developer.hashicorp.com/terraform/cli/commands)
- [terraform_data Resource](https://developer.hashicorp.com/terraform/language/resources/terraform-data)
- [Azure CLI Installation](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-linux)
- [AWS CLI Installation](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

# Phase 02 — HCL, Providers, Resources & Dependencies

> Terraform for DevOps, Platform Engineering and SRE | AWS + Local Provider | Phase 02 of 12

**Prerequisites:** Phase 01 completed, Terraform installed on CentOS Stream 9, and an AWS lab account with temporary credentials configured.  
**Lab scope:** AWS identity lookup only; all managed resources are local files. No billable AWS infrastructure is intentionally provisioned.  
**Practice time:** Approximately 90–120 minutes, plus independent exercises.

## Table of Contents

| No. | Topic |
|---|---|
| 01 | [HashiCorp Configuration Language (HCL)](#section-01) |
| 02 | [HCL Terminology and Syntax Structure](#section-02) |
| 03 | [Blocks, Arguments, Attributes and Expressions](#section-03) |
| 04 | [Terraform Block](#section-04) |
| 05 | [Required Providers](#section-05) |
| 06 | [Provider Configuration](#section-06) |
| 07 | [Resource Block](#section-07) |
| 08 | [Resource Naming, Addresses and Referencing](#section-08) |
| 09 | [Terraform and Provider Version Constraints](#section-09) |
| 10 | [Dependency Lock File (.terraform.lock.hcl)](#section-10) |
| 11 | [Terraform Configuration File Structure](#section-11) |
| 12 | [Implicit Dependencies](#section-12) |
| 13 | [Explicit Dependencies (depends_on)](#section-13) |
| 14 | [Dependency Graph (DAG)](#section-14) |
| 15 | [AWS Authentication and Provider Setup](#section-15) |
| 16 | [Multiple Provider Configuration](#section-16) |
| 17 | [Provider Initialization and Verification](#section-17) |
| 18 | [Local Resource Provisioning](#section-18) |
| 19 | [Saved Execution Plan](#section-19) |
| 20 | [Resource Modification and Replacement](#section-20) |
| 21 | [Dependency Management — Practical Implementation](#section-21) |
| 22 | [Idempotency Verification and Resource Cleanup](#section-22) |
| 23 | [All Practical Lab Commands](#section-23) |
| 24 | [How to Read and Use Terraform Registry Documentation](#section-24) |
| 25 | [Independent Practical Assignments and Implementation Guidance](#section-25) |
| 26 | [Production Best Practices](#section-26) |
| 27 | [Official Documentation Links](#section-27) |

---

<a id="section-01"></a>
## 01. HashiCorp Configuration Language (HCL)

HCL is Terraform's native configuration language. It describes the desired infrastructure rather than the sequence of API calls needed to create it. Terraform evaluates the configuration, compares it with state and provider observations, and proposes changes.

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name        = "devops-vpc"
    Environment = "dev"
  }
}
```

This is a syntax example, **not part of the executable Phase 02 lab**. Do not add it to the lab directory.

| Feature | Example | Meaning |
|---|---|---|
| String | `"dev"` | Text value |
| Number | `3` | Numeric value |
| Boolean | `true` | True or false |
| Collection | `["dev", "prod"]` | Sequence of values |
| Object expression | ` { Name = "app" } ` | Named values |
| Comment | `# Example` | Explanation ignored by Terraform |

HCL also supports `//` single-line comments and `/* ... */` multi-line comments. Types, variables and expressions are covered in greater depth in Phases 03–04.

<a id="section-02"></a>
## 02. HCL Terminology and Syntax Structure

```text
  Block type      Resource type     Logical name
      │                 │                │
      ▼                 ▼                ▼
  resource          "aws_vpc"          "main" {
      cidr_block = "10.0.0.0/16"
          ▲                ▲
          │                │
       Argument          Value
  }
```

General structure:

```text
block_type "label_1" "label_2" {
    argument = expression

    nested_block {
        argument = expression
    }
}
```

Labels and nested blocks depend on the block type and its schema.

| Term | Quick meaning | Example |
|---|---|---|
| Block | Configuration container | `resource` |
| Label | Identifies or categorizes a block | `"aws_vpc"`, `"main"` |
| Argument | Named input to a block | `cidr_block` |
| Expression | Produces a value | `aws_vpc.main.id` |
| Attribute | Property available on an object | `id` |
| Resource address | Terraform identity of an instance or resource | `aws_vpc.main` |
| Provider | Plugin implementing resource and data source types | `hashicorp/aws` |
| Schema | Supported arguments, attributes and types | Registry resource documentation |

<a id="section-03"></a>
## 03. Blocks, Arguments, Attributes and Expressions

| Block | Responsibility | Phase |
|---|---|---|
| `terraform` | CLI, provider and backend requirements | 02 / 05 |
| `provider` | Provider-specific settings | 02 |
| `resource` | Manage an object's lifecycle | 02 |
| `data` | Read information from an external system | 03 (preview in 02) |
| `variable` | Declare inputs | 03 |
| `output` | Expose results | 03 |
| `locals` | Name reusable expressions | 03 |
| `module` | Reuse configuration | 06 |
| `import` | Adopt existing infrastructure | 09 |
| `moved` | Refactor addresses safely | 09 |
| `check` | Evaluate infrastructure assertions | 10 |

```hcl
resource "aws_subnet" "example" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

`vpc_id` is an argument. `aws_vpc.main.id` is a reference expression accessing the VPC's `id` attribute. Terraform obtains the ID from the provider, typically during creation if not already known. `cidr_block` has a literal string expression. An argument may also become a readable resource attribute; not all attributes must be supplied as inputs.

<a id="section-04"></a>
## 04. Terraform Block

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

```text
terraform
├── required_version       → compatible Terraform CLI versions
└── required_providers     → plugin requirements
    └── aws                → local provider name
        ├── source         → publisher/provider
        └── version        → permitted plugin releases
```

The `terraform` block also supports backend configuration, which will be covered in Phase 05. The CLI version range here is a lab baseline, not a promise that every future allowed version has been tested.

<a id="section-05"></a>
## 05. Required Providers

Terraform needs to know where to obtain provider plugins and which versions are acceptable.

| Component | Example | Meaning |
|---|---|---|
| Registry hostname | `registry.terraform.io` | Default public registry |
| Namespace | `hashicorp` | Provider publisher namespace |
| Provider type | `aws` | Provider identifier |
| Source address | `hashicorp/aws` | Shorthand registry source |
| Full source | `registry.terraform.io/hashicorp/aws` | Globally qualified source address |
| Local name | `aws` | Name used within the module |

`terraform init` installs external plugins. The `terraform_data` resource used in Phase 01 belongs to a built-in provider and needs no external plugin installation.

Common providers: `hashicorp/aws`, `hashicorp/azurerm`, `hashicorp/local`, `hashicorp/random`, `hashicorp/kubernetes`, `hashicorp/helm`.

<a id="section-06"></a>
## 06. Provider Configuration

```hcl
provider "aws" {
  region = "us-east-1"
}
```

```text
provider "aws" {
   │        │
   │        └── Local provider name
   └─────────── Block type
   region = "us-east-1"  ← Provider-specific argument
}
```

Other provider examples (illustrative only):

```hcl
provider "local" {}

provider "azurerm" {
  features {}
}
```

| Required providers | Provider configuration |
|---|---|
| What plugin to install | How the plugin connects or behaves |
| Source and version constraints | Region, endpoints, authentication settings |
| Used to resolve dependencies | Used for provider operations |

```mermaid
flowchart TD
    A[Required providers: source and version] --> B[Provider configuration: region and authentication]
    B --> C[Resources and data sources]
    C --> D[Cloud API or local system]
```

Do not hardcode access keys, secret keys or session tokens in `.tf` files. AWS authentication in this lab is handled by the existing AWS CLI profile and credential chain.

<a id="section-07"></a>
## 07. Resource Block

```hcl
resource "RESOURCE_TYPE" "LOGICAL_NAME" {
  argument = "value"
}
```

The placeholders above describe syntax; replace them with a real resource type, logical name and supported arguments before validation.

| Resource type | AWS service |
|---|---|
| `aws_vpc` | Virtual private cloud |
| `aws_subnet` | Subnet |
| `aws_instance` | EC2 instance |
| `aws_security_group` | Security group |
| `aws_s3_bucket` | S3 bucket |
| `aws_iam_role` | IAM role |
| `aws_lb` | Load balancer |
| `aws_eks_cluster` | EKS |
| `aws_db_instance` | RDS |
| `aws_ecr_repository` | Container registry |

The executable lab uses `local_file` instead of these AWS resources to avoid cloud provisioning costs. Resource types and arguments are looked up in the Terraform Registry, not memorized.

<a id="section-08"></a>
## 08. Resource Naming, Addresses and Referencing

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "production-vpc"
  }
}
```

| Name | Example | Meaning |
|---|---|---|
| Resource type | `aws_vpc` | Type of managed object |
| Logical name | `main` | Terraform name within the module |
| Resource address | `aws_vpc.main` | Terraform state address |
| AWS name tag | `production-vpc` | Human-friendly label in AWS |
| Provider ID | `vpc-...` | Actual AWS object identifier |

```text
  aws_vpc   .   main    .   id
     │           │          │
     ▼           ▼          ▼
 Resource     Logical    Attribute
   type         name
 └────────────────┘
   Resource address
```

Use `aws_vpc.main.id` when another configuration needs the VPC ID. Renaming the Terraform logical name can cause a destroy/create plan unless the state address is migrated (Phase 09).

<a id="section-09"></a>
## 09. Terraform and Provider Version Constraints

| Constraint | Permitted versions |
|---|---|
| `= 6.0.0` | Exactly 6.0.0 |
| `>= 6.0.0` | 6.0.0 or later |
| `<= 6.5.0` | 6.5.0 or earlier |
| `~> 6.0` | At least 6.0, below 7.0 |
| `~> 6.0.0` | At least 6.0.0, below 6.1.0 |
| `>= 6.0, < 7.0` | At least 6.0, below 7.0 |
| `!= 6.1.0` | Exclude 6.1.0 |

```text
~> 6.0    : 6.0.x ─── 6.1.x ─── 6.2.x ─── ... ─── 6.x | 7.0 excluded
~> 6.0.0  : 6.0.0 ─── 6.0.1 ─── 6.0.2 ─── ...         | 6.1 excluded
```

`required_version` constrains Terraform CLI; `required_providers.<name>.version` constrains a plugin. Version constraints are not exact selections unless an exact version is specified. The lock file supplies reproducible provider selections.

<a id="section-10"></a>
## 10. Dependency Lock File (.terraform.lock.hcl)

| Item | Purpose | Git? |
|---|---|---|
| `versions.tf` | Allowed CLI/provider versions | Commit |
| `.terraform.lock.hcl` | Selected provider versions and checksums | Commit |
| `.terraform/` | Initialization metadata and installed plugins | Ignore |
| `terraform.tfstate` | Managed resource state | Never commit |
| `tfplan` | Saved execution plan | Never commit |

```mermaid
flowchart LR
    A[versions.tf: allowed versions] --> B[terraform init]
    B --> C[Provider plugin installation]
    B --> D[.terraform.lock.hcl: selected versions and hashes]
    D --> E[Subsequent initialization reuses selection]
```

`terraform init -upgrade` deliberately reselects newer allowed dependencies; review the lock file diff and execution plan before deployment. The lock file currently tracks provider selections, not remote module versions or the Terraform CLI version. Do not edit it casually by hand.

<a id="section-11"></a>
## 11. Terraform Configuration File Structure

```text
phase-02/
├── versions.tf             # CLI and provider requirements
├── providers.tf            # Provider settings
├── main.tf                 # Resources and identity data source
├── .terraform.lock.hcl     # Generated, commit to Git
├── .terraform/             # Generated, ignore
├── terraform.tfstate       # Generated, sensitive
├── terraform.tfstate.backup # May be generated, sensitive
├── tfplan                  # Generated, sensitive
└── graph.png               # Optional generated dependency image
```

Terraform reads `.tf` files in the same module directory together. The filenames above are a maintainability convention, not an execution order. Subdirectories are separate modules and are not automatically loaded.

<a id="section-12"></a>
## 12. Implicit Dependencies

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

```mermaid
flowchart TD
    A[aws_vpc.main] -->|VPC ID reference| B[aws_subnet.public]
```

The subnet depends on the VPC because it references its ID. Terraform infers the relationship and orders creation accordingly; destruction normally reverses the ordering. The word `public` here is a logical name only; actual public routing requires additional network configuration. This example is not deployed in this phase.

<a id="section-13"></a>
## 13. Explicit Dependencies (depends_on)

```hcl
resource "terraform_data" "first" {
  input = "First resource"
}

resource "terraform_data" "second" {
  input      = "Second resource"
  depends_on = [terraform_data.first]
}
```

| Implicit | Explicit |
|---|---|
| Reference creates dependency | `depends_on` declares dependency |
| Preferred for normal data flow | Useful for hidden behavioral dependencies |
| Example: `aws_vpc.main.id` | Example: `[terraform_data.first]` |

`depends_on` imposes ordering; it does not automatically copy values or force replacement. Unnecessary explicit dependencies can reduce parallelism and make plans more conservative.

<a id="section-14"></a>
## 14. Dependency Graph (DAG)

A directed acyclic graph represents dependency relationships. Terraform can execute independent operations in parallel when supported by the graph and providers.

```mermaid
flowchart TD
    VPC[VPC] --> PUB[Public subnet]
    VPC --> PRI[Private subnet]
    PUB --> EC2[Web server]
    PRI --> DB[Database]
```

This conceptual diagram shows creation prerequisites, not the exact edge direction in Terraform's DOT output. A dependency cycle (A needs B and B needs A) prevents a valid execution order.

```bash
terraform graph
# Optional: install Graphviz to render DOT output
sudo dnf install -y graphviz
terraform graph | dot -Tpng > graph.png
```

<a id="section-15"></a>
## 15. AWS Authentication and Provider Setup

Reuse the AWS setup from the earlier lab; no need to create new access keys.

| Setting | Lab value |
|---|---|
| AWS CLI login profile | `devops-lab` |
| Terraform credential profile | `terraform-lab` |
| Region | `us-east-1` |
| Authentication | Temporary credentials via existing profile setup |

```bash
aws --version
aws configure list-profiles
aws sts get-caller-identity --profile devops-lab
aws sts get-caller-identity --profile terraform-lab
```

Verify the returned account and ARN against your intended sandbox. The ARN may represent a user, role or other session identity. If the configured CLI login session expired, renew it using the existing console-login flow:

```bash
aws login --remote --profile devops-lab
```

Only use that command if your profile uses `aws login`; SSO or other authentication setups have different renewal procedures. Then verify both profiles again.

```bash
export AWS_PROFILE=terraform-lab
export AWS_REGION=us-east-1
aws sts get-caller-identity
```

The profile selection assumes your shell has no overriding AWS credentials. If an unexpected account is returned, stop and inspect the credential configuration before running Terraform. Do not print or share access keys or credential-process output. See [AWS CLI console login](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html) for the credential-process setup used by tools that need it.

<a id="section-16"></a>
## 16. Multiple Provider Configuration

### Lab 01 — Prepare files

```bash
mkdir -p ~/terraform-learning/phase-02
cd ~/terraform-learning/phase-02
touch versions.tf providers.tf main.tf
```

**`versions.tf`**

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    local = {
      source  = "hashicorp/local"
      version = "~> 2.0"
    }
  }
}
```

**`providers.tf`**

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "local" {}
```

**`main.tf` — initial configuration**

```hcl
data "aws_caller_identity" "current" {}

resource "local_file" "application" {
  filename        = "${path.module}/application.txt"
  content         = "Terraform Phase 02 - DevOps"
  file_permission = "0644"
}
```

| Block | Purpose |
|---|---|
| `aws_caller_identity` | Read effective AWS account/user/role identity |
| `local_file` | Manage a file on the execution host |
| `path.module` | Filesystem path of the current module |

The AWS data source is a preview of Phase 03. It does not create any cloud resource. Both provider plugins are downloaded and configured in the same root module.

<a id="section-17"></a>
## 17. Provider Initialization and Verification

### Lab 02 — Initialize and inspect

```bash
terraform init
terraform providers
terraform version
ls -la
cat .terraform.lock.hcl
ls -R .terraform/providers/
```

Expect AWS 6.x and Local 2.x versions satisfying your constraints; the actual selection appears in the lock file. If initialization fails, verify the provider source spelling, network access and version constraints. Do not disable TLS verification as a workaround.

<a id="section-18"></a>
## 18. Local Resource Provisioning

### Lab 03 — Format, validate and preview

```bash
terraform fmt
terraform validate
terraform plan
```

| Local file argument | Meaning | Example |
|---|---|---|
| `filename` | Path to the file | `"${path.module}/application.txt"` |
| `content` | File contents | `"Terraform Phase 02 - DevOps"` |
| `file_permission` | Octal file mode as a string | `"0644"` |

`filename` is required; supply an appropriate content source such as `content` for this exercise. The provider supports alternative content arguments; read their mutual-exclusion rules in the resource docs.

Expected initial managed-resource plan: `1 to add, 0 to change, 0 to destroy`. The AWS identity data source is read separately. Validation checks configuration structure but does not guarantee cloud authentication or deployment success.

<a id="section-19"></a>
## 19. Saved Execution Plan

### Lab 04 — Review and apply the exact saved plan

```bash
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
ls -la
cat application.txt
terraform state list
terraform state show local_file.application
```

Expected file content: `Terraform Phase 02 - DevOps`.

| Command | Behavior |
|---|---|
| `terraform plan` | Speculative plan, not saved for application |
| `terraform plan -out=tfplan` | Saves an executable plan artifact |
| `terraform show tfplan` | Inspects the saved plan |
| `terraform apply` | Makes a new plan and prompts for approval |
| `terraform apply -auto-approve` | Makes and applies a plan without interactive approval |
| `terraform apply tfplan` | Executes the saved plan without another approval prompt |

```mermaid
flowchart LR
    A[Plan and save] --> B[Review exact plan]
    B --> C{Approved?}
    C -->|Yes| D[Apply saved plan]
    C -->|No| E[Change code and generate new plan]
    D --> F[Verify results]
```

Saved plan files can contain sensitive data. Do not commit or share them. A saved plan may become stale after another operation changes state; generate a new plan and review it again if needed.

<a id="section-20"></a>
## 20. Resource Modification and Replacement

This lab follows the dependency additions in Section 21. **Complete Section 21 first**, then return here to modify the configuration.

In `local_file.application` change only the `content` argument:

```hcl
content = "Production DevOps Infrastructure"
```

```bash
terraform fmt
terraform validate
terraform plan
```

The expected plan after all three files exist is replacement of the application and backup files (`2 to add, 0 to change, 2 to destroy`), assuming no unrelated drift and the selected Local provider's normal replacement behavior. The status file is not expected to be replaced solely because its prerequisite changes. Always inspect the actual plan.

| Symbol | Meaning |
|---|---|
| `+` | Create |
| `~` | Update in place |
| `-` | Destroy |
| `-/+` | Destroy then recreate |
| `+/-` | Create replacement then destroy original |
| `<=` | Read a data source |

```bash
terraform apply
cat application.txt
cat backup.txt
cat status.txt
terraform plan
```

Expected: application and backup contain the new string; status retains its original content. Terraform Local file resources normally replace files on content changes. Real cloud resources may support in-place updates or require replacement depending on provider and argument. Never assume a production change is non-destructive.

<a id="section-21"></a>
## 21. Dependency Management — Practical Implementation

### Lab 05 — Implicit dependency

Append to `main.tf` (keep the existing application resource and data source):

```hcl
resource "local_file" "backup" {
  filename        = "${path.module}/backup.txt"
  content         = local_file.application.content
  file_permission = "0644"
}
```

```bash
terraform fmt
terraform validate
terraform plan
terraform apply
cat application.txt
cat backup.txt
terraform state list
```

Expected: one additional file, with matching content. This is a dependency demonstration, not a real backup strategy.

### Lab 06 — Explicit dependency

Append again:

```hcl
resource "local_file" "status" {
  filename        = "${path.module}/status.txt"
  content         = "Application configuration completed"
  file_permission = "0644"

  depends_on = [local_file.backup]
}
```

```bash
terraform fmt
terraform validate
terraform plan
terraform apply
terraform graph
```

```mermaid
flowchart TD
    A[local_file.application: application.txt] -->|Implicit content reference| B[local_file.backup: backup.txt]
    B -->|Explicit depends_on| C[local_file.status: status.txt]
    D[AWS caller identity data source] --- E[AWS STS read only]
```

There are now three managed local resources and an AWS data source. The AWS lookup is independent of the file chain. The status file demonstrates ordering, not application health or readiness validation.

Return to **Section 20** and modify the application content before continuing to cleanup.

<a id="section-22"></a>
## 22. Idempotency Verification and Resource Cleanup

### Lab 07 — Verify convergence and destroy

```bash
terraform plan
```

Expected: `No changes. Your infrastructure matches the configuration.` If files were modified or deleted outside Terraform, the actual plan may differ. Local resources also depend on the machine's filesystem, so they are not portable shared infrastructure.

```bash
terraform plan -destroy
terraform destroy
terraform state list
terraform show
ls -la
```

Review before confirming. Expected: three managed files destroyed; no managed resource addresses remain. Configuration, lock file and state files may still exist. A subsequent apply recreates the files. Remove the saved plan artifact when no longer needed (`rm -f tfplan` inside this lab directory). Do not remove state as a normal cleanup mechanism.

<a id="section-23"></a>
## 23. All Practical Lab Commands

Use this consolidated sequence for revision or repeating the lab from an empty, dedicated directory. The `vim` steps require the configuration edits described in the corresponding sections. Do not paste the entire sequence blindly; inspect every plan before applying. These are the intended lab commands, not an actual terminal history.

```bash
# 1. Verify Terraform and existing AWS authentication
terraform version
aws --version
aws configure list-profiles
aws sts get-caller-identity --profile devops-lab
aws sts get-caller-identity --profile terraform-lab

# Only if the existing AWS console-login session expired:
# aws login --remote --profile devops-lab

export AWS_PROFILE=terraform-lab
export AWS_REGION=us-east-1
aws sts get-caller-identity

# 2. Prepare configuration (Section 16)
mkdir -p ~/terraform-learning/phase-02
cd ~/terraform-learning/phase-02
touch versions.tf providers.tf main.tf
vim versions.tf
vim providers.tf
vim main.tf

# 3. Initialize and inspect providers
terraform init
terraform providers
terraform version
ls -la
cat .terraform.lock.hcl
ls -R .terraform/providers/

# 4. Validate, save, review and apply the initial plan
terraform fmt
terraform validate
terraform plan
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
ls -la
cat application.txt
terraform state list
terraform state show local_file.application

# 5. Append the implicit dependency (Section 21)
vim main.tf
terraform fmt
terraform validate
terraform plan
terraform apply
cat application.txt
cat backup.txt
terraform state list

# 6. Append the explicit dependency (Section 21)
vim main.tf
terraform fmt
terraform validate
terraform plan
terraform apply
terraform graph

# Optional: visualize the dependency graph
# sudo dnf install -y graphviz
# terraform graph | dot -Tpng > graph.png

# 7. Change the original application content (Section 20)
vim main.tf
terraform fmt
terraform validate
terraform plan
terraform apply
cat application.txt
cat backup.txt
cat status.txt

# 8. Verify no changes and clean up
terraform plan
terraform plan -destroy
terraform destroy
terraform state list
terraform show
ls -la
rm -f tfplan
```

**Additional commands introduced for provider management** (not necessary in the normal lab sequence):

```bash
terraform providers schema -json
# Deliberate provider upgrade only; review lock file and plan afterward:
terraform init -upgrade
```

<a id="section-24"></a>
## 24. How to Read and Use Terraform Registry Documentation

A production engineer should know how to construct Terraform code from provider documentation, even for resources they have never used before.

```mermaid
flowchart TD
    A[Read the infrastructure requirement] --> B[Identify service and provider]
    B --> C[Find exact resource or data source]
    C --> D[Select installed provider version]
    D --> E[Read examples and arguments]
    E --> F[Write minimal configuration]
    F --> G[Add references and required security settings]
    G --> H[Format and validate]
    H --> I[Review execution plan]
    I --> J[Apply approved changes and verify]
```

### Understand documentation sections

| Documentation term | What to look for |
|---|---|
| Example Usage | Minimal working syntax and common variations |
| Argument Reference / Schema | Valid input fields and their types |
| Required | Input that must be supplied |
| Optional | Input that may be omitted, often with defaults |
| Read-only / Attributes Reference | Values available after reading or managing the object |
| Nested block | Structured configuration inside a resource |
| Import | How an existing object can be adopted |
| Timeouts | Supported limits for provider operations, where applicable |
| Version selector | Documentation corresponding to your installed provider version |

### Worked example — Write a local file resource from documentation

**Requirement:** Create a file named `server.txt` with the text `DevOps Server` and mode `0644`.

1. Open [Terraform Registry](https://registry.terraform.io/), search for the `hashicorp/local` provider, and open its **Resources → local_file** documentation.
2. Select the provider version installed in your lock file. The [local_file resource page](https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file) opens the latest documentation by default.
3. Read the usage example and schema. Find `filename`, `content`, and `file_permission`. The first supplies the path; the second supplies your text; the third is an optional file mode string.
4. Decide the logical name (`server`) and translate each requirement into an argument. Use `path.module` to make the path relative to this configuration, rather than hardcoding your home directory.
5. Write the resource yourself:

```hcl
resource "local_file" "server" {
  filename        = "${path.module}/server.txt"
  content         = "DevOps Server"
  file_permission = "0644"
}
```

6. To build a second file using the first one's content, identify the referenceable property `content` and construct `local_file.server.content`. Terraform can infer the dependency.
7. Run `terraform fmt`, `terraform validate`, then `terraform plan`. Inspect the expected resource type, file path, content and permissions before applying.

### AWS documentation example — read identity instead of creating infrastructure

Open [AWS provider → aws_caller_identity](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity). Notice that it is a **data source**, not a managed resource. It has no required input arguments and exposes identity attributes such as `account_id`, `arn`, and `user_id`.

```hcl
data "aws_caller_identity" "current" {}
```

Reference its account ID using `data.aws_caller_identity.current.account_id`. This is a useful distinction between data sources and resources, covered in detail in Phase 03.

### AWS documentation example — plan a VPC (reading exercise only)

Open [aws_vpc](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc), choose the matching AWS provider version, and read the basic CIDR-based example. Find the `cidr_block` and `tags` inputs and the `id` attribute. Then open [aws_subnet](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/subnet), identify its VPC and subnet addressing requirements, and reason about why the subnet needs `aws_vpc.main.id`. Do not add or deploy these resources in this phase.

**Rule:** Do not copy a complete production example without understanding its inputs, permissions, cost, dependencies, and replacement behavior. Documentation for the latest provider may not match an older locked provider.

<a id="section-25"></a>
## 25. Independent Practical Assignments and Implementation Guidance

### Project — Server configuration files

Create three managed local files and read the authenticated AWS identity in a separate Terraform root module.

| Task | Requirement | Guidance |
|---|---|---|
| 01 | Create `~/terraform-learning/phase-02-task` | Use a separate directory to isolate state |
| 02 | Configure AWS and Local providers | Follow the provider requirements documentation; reuse your established version ranges |
| 03 | Separate configuration into three `.tf` files | `versions.tf`, `providers.tf`, `main.tf` |
| 04 | Create `server.txt` with `DevOps Server` | Find `local_file` resource and its content/path arguments |
| 05 | Create `server-backup.txt` with matching content | Reference the first resource's `content` attribute |
| 06 | Create `deployment-status.txt` with `Deployment completed` | Use `depends_on` with the backup resource |
| 07 | Verify AWS identity through Terraform | Find `aws_caller_identity` under data sources |
| 08 | Generate, review and apply a saved plan | Use `terraform plan -out=tfplan` and inspect it before applying |
| 09 | Change the original content to `Production Server` | Predict and inspect the dependency-related changes |
| 10 | Verify idempotency and destroy all three files | Review a destroy plan first; inspect state afterward |

### Prepare independently

```bash
mkdir -p ~/terraform-learning/phase-02-task
cd ~/terraform-learning/phase-02-task
touch versions.tf providers.tf main.tf
```

Use these resources rather than relying on a memorized configuration:

- [Provider requirements](https://developer.hashicorp.com/terraform/language/providers/requirements)
- [Local file resource](https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file)
- [AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [AWS caller identity](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity)
- [depends_on](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on)

Before viewing the solution, decide the type and logical name for each resource, locate the necessary arguments, write the dependency references, and predict the plan.

```text
local_file.server
        │
        │ implicit: content reference
        ▼
local_file.server_backup
        │
        │ explicit: depends_on
        ▼
local_file.deployment_status
```

<details>
<summary>Reference solution — open after attempting the assignment</summary>

**versions.tf**

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    local = {
      source  = "hashicorp/local"
      version = "~> 2.0"
    }
  }
}
```

**providers.tf**

```hcl
provider "aws" {
  region = "us-east-1"
}

provider "local" {}
```

**main.tf**

```hcl
data "aws_caller_identity" "current" {}

resource "local_file" "server" {
  filename        = "${path.module}/server.txt"
  content         = "DevOps Server"
  file_permission = "0644"
}

resource "local_file" "server_backup" {
  filename        = "${path.module}/server-backup.txt"
  content         = local_file.server.content
  file_permission = "0644"
}

resource "local_file" "deployment_status" {
  filename        = "${path.module}/deployment-status.txt"
  content         = "Deployment completed"
  file_permission = "0644"
  depends_on      = [local_file.server_backup]
}
```

</details>

### Verify the assignment

```bash
# In phase-02-task, after writing the files and verifying AWS identity:
export AWS_PROFILE=terraform-lab
export AWS_REGION=us-east-1
terraform init
terraform fmt
terraform validate
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
terraform state list
cat server.txt server-backup.txt deployment-status.txt
stat -c '%a %n' server.txt server-backup.txt deployment-status.txt
cmp server.txt server-backup.txt
terraform graph

# Edit server resource content to "Production Server"
vim main.tf
terraform fmt
terraform validate
terraform plan
terraform apply
cmp server.txt server-backup.txt
cat server.txt deployment-status.txt
terraform plan

# After reviewing the destruction plan:
terraform plan -destroy
terraform destroy
terraform state list
ls -la
rm -f tfplan
```

| Verification | Expected result |
|---|---|
| Initial plan | 3 managed resources to add; identity lookup succeeds |
| File contents | Server and backup match; status contains its independent string |
| Permissions | Normally `644` on the three files, subject to execution environment |
| Modification | Server and backup content updated; inspect any planned replacements |
| Final normal plan | No changes, provided no external drift occurred |
| Cleanup | Three managed resources destroyed; no managed addresses remain |

The reference solution and expected outputs are provided for self-checking. Actual completion depends on running and verifying the labs in your environment.

<a id="section-26"></a>
## 26. Production Best Practices

| Practice | Why it matters |
|---|---|
| Constrain provider versions and commit the lock file | Repeatable installations and controlled upgrades |
| Separate files by responsibility | Clear code reviews and maintenance |
| Use descriptive logical names | Easier navigation and troubleshooting |
| Prefer attribute references over unnecessary `depends_on` | More precise dependency graph |
| Read the provider schema before implementing a resource | Avoid unsupported arguments and unsafe defaults |
| Use short-lived credentials and least privilege | Limit credential exposure |
| Check account and region before planning | Prevent changes in the wrong environment |
| Review every plan and replacement | Prevent unintended disruption or data loss |
| Use saved plans with approval controls | Apply the reviewed change rather than silently generating a different plan |
| Protect state, plans and credentials | They can contain secrets and infrastructure metadata |
| Use a sandbox for learning | Avoid production impact |
| Avoid local files for shared production infrastructure | They depend on the filesystem of the execution host |

### Recommended Git ignore rules

Create or update the repository's `.gitignore`:

```gitignore
# Terraform working directories
**/.terraform/*

# Sensitive state and saved plans
*.tfstate
*.tfstate.*
*.tfplan
**/tfplan

# Local variable files that may contain secrets
*.tfvars
*.tfvars.json

# Crash logs
crash.log
crash.*.log

# Generated Phase 02 lab files
application.txt
backup.txt
status.txt
server.txt
server-backup.txt
deployment-status.txt
```

Do **not** ignore `.terraform.lock.hcl`. These ignore rules do not remove files already tracked by Git. Check `git status` and staged changes; if credentials were exposed, rotate or revoke them rather than relying on deletion alone.

### Publish notes to GitHub

Suggested structure:

```text
Terraform-Learning/
├── .gitignore
├── Phase-01-Fundamentals/
└── Phase-02-HCL-and-Resources/
    ├── README.md
    ├── versions.tf
    ├── providers.tf
    ├── main.tf
    └── .terraform.lock.hcl
```

Save this document as `Phase-02-HCL-and-Resources/README.md`. Add only the intended documentation and sanitized configuration files to the index. Once you have completed the exercises, you can commit them from your repository root:

```bash
git status
git add .gitignore Phase-02-HCL-and-Resources/
git diff --cached
git commit -m "Document Phase 02: HCL, providers, resources and dependencies"
git push origin main
```

Adapt the directory and branch names to your repository. Do not publish AWS identity output or saved plans/state.

<a id="section-27"></a>
## 27. Official Documentation Links

| Topic | Official documentation |
|---|---|
| Terraform configuration language | [HashiCorp Developer](https://developer.hashicorp.com/terraform/language) |
| Terraform block | [Terraform settings](https://developer.hashicorp.com/terraform/language/terraform) |
| Provider requirements | [Provider requirements](https://developer.hashicorp.com/terraform/language/providers/requirements) |
| Provider configuration | [Providers](https://developer.hashicorp.com/terraform/language/providers/configuration) |
| Resources | [Resource syntax](https://developer.hashicorp.com/terraform/language/resources/syntax) |
| Version constraints | [Version constraints](https://developer.hashicorp.com/terraform/language/expressions/version-constraints) |
| Dependency lock file | [Dependency locking](https://developer.hashicorp.com/terraform/language/files/dependency-lock) |
| Explicit dependencies | [depends_on](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on) |
| Dependency graph | [terraform graph](https://developer.hashicorp.com/terraform/cli/commands/graph) |
| Initialization | [terraform init](https://developer.hashicorp.com/terraform/cli/commands/init) |
| Execution plans | [terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan) |
| Apply | [terraform apply](https://developer.hashicorp.com/terraform/cli/commands/apply) |
| Style and Git | [Terraform style guide](https://developer.hashicorp.com/terraform/language/style) |
| AWS provider | [Terraform Registry — AWS](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) |
| Local provider | [Terraform Registry — Local](https://registry.terraform.io/providers/hashicorp/local/latest/docs) |
| AWS identity data source | [aws_caller_identity](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/caller_identity) |
| Local file resource | [local_file](https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file) |
| AWS CLI temporary login | [AWS console credentials login](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html) |

---

**Next:** Phase 03 — Variables, Outputs, Locals and Data Sources.

# Phase 08 — Multi-environment AWS infrastructure with Terraform

Development, staging and production use the same Terraform network module with separate inputs and S3 state files. This lab deploys development and staging, changes one development tag and checks that staging stays unchanged. Production is a plan-only exercise.

## Contents

| No. | Topic |
|---|---|
| 01 | [What is an environment?](#p1) |
| 02 | [How the repository works](#p2) |
| 03 | [Check the AWS account and state paths](#p3) |
| 04 | [Create all folders and files](#p4) |
| 05 | [Build the shared network module](#p5) |
| 06 | [Configure the three root modules](#p6) |
| 07 | [Configure separate S3 backends and inputs](#p7) |
| 08 | [Deploy development and staging](#p8) |
| 09 | [Preview production without deployment](#p9) |
| 10 | [Prove that a dev change stays in dev](#p10) |
| 11 | [CLI workspaces and directory separation](#p11) |
| 12 | [Shared infrastructure and blast radius](#p12) |
| 13 | [GitHub workflow and promotion](#p13) |
| 14 | [Cleanup and command summary](#p14) |
| 15 | [Official documentation](#p15) |

<a name="p1"></a>

## 01. What is an environment?

An **environment** is a separate deployment of an application and its supporting infrastructure. For example, developers can test changes to a development network while the staging network stays available for release testing.

| Environment | Purpose | VPC CIDR | Lab action |
|---|---|---|---|
| Development | Try changes | `10.10.0.0/16` | Deploy and modify |
| Staging | Test a release before production | `10.20.0.0/16` | Deploy and compare |
| Production | Serve users | `10.30.0.0/16` | Preview only |

All three configurations use the same AWS sandbox profile. The production folder simulates a release plan. It has no production account or deployment approval mechanism.

<a name="p2"></a>

## 02. How the repository works

A **root module** is the folder where Terraform runs. A **child module** is reusable code a root calls. The repository contains three roots and one child.

```mermaid
flowchart TD
    M["Shared network module"] --> D["Dev root"]
    M --> S["Staging root"]
    M --> P["Prod root"]
    D --> DS["Dev state · 3 resources"]
    S --> SS["Staging state · 3 resources"]
    P --> PS["Separate prod key · plan only"]
```

| Change | Which plans need review? |
|---|---|
| Change `environments/dev/terraform.tfvars` | Development |
| Change `modules/network/main.tf` | All three roots |
| Change an S3 backend key | The affected root needs a state migration or reconfiguration decision before deployment |

**The important distinction** — separate state keeps resource records independent. A shared module edit can still affect every environment the next time each root runs.

<a name="p3"></a>

## 03. Check the AWS account and state paths

**Remote state** is Terraform’s record of the resource IDs it manages. A **key** is the object's exact name inside S3. **Locking** helps prevent two Terraform operations from writing the same state at once.

### Lab 1 — Check the sandbox before writing code

1. Open the AWS Console and select **US East (N. Virginia)**. In the account menu, confirm your sandbox account. Compare its account number with the one returned below.
2. Open **VPC → Your VPCs**. Confirm capacity for two additional VPCs, each with two subnets. The lab assumes at least two available standard Availability Zones.
3. Open **S3 → General purpose buckets**. Select the existing lab state bucket in `us-east-1`. Confirm versioning is enabled and public access is blocked. Copy the exact bucket name.
4. Under **Objects**, turn on **Show versions** and check the three paths below. Use fresh paths for a new lab. If a key already contains state or a delete marker, identify the deployment first.

```bash
aws sts get-caller-identity --profile devops-lab --query Account --output text
```

| Root | Exact key in the same bucket |
|---|---|
| dev | `phase-08/dev/terraform.tfstate` |
| staging | `phase-08/staging/terraform.tfstate` |
| prod | `phase-08/prod/terraform.tfstate` |

**Why a wrong path can still work** — `dev/phase-08/terraform.tfstate` and `phase-08/dev/terraform.tfstate` are different objects. Terraform can initialize an unused key successfully. If a previously deployed root suddenly proposes creating every resource again, stop and check the key, account, region and workspace. Never delete state to fix a path mismatch.

If a previous phase's state was deleted while AWS resources may still exist, check **Show versions** and reconcile that deployment separately. A new Phase 08 key cannot recover earlier resource IDs.

The profile needs access to these state and lock paths and permission to manage the lab network. Older IAM policies may allow only a Phase 05 prefix. S3 requests and stored versions may incur charges. This project creates no EC2 instances, NAT gateways or public IP addresses.

<a name="p4"></a>

## 04. Create all folders and files

### Lab 2 — Prepare the project

Use a new folder. Run these Bash commands once on your CentOS machine.

```bash
mkdir -p ~/terraform-learning/phase-08
cd ~/terraform-learning/phase-08
mkdir -p modules/network environments/{dev,staging,prod} workspace-demo
touch .gitignore README.md
touch modules/network/{versions.tf,variables.tf,main.tf,outputs.tf}
touch environments/{dev,staging,prod}/{versions.tf,providers.tf,backend.tf,main.tf,terraform.tfvars}
touch workspace-demo/main.tf
```

Open **File → Open Folder → phase-08** in your editor. Save these notes as `README.md`. All project commands below use `-chdir`, so keep the terminal in **phase-08**. Terraform switches into the named folder for that command only.

| Folder | What belongs here |
|---|---|
| `modules/network/` | Reusable VPC and subnet configuration |
| `environments/dev/` | Development root, inputs and state path |
| `environments/staging/` | Staging root, inputs and state path |
| `environments/prod/` | Production simulation root, inputs and state path |
| `workspace-demo/` | Separate local exercise without AWS resources |

### .gitignore

```gitignore
**/.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tfplan
**/backend.tf
*.auto.tfvars
*.auto.tfvars.json
*.secret.tfvars
*.pem
.env
crash*.log
```

The three `terraform.tfvars` files below contain only public lab values. Never add credentials to them. Commit the provider lock files from each root. The local `backend.tf` files are ignored here. For GitHub, copy each sanitized backend example from Section 7 into its matching folder as `backend.tf.example`. Restore the active files with the correct bucket before initializing a new checkout.

<a name="p5"></a>

## 05. Build the shared network module

### Lab 3 — Define the network once

The child takes three inputs. The environment supplies a name, a network range and an owner. A **tag** is a key-value label attached to an AWS resource. The owner tag will let us test isolation without replacing infrastructure.

### modules/network/versions.tf

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.92"
    }
  }
}
```

### modules/network/variables.tf

```hcl
variable "environment" {
  type = string
}

variable "cidr" {
  type = string
}

variable "owner" {
  type = string
}
```

### modules/network/main.tf

```hcl
data "aws_availability_zones" "available" {
  state = "available"

  filter {
    name   = "zone-type"
    values = ["availability-zone"]
  }
}

locals {
  prefix = "phase08-${var.environment}"
  tags = {
    Environment = var.environment
    Owner       = var.owner
    ManagedBy   = "Terraform"
  }
}

resource "aws_vpc" "main" {
  cidr_block           = var.cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = merge(local.tags, {
    Name = "${local.prefix}-vpc"
  })
}

resource "aws_subnet" "app" {
  for_each = {
    app-a = 1
    app-b = 2
  }

  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.cidr, 8, each.value)
  availability_zone       = data.aws_availability_zones.available.names[each.value - 1]
  map_public_ip_on_launch = false

  tags = merge(local.tags, {
    Name = "${local.prefix}-${each.key}"
  })
}
```

### modules/network/outputs.tf

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_ids" {
  value = { for key, subnet in aws_subnet.app : key => subnet.id }
}
```

The module assumes a /16 VPC and creates two /24 subnets. For dev, the numbers 1 and 2 produce `10.10.1.0/24` and `10.10.2.0/24`. Both subnets use local VPC routing only.

<a name="p6"></a>

## 06. Configure the three root modules

### Lab 4 — Connect each environment to the module

Copy each of the following three blocks into the matching filename **in all three environment folders**. Only the backend and input files differ between environments.

### versions.tf — same in dev, staging and prod

```hcl
terraform {
  required_version = ">= 1.10.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.92"
    }
  }
}
```

### providers.tf — same in dev, staging and prod

```hcl
provider "aws" {
  profile = "devops-lab"
  region  = "us-east-1"
}
```

### main.tf — same in dev, staging and prod

```hcl
variable "environment" {
  type = string
}

variable "cidr" {
  type = string
}

variable "owner" {
  type = string
}

module "network" {
  source      = "../../modules/network"
  environment = var.environment
  cidr        = var.cidr
  owner       = var.owner
}

output "vpc_id" {
  value = module.network.vpc_id
}

output "subnet_ids" {
  value = module.network.subnet_ids
}
```

**Reading the path** — From `environments/dev`, the first `..` goes up to `environments` and the second goes up to `phase-08`. Terraform then enters `modules/network`.

The root declarations accept the values from the root's input file. The child declarations define what that module accepts. The `module` block connects them.

<a name="p7"></a>

## 07. Configure separate S3 backends and inputs

A **backend** tells Terraform where to store state. A **variable file** supplies values to the current root. Terraform loads `terraform.tfvars` automatically, so no `-var-file` option is needed.

Replace `REPLACE-WITH-YOUR-STATE-BUCKET` in all three backend files with the same plain bucket name. Leave each key exactly as shown.

### environments/dev/backend.tf

```hcl
terraform {
  backend "s3" {
    bucket       = "REPLACE-WITH-YOUR-STATE-BUCKET"
    key          = "phase-08/dev/terraform.tfstate"
    region       = "us-east-1"
    profile      = "devops-lab"
    encrypt      = true
    use_lockfile = true
  }
}
```

### environments/dev/terraform.tfvars

```hcl
environment = "dev"
cidr        = "10.10.0.0/16"
owner       = "DevOps"
```

### environments/staging/backend.tf

```hcl
terraform {
  backend "s3" {
    bucket       = "REPLACE-WITH-YOUR-STATE-BUCKET"
    key          = "phase-08/staging/terraform.tfstate"
    region       = "us-east-1"
    profile      = "devops-lab"
    encrypt      = true
    use_lockfile = true
  }
}
```

### environments/staging/terraform.tfvars

```hcl
environment = "staging"
cidr        = "10.20.0.0/16"
owner       = "DevOps"
```

### environments/prod/backend.tf

```hcl
terraform {
  backend "s3" {
    bucket       = "REPLACE-WITH-YOUR-STATE-BUCKET"
    key          = "phase-08/prod/terraform.tfstate"
    region       = "us-east-1"
    profile      = "devops-lab"
    encrypt      = true
    use_lockfile = true
  }
}
```

### environments/prod/terraform.tfvars

```hcl
environment = "prod"
cidr        = "10.30.0.0/16"
owner       = "DevOps"
```

Before proceeding, compare all three keys side by side. The directory name alone cannot protect you from accidentally pointing two roots at the same object. Use the default workspace for the AWS roots.

<a name="p8"></a>

## 08. Deploy development and staging

### Lab 5 — Development

```bash
terraform -chdir=environments/dev init
terraform -chdir=environments/dev apply
```

Read the proposed changes before entering `yes`. Expect **3 to add, 0 to change, 0 to destroy**. Confirm the VPC CIDR is `10.10.0.0/16`. Stop if Terraform asks to migrate existing state or targets another environment.

**AWS Console** — Open **VPC → Your VPCs** and search for `phase08-dev-vpc`. Record its ID privately. Under **Subnets**, filter by the VPC ID. Confirm both subnets are in different AZs. In **S3 → your bucket → phase-08 → dev**, confirm the state object exists.

### Lab 6 — Staging

```bash
terraform -chdir=environments/staging init
terraform -chdir=environments/staging apply
```

Expect **3 additions** with `10.20.0.0/16`. If Terraform proposes modifying or replacing the dev VPC, cancel immediately and check the staging backend. Verify the staging resources in the same console screens.

| Check | Development | Staging |
|---|---|---|
| VPC Name tag | `phase08-dev-vpc` | `phase08-staging-vpc` |
| First subnet | `10.10.1.0/24` | `10.20.1.0/24` |
| Second subnet | `10.10.2.0/24` | `10.20.2.0/24` |
| Initial Owner tag | `DevOps` | `DevOps` |
| State folder | `phase-08/dev/` | `phase-08/staging/` |

The VPC IDs must differ. The Terraform resource address `module.network.aws_vpc.main` is identical in both deployments because each root has its own state.

<a name="p9"></a>

## 09. Preview production without deployment

### Lab 7 — Review a production plan

```bash
terraform -chdir=environments/prod init
terraform -chdir=environments/prod plan
```

Check for three proposed additions, the `phase08-prod-vpc` name and `10.30.0.0/16`. **Stop after the plan.** No production VPC should appear in the AWS Console. A plan can read AWS data and use backend locking. The presence of a state or lock object alone does not prove that a VPC was deployed.

<a name="p10"></a>

## 10. Prove that a dev change stays in dev

### Lab 8 — Change one tag

Change only **environments/dev/terraform.tfvars** to the following values.

```hcl
environment = "dev"
cidr        = "10.10.0.0/16"
owner       = "Platform"
```

```bash
terraform -chdir=environments/dev apply
```

Before approving, look for **0 to add, 3 to change, 0 to destroy**. The owner should change on the VPC and both subnets. Cancel if a replacement appears. After applying, check the staging plan.

```bash
terraform -chdir=environments/staging plan
```

**Success check** — Expect **No changes** in staging. In **VPC → Your VPCs → Tags**, verify dev shows `Platform` and staging shows `DevOps`. Both VPC IDs must be unchanged. If staging also changes, check whether you edited the shared module, copied the changed input into both roots or used the same backend key.

<a name="p11"></a>

## 11. CLI workspaces and directory separation

A **CLI workspace** selects one of several states for a single root configuration. For example, a temporary test deployment could use a workspace called `preview`. Switching workspaces does not automatically switch AWS profiles or variable files.

### Lab 9 — Practice locally without touching AWS

Use only **workspace-demo/main.tf**. The built-in `terraform_data` resource stores a label in local state. This exercise creates no AWS infrastructure.

```hcl
resource "terraform_data" "label" {
  input = terraform.workspace
}

output "workspace_name" {
  value = terraform_data.label.output
}
```

```bash
terraform -chdir=workspace-demo init
terraform -chdir=workspace-demo workspace new preview
terraform -chdir=workspace-demo apply
terraform -chdir=workspace-demo workspace select default
terraform -chdir=workspace-demo state list
```

Approve the single local resource in `preview`. Its output should be `preview`. In a fresh `default` workspace the list is empty or Terraform reports no state. The preview object still exists. Return to its workspace for cleanup.

```bash
terraform -chdir=workspace-demo workspace select preview
terraform -chdir=workspace-demo destroy
terraform -chdir=workspace-demo workspace select default
terraform -chdir=workspace-demo workspace delete preview
```

| Decision | Separate root directories | CLI workspaces |
|---|---|---|
| Configuration | Each root can differ | One root |
| Backend | Each root can have its own backend and profile | Same configured backend |
| Selected by | Directory or `-chdir` | Active workspace |
| Example | Dev, staging and production with different permissions | Temporary copies of the same configuration |

Separate workspace names alone do not create independent access controls. Use dedicated roles and account boundaries where production requires them.

<a name="p12"></a>

## 12. Shared infrastructure and blast radius

**Shared code** means the same module creates different VPCs. **Shared infrastructure** means multiple deployments use one real object, such as a central DNS zone. Its lifecycle should belong to one designated state.

A **stack** is a group of resources managed together. **Blast radius** describes how much a mistake could affect. For example, a change to a web service should not be able to delete a shared network.

| Stack | Example responsibility | Example future state key |
|---|---|---|
| Network | VPCs, subnets and routing | `dev/network/terraform.tfstate` |
| Application | EC2, service roles and security groups | `dev/application/terraform.tfstate` |
| Shared services | DNS zones or shared logging | `shared/services/terraform.tfstate` |

These are design examples. Do not change the active Phase 08 keys. Splitting a live state requires a deliberate migration.

<a name="p13"></a>

## 13. GitHub workflow and promotion

A **monorepo** holds modules and environment roots in one repository, as in this lab. **Multiple repositories** can separate module releases from the configurations that consume them. A local module changed in a monorepo is immediately visible to every root using that checkout.

### Lab 10 — Review a change through GitHub

A **pull request** lets the team review changes before merging. **Promotion** means deploying a reviewed change to the next environment after verification.

1. In the GitHub repository, open the branch selector. Create a branch named `phase08/dev-owner` from the original lab configuration.
2. Open `environments/dev/terraform.tfvars` and select **Edit**. Apply the owner change from Lab 8, then commit to the branch. If already committed on a feature branch, use that branch.
3. Open **Pull requests → New pull request**. Choose the main branch as base and your feature branch as compare.
4. In **Files changed**, verify that only the intended dev input changed. In the description record the expected three tag updates and the unchanged staging plan. Keep private IDs, state and saved plans out of the pull request.
5. For a shared module change, review plans for all three roots at the same Git revision. Deploy dev, verify it, then deploy staging. Production approval and deployment belong to a separate controlled workflow.

GitHub merging by itself does not run Terraform unless automation is configured. This lab includes no automatic deployment. The production root remains plan-only. Never promote by copying a state file or reusing a saved plan from another environment.

<a name="p14"></a>

## 14. Cleanup and command summary

Destroy each deployed network from its own root. Review the three resource addresses and VPC ID at each prompt. Do not remove the state files through S3.

```bash
terraform -chdir=environments/staging destroy
terraform -chdir=environments/dev destroy
```

In **VPC → Your VPCs**, check that both recorded IDs have disappeared. In **Subnets**, search for `phase08-`. No lab subnets should remain. Leave the backend bucket and state history intact. The production plan created no workload to destroy.

| Task | Command pattern |
|---|---|
| Initialize one root | `terraform -chdir=environments/dev init` |
| Preview | `terraform -chdir=environments/dev plan` |
| Deploy after review | `terraform -chdir=environments/dev apply` |
| Display resource IDs | `terraform -chdir=environments/dev output` |
| Check active workspace if uncertain | `terraform -chdir=environments/dev workspace show` |
| Clean up that root | `terraform -chdir=environments/dev destroy` |

**If a command fails** — A missing module often means the relative path is wrong. An unexpected input prompt usually means the matching `terraform.tfvars` is absent or misnamed. An S3 access error may mean the profile lacks permissions on the new prefix. If one environment shows another's resource IDs, stop before applying or destroying anything.

<a name="p15"></a>

## 15. Official documentation

| Topic | Reference |
|---|---|
| Inputs | [Terraform variable files](https://developer.hashicorp.com/terraform/language/values/variables) |
| Reuse | [Module sources](https://developer.hashicorp.com/terraform/language/modules/sources) |
| State | [S3 backend and locking](https://developer.hashicorp.com/terraform/language/backend/s3) |
| Workspaces | [Workspace behavior and limitations](https://developer.hashicorp.com/terraform/language/state/workspaces) · [Workspace deletion](https://developer.hashicorp.com/terraform/cli/commands/workspace/delete) |
| Change review | [Create a GitHub pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) |

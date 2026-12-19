# Phase 06 — Terraform Modules and Reusable AWS Infrastructure

A Terraform module groups related infrastructure into reusable code. This phase moves an existing VPC and two subnets into a network module, then uses a security module twice to create separate rules for two applications.

## Table of contents

| No. | Topic |
|---|---|
| 01 | [What is a Terraform module?](#p1) |
| 02 | [Root and child modules](#p2) |
| 03 | [Directory structure](#p3) |
| 04 | [Reading a module block](#p4) |
| 05 | [Module sources](#p5) |
| 06 | [Inputs and outputs](#p6) |
| 07 | [Module composition and dependencies](#p7) |
| 08 | [Repeat a module with count or for_each](#p8) |
| 09 | [Provider inheritance and aliases](#p9) |
| 10 | [Versions and upgrades](#p10) |
| 11 | [Refactor existing infrastructure into a module](#p11) |
| 12 | [Build and reuse the security module](#p12) |
| 13 | [Deployment, modification and cleanup](#p13) |
| 14 | [Essential commands in order](#p14) |
| 15 | [Production practices and official documentation](#p15) |

<a name="p1"></a>

## 01. What is a Terraform module?

A **module** is a directory of Terraform configuration files that Terraform evaluates together. You already used a module in Phase 05 when you ran Terraform from your network project folder.

**Example** — A web service needs TCP 443 and an internal API needs TCP 8080. Both need a named security group in the same VPC. Write the security group and rule once. Call that module with a different name and port for each service.

| Term | Meaning | Example |
|---|---|---|
| Module definition | The reusable code | `modules/security` |
| Module call | A block asking Terraform to use that code | `module "security"` |
| Module instance | One concrete use of the code | `module.security["web"]` |
| Resource instance | One object managed inside it | `module.security["web"].aws_security_group.this` |

<a name="p2"></a>

## 02. Root and child modules

The **root module** is the folder where you run Terraform. A **child module** is a folder the parent explicitly calls with a `module` block. Terraform does not run every subfolder automatically.

```mermaid
flowchart TD
  R["Root · phase-06"] --> N["Child · network"]
  R --> S["Child · security"]
  N --> V["One VPC and two subnets"]
  S --> W["Web group and TCP 443 rule"]
  S --> A["API group and TCP 8080 rule"]
```

All these objects belong to the same root deployment and share the Phase 06 state key. A child folder does not create a new backend or separate state file.

<a name="p3"></a>

## 03. Directory structure

Use **File → Open Folder** in your editor to open a new, empty `phase-06` folder. Create files with **New File** and folders with **New Folder**. The table shows the final layout. Create files in the order given in Sections 11–12.

| Location | Files | Responsibility |
|---|---|---|
| `phase-06/` | `versions.tf`, `providers.tf`, `backend.tf` | Configure Terraform, AWS and S3 |
| `phase-06/` | `main.tf`, `moved.tf`, `outputs.tf` | Call modules, preserve addresses and show IDs |
| `phase-06/modules/network/` | `versions.tf`, `variables.tf`, `main.tf`, `outputs.tf` | Define the VPC and subnets |
| `phase-06/modules/security/` | `versions.tf`, `variables.tf`, `main.tf`, `outputs.tf` | Define one security group and rule |
| `phase-06/` | `.gitignore` | Keep local state, plans and private settings out of Git |

**Reading guide** — Sections 4–10 explain syntax with examples. Start copying project files at [Section 11](#p11). Run every project command from the root folder.

<a name="p4"></a>

## 04. Reading a module block

```hcl
module "network" {
  source = "./modules/network"
  name   = "phase06"
  cidr   = "10.60.0.0/16"
}
```

| Part | Meaning |
|---|---|
| `module` | Calls a reusable configuration |
| `"network"` | The name this parent uses to reference the call |
| `source` | Where Terraform finds the child code |
| `name` and `cidr` | Inputs declared by this particular child module |
| `module.network.vpc_id` | Reads the child output called `vpc_id` |

**Common mistake** — A module argument must match a variable declared by the child. If the child declares `variable "cidr"`, passing `vpc_cidr = ...` produces an unsupported argument error.

<a name="p5"></a>

## 05. Module sources

A **source** tells Terraform where to find a module. This project runs only local modules. The remote examples are for reading source syntax.

| Location | Example | How to select a release |
|---|---|---|
| Local folder | `source = "./modules/network"` | Commit the folder with the project |
| Git repository | `source = "git::https://github.com/terraform-aws-modules/terraform-aws-vpc.git?ref=v5.21.0"` | Git tag or commit in `ref` |
| Public Registry | `source = "terraform-aws-modules/vpc/aws"` | Set `version` in the module block |

**Registry example** — Open the [VPC module](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/5.21.0). Choose a release, read **Inputs**, **Outputs** and **Dependencies**, then inspect **Examples**. The following standalone call shows how the source and version fit together. Do not add it to this lab.

```hcl
module "example_vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.21.0"

  name = "example"
  cidr = "10.70.0.0/16"
}
```

A public module can create additional resources with its defaults. Read its plan and dependencies before using it in a real account.

<a name="p6"></a>

## 06. Inputs and outputs

An **input** is a value the caller supplies. An **output** is a result the child exposes. Intermediate resource attributes stay inside the child unless the child publishes them.

| Step | Code | Meaning |
|---|---|---|
| Parent supplies a value | `cidr = "10.60.0.0/16"` | Choose the VPC range |
| Child declares an input | `variable "cidr" { type = string }` | Accept text |
| Child uses the value | `cidr_block = var.cidr` | Assign the range |
| Child declares an output | `output "vpc_id" { value = aws_vpc.main.id }` | Expose the ID |
| Parent reads the output | `module.network.vpc_id` | Supply that ID to another module |

The root can pass a literal such as `"phase06"` directly to a module. No root variable file is needed here. A child output appears in `terraform output` only if the root exposes it too.

<a name="p7"></a>

## 07. Module composition and dependencies

**Composition** means connecting small modules to build a larger deployment. The network module owns the VPC. The security module needs its ID to place a security group in it.

```mermaid
flowchart TD
  V["aws_vpc.main.id"] --> O["Network output · vpc_id"]
  O --> R["Root · module.network.vpc_id"]
  R --> I["Security input · var.vpc_id"]
  I --> G["Security group in that VPC"]
```

The expression `vpc_id = module.network.vpc_id` creates an implicit dependency. Terraform waits for the required VPC ID. An extra `depends_on` would be redundant. Reserve it for a real dependency that no expression captures.

<a name="p8"></a>

## 08. Repeat a module with count or for_each

| Requirement | Choice | Resulting address |
|---|---|---|
| One optional instance | `count = terraform.workspace == "default" ? 1 : 0` | `module.example[0]` when enabled |
| Named application instances | `for_each = { web = 443, api = 8080 }` | `module.security["web"]` and `module.security["api"]` |

**Example of count** — This alternative would create one optional group when the condition is true. It is a syntax example only.

```hcl
module "optional_web" {
  source = "./modules/security"
  count  = terraform.workspace == "default" ? 1 : 0

  name        = "phase06-optional"
  vpc_id      = module.network.vpc_id
  source_cidr = module.network.vpc_cidr
  port        = 443
}
```

Use one repetition method per block. The project uses `for_each` because each application has a stable name. Changing the port for `api` affects its rule. Renaming the key changes the module address and needs a planned move if the objects must be preserved.

<a name="p9"></a>

## 09. Provider inheritance and aliases

A **provider configuration** tells Terraform which account and region to use. A **provider requirement** tells Terraform which plugin the module needs. The root configures AWS once. Each child declares the AWS plugin in its own `versions.tf` and inherits the default configuration.

An **alias** gives another configuration of the same provider a name. For example, a second network might belong in another region. This standalone illustration shows the explicit mapping. Leave it out of the project.

```hcl
provider "aws" {
  alias   = "west"
  region  = "us-west-2"
  profile = "devops-lab"
}

module "western_network" {
  source = "./modules/network"
  name   = "west"
  cidr   = "10.80.0.0/16"

  providers = {
    aws = aws.west
  }
}
```

Here the child's ordinary `aws` provider uses the root's `aws.west` configuration. If a child directly refers to an alias such as `aws.replica`, it must declare that alias in `configuration_aliases`. This lab needs only the default configuration.

<a name="p10"></a>

## 10. Versions and upgrades

A **version constraint** limits allowed releases. In this project the root selects AWS provider `~> 5.92`, meaning 5.92 or later within 5.x. Child modules specify a compatible minimum. Terraform selects a provider version satisfying all requirements.

| Change | Action |
|---|---|
| Edit a resource inside an existing local module | Review a fresh plan. The edited code is read directly. |
| Add a module or change its source | Run `terraform init` again. |
| Change a Registry module version | Select the new release, initialize and review the plan. |
| Intentionally upgrade allowed dependencies | Use `terraform init -upgrade` in a review branch and inspect provider and infrastructure changes. |

The dependency lock file records provider selections. Remote module versions are controlled separately through Registry version constraints or Git references. Keep the version used in production explicit.

<a name="p11"></a>

## 11. Refactor existing infrastructure into a module

**Refactoring** changes the organization of code while preserving the underlying AWS resources. A `moved` block tells Terraform which previous address belongs to which new address. The lab first creates a small network in Phase 06 so you can safely practice this operation.

### Lab 1 — Prepare a separate state key

1. Open **AWS Console → S3 → General purpose buckets**. Select the Phase 05 lab bucket in **US East (N. Virginia)**. Check **Properties → Bucket Versioning** is enabled and **Permissions → Block public access** is on.
2. In **Objects**, check that `dev/phase-06/terraform.tfstate` is unused, including previous versions. Do not reuse the Phase 05 key. If the bucket is missing, first complete the S3 setup in Phase 05.
3. Open the root folder in your editor. Create the following files. Replace the bucket placeholder once with the actual bucket name. The lab assumes your existing `devops-lab` profile, two available standard AZs and a sandbox where `10.60.0.0/16` is suitable.

### .gitignore

```gitignore
**/.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tfplan
crash*.log
.env
*.pem
backend.tf
```

The local backend file is excluded from Git because it contains the chosen bucket name. Recreate it from this section before initializing a fresh checkout. Commit the generated provider lock file.

### versions.tf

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

### providers.tf

```hcl
provider "aws" {
  region  = "us-east-1"
  profile = "devops-lab"
}
```

### backend.tf

```hcl
terraform {
  backend "s3" {
    bucket       = "REPLACE-WITH-YOUR-PHASE-05-BUCKET"
    key          = "dev/phase-06/terraform.tfstate"
    region       = "us-east-1"
    profile      = "devops-lab"
    encrypt      = true
    use_lockfile = true
  }
}
```

### Lab 2 — Create the baseline network

Create the first version of the root **main.tf**. The subnet keys select two different Availability Zones and two /24 CIDRs.

```hcl
data "aws_availability_zones" "available" {
  state = "available"

  filter {
    name   = "zone-type"
    values = ["availability-zone"]
  }
}

resource "aws_vpc" "main" {
  cidr_block = "10.60.0.0/16"

  tags = {
    Name = "phase06-vpc"
  }
}

resource "aws_subnet" "app" {
  for_each = {
    app-a = 1
    app-b = 2
  }

  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet("10.60.0.0/16", 8, each.value)
  availability_zone       = data.aws_availability_zones.available.names[each.value - 1]
  map_public_ip_on_launch = false

  tags = {
    Name = "phase06-${each.key}"
  }
}
```

Open **Terminal → New Terminal** in the root. Compare the first command's account number with the AWS Console account menu.

```bash
aws sts get-caller-identity --profile devops-lab --query Account --output text
terraform init
terraform apply
```

Stop if the account differs or initialization proposes migrating existing state. Approve only **3 to add, 0 to change, 0 to destroy** in the empty sandbox.

**AWS Console check** — Under **VPC → Your VPCs**, locate `phase06-vpc`. Under **Subnets**, filter by its VPC ID. Record the VPC ID and both subnet IDs privately. Expect `phase06-app-a` and `phase06-app-b` in different zones. In S3 confirm the new state object is under **dev → phase-06**.

### Lab 3 — Move the network into a child module

Create **modules → network** inside your project. Each heading below is the path relative to the root.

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
variable "name" {
  type = string
}

variable "cidr" {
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

resource "aws_vpc" "main" {
  cidr_block = var.cidr

  tags = {
    Name = "${var.name}-vpc"
  }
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

  tags = {
    Name = "${var.name}-${each.key}"
  }
}
```

### modules/network/outputs.tf

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "vpc_cidr" {
  value = aws_vpc.main.cidr_block
}

output "subnet_ids" {
  value = { for key, subnet in aws_subnet.app : key => subnet.id }
}
```

### Root main.tf — replace the entire baseline file

```hcl
module "network" {
  source = "./modules/network"
  name   = "phase06"
  cidr   = "10.60.0.0/16"
}
```

### Root moved.tf

```hcl
moved {
  from = aws_vpc.main
  to   = module.network.aws_vpc.main
}

moved {
  from = aws_subnet.app
  to   = module.network.aws_subnet.app
}
```

The second block moves both instances together because their keys stay the same. The Availability Zone lookup is a data source and can be read again.

```bash
terraform init
terraform apply
```

**Read the plan before typing yes.** Expect address moves with **0 to add, 0 to change, 0 to destroy**. If the plan proposes replacement, answer `no`. Check the old names, new paths, subnet keys, CIDRs, region and state key. Do not import these resources again.

| Before | After |
|---|---|
| `aws_vpc.main` | `module.network.aws_vpc.main` |
| `aws_subnet.app["app-a"]` | `module.network.aws_subnet.app["app-a"]` |
| `aws_subnet.app["app-b"]` | `module.network.aws_subnet.app["app-b"]` |

Refresh the VPC Console. The three AWS IDs must match Lab 2. Keep `moved.tf` in the root as the record of this refactoring.

<a name="p12"></a>

## 12. Build and reuse the security module

### Lab 4 — Create one security group and one rule per service

Create the folder **modules → security**. Each instance accepts a group name, VPC ID, permitted source range and TCP port.

### modules/security/versions.tf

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

### modules/security/variables.tf

```hcl
variable "name" {
  type = string
}

variable "vpc_id" {
  type = string
}

variable "source_cidr" {
  type = string
}

variable "port" {
  type = number
}
```

### modules/security/main.tf

```hcl
resource "aws_security_group" "this" {
  name        = var.name
  description = "Internal application traffic"
  vpc_id      = var.vpc_id

  tags = {
    Name = var.name
  }
}

resource "aws_vpc_security_group_ingress_rule" "internal" {
  security_group_id = aws_security_group.this.id
  ip_protocol       = "tcp"
  from_port         = var.port
  to_port           = var.port
  cidr_ipv4         = var.source_cidr
}
```

### modules/security/outputs.tf

```hcl
output "security_group_id" {
  value = aws_security_group.this.id
}
```

### Root main.tf — complete final version

Replace the root `main.tf` with the block below. The previous network call is included once.

```hcl
module "network" {
  source = "./modules/network"
  name   = "phase06"
  cidr   = "10.60.0.0/16"
}

module "security" {
  source = "./modules/security"

  for_each = {
    web = 443
    api = 8080
  }

  name        = "phase06-${each.key}"
  vpc_id      = module.network.vpc_id
  source_cidr = module.network.vpc_cidr
  port        = each.value
}
```

### Root outputs.tf

```hcl
output "vpc_id" {
  value = module.network.vpc_id
}

output "subnet_ids" {
  value = module.network.subnet_ids
}

output "security_group_ids" {
  value = { for key, group in module.security : key => group.security_group_id }
}
```

```mermaid
flowchart TD
  V["VPC · 10.60.0.0/16"] --> A["app-a · 10.60.1.0/24"]
  V --> B["app-b · 10.60.2.0/24"]
  V --> W["phase06-web"]
  V --> P["phase06-api"]
  W --> H["Internal TCP 443"]
  P --> I["Internal TCP 8080"]
```

Both groups use the VPC CIDR as their inbound source. No EC2 workload is attached. This lab verifies the infrastructure definitions only. It does not test application connectivity or create a NAT gateway, public IP or internet gateway. S3 storage and requests can incur charges.

<a name="p13"></a>

## 13. Deployment, modification and cleanup

### Lab 5 — Deploy the two security module instances

```bash
terraform init
terraform validate
terraform apply
```

Expect **4 additions** for two security groups and two inbound rules. The existing network should be unchanged.

**Verify in AWS Console**

1. Open **VPC → Security groups**. Filter by the recorded VPC ID and find `phase06-web` and `phase06-api`. AWS also creates a default group for each VPC.
2. Select `phase06-web` → **Inbound rules**. Confirm TCP 443 from `10.60.0.0/16`.
3. Select `phase06-api` → **Inbound rules**. Confirm TCP 8080 from the same CIDR.
4. Compare the group IDs with the root outputs. The network should still have the same three IDs as Lab 2.

### Lab 6 — Add a third service without editing the child

In the root `main.tf`, replace only the `for_each` map inside the security call with this complete map.

```hcl
for_each = {
  web     = 443
  api     = 8080
  metrics = 9090
}
```

Run `terraform apply`. Expect **2 additions** under `module.security["metrics"]`. The web and API groups should retain their IDs. Check **VPC → Security groups → phase06-metrics → Inbound rules** for TCP 9090. This creates a new group and rule without changing a running server.

Run `terraform plan`. Expect **No changes** if the infrastructure and configuration agree.

### Lab 7 — Clean up

Run `terraform destroy` from the Phase 06 root. Inspect the plan before confirming. If all three services remain, expect **9 managed objects** — one VPC, two subnets, three groups and three rules. With only web and API, expect seven. Stop if any unrelated resource is listed.

Refresh the VPC Console and search for the recorded IDs. The lab VPC, subnets and groups should disappear. Leave the Phase 05 S3 bucket and its history intact. Terraform may retain an empty Phase 06 state object.

<a name="p14"></a>

## 14. Essential commands in order

| When | Command | What to check |
|---|---|---|
| Once before deployment | `aws sts get-caller-identity --profile devops-lab --query Account --output text` | Same sandbox account as the console |
| First run and after adding a module | `terraform init` | Correct backend and module paths |
| Baseline | `terraform apply` | Three additions |
| After adding network and moved blocks | `terraform apply` | Address moves, zero infrastructure changes |
| After adding security | `terraform validate` then `terraform apply` | Four additions |
| After adding metrics | `terraform apply` | Two additions |
| Final verification | `terraform plan` | No changes |
| Cleanup | `terraform destroy` | Nine lab objects if all three services remain |

**Troubleshooting** — If a module cannot be found, check the folder spelling and run `terraform init` from the root. For an unsupported argument, compare the caller’s input name with the child's variable declarations. For an unsupported attribute, compare the reference with the child's outputs. If Terraform reports a missing instance key, access the named module instance, for example `module.security["web"].security_group_id`.

<a name="p15"></a>

## 15. Production practices and official documentation

- Keep the backend and AWS connection in the root. Declare plugin requirements in each module.
- Use stable service keys. Changing a key changes the resource addresses of the entire instance.
- Review the plan for every environment before removing historical move declarations.
- Choose a module boundary around resources that belong together. In this example, the network owns addresses and subnets. Each security instance owns one service's group and rule.
- Review a module's source, release, defaults and costs before adding it to shared infrastructure.

| Topic | Official reference |
|---|---|
| Module calls and inputs | [Module block](https://developer.hashicorp.com/terraform/language/block/module) · [Module sources](https://developer.hashicorp.com/terraform/language/modules/sources) |
| Combining modules | [Module composition](https://developer.hashicorp.com/terraform/language/modules/develop/composition) · [Provider inheritance](https://developer.hashicorp.com/terraform/language/modules/develop/providers) |
| Versions and addresses | [Dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock) · [Refactoring with moved blocks](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring) |
| State | [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) |
| AWS resources | [VPC](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/resources/vpc) · [Subnet](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/resources/subnet) · [Ingress rule](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/resources/vpc_security_group_ingress_rule) |

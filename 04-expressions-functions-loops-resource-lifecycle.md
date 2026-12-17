# Phase 04 — Terraform expressions, loops and resource lifecycle

**Completed · AWS networking · Beginner to intermediate**

One configuration manages two application subnets, an optional management subnet and individually named security group rules. The lab starts with six managed resources. Enabling the management subnet adds one. Adding and then removing the temporary application rule leaves seven resources for cleanup.

**Quick access** · [Project files](#p11) · [Six labs](#p12) · [Command sequence](#p13)

## Contents

| No. | Topic |
|---:|---|
| 01 | [Expressions and conditional operators](#p1) |
| 02 | [Common Terraform functions](#p2) |
| 03 | [count — repeated and optional resources](#p3) |
| 04 | [for_each — named resources](#p4) |
| 05 | [count vs for_each](#p5) |
| 06 | [for expressions and splats](#p6) |
| 07 | [Dynamic blocks](#p7) |
| 08 | [Resource lifecycle management](#p8) |
| 09 | [Provisioners and Ansible](#p9) |
| 10 | [AWS project architecture](#p10) |
| 11 | [Complete AWS configuration](#p11) |
| 12 | [Deployment, modification and verification](#p12) |
| 13 | [All practical lab commands](#p13) |
| 14 | [Production best practices](#p14) |
| 15 | [Official documentation](#p15) |

## 01. Expressions and conditional operators

A condition chooses one of two compatible values. In this project, a Boolean input controls whether Terraform manages a subnet.

```hcl
count = var.enable_management_subnet ? 1 : 0
```

```mermaid
flowchart TD
  A{"Management subnet enabled?"} -->|true| B["count = 1"]
  A -->|false| C["count = 0"]
  B --> D["Manage subnet at index 0"]
  C --> E["Remove it if already managed"]
```

| Syntax | Meaning | Example |
|---|---|---|
| `==` / `!=` | Equal / unequal | `var.environment == "prod"` |
| `>=` / `<=` | Compare limits | `length(var.subnets) >= 2` |
| `&&` / `\|\|` | Both conditions / either condition | `true && false` |
| `!` | Boolean negation | `!var.enable_management_subnet` |
| `test ? a : b` | Select a value | `var.environment == "prod" ? 3 : 1` |

## 02. Common Terraform functions

Run `terraform console -var-file=dev.tfvars` after initialization. Enter one expression at a time and type `exit` to return to Bash.

| Function | Console expression | Result |
|---|---|---|
| Count items | `length(var.allowed_ports)` | `2` initially |
| Combine tags | `merge({Owner="IT"}, {Owner="DevOps"})` | Later value wins, `Owner = "DevOps"` |
| Read with fallback | `lookup({dev=1}, "prod", 3)` | `3` |
| Join strings | `join("-", ["devops","dev"])` | `"devops-dev"` |
| Normalize case | `lower("DevOps")` | `"devops"` |
| Test membership | `contains(["dev","prod"], "dev")` | `true` |
| Remove duplicates | `toset(["web","web","db"])` | Two unique strings |
| Calculate a subnet | `cidrsubnet("10.0.0.0/16", 8, 2)` | `"10.0.2.0/24"` |
| Handle a missing value | `try(var.subnets["missing"], 0)` | `0` |

**Reading `cidrsubnet(prefix, newbits, netnum)`** — The lab adds eight bits to a /16 prefix, producing /24 networks. Subnet numbers 1, 2 and 10 select `10.0.1.0/24`, `10.0.2.0/24` and `10.0.10.0/24`. Changing an existing number changes the CIDR and can force subnet replacement.

## 03. count — repeated and optional resources

`count = 3` creates instances at indexes 0, 1 and 2. Inside the resource, `count.index` identifies the current instance. The project uses `count` for a single optional resource.

| Input | Address | Output |
|---|---|---|
| `false` | No instance | `[]` |
| `true` | `aws_subnet.management[0]` | List containing one subnet ID |

Terraform needs the count before it starts creating resources. Switching an existing instance off schedules its removal.

## 04. for_each — named resources

```hcl
subnets = {
  app-a = 1
  app-b = 2
}
```

In `for_each = var.subnets`, `each.key` identifies the instance and `each.value` supplies its network number.

| Key | Value | Terraform address | CIDR |
|---|---:|---|---|
| app-a | 1 | `aws_subnet.application["app-a"]` | 10.0.1.0/24 |
| app-b | 2 | `aws_subnet.application["app-b"]` | 10.0.2.0/24 |

Resource-level `for_each` accepts a map or set of strings. Keys must be known at plan time. In a set of strings, the key and value are identical.

## 05. count vs for_each

| Daily task | Tool | Why |
|---|---|---|
| Enable an optional subnet | `count` | Zero or one instance |
| Create interchangeable instances | `count` | Numeric identity is sufficient |
| Maintain named networks or rules | `for_each` | Each key has a stable state address |

Removing `app` from a list of `web, app, db` moves `db` to a different index. With keyed resources, removing `"app"` leaves the other two keys unchanged. A key rename still changes the address.

## 06. for expressions and splats

| Expression | Result |
|---|---|
| `[for s in aws_subnet.application : s.id]` | List of application subnet IDs |
| `{for k, s in aws_subnet.application : k => s.id}` | Map from subnet name to ID |
| `aws_subnet.management[*].id` | Zero or one management subnet IDs |
| `values(aws_subnet.application)[*].id` | IDs from a resource map |
| `[for n in [1,2,3] : n if n > 1]` | `[2,3]` |

`for_each` creates instances. A `for` expression transforms values. The splat syntax collects the same attribute across a sequence.

## 07. Dynamic blocks

A dynamic block repeats a nested block inside a parent. This standalone example illustrates inline ingress syntax. **Keep it out of the project files.** The project manages each rule separately.

```hcl
resource "aws_security_group" "inline_example" {
  name   = "inline-example"
  vpc_id = aws_vpc.main.id

  dynamic "ingress" {
    for_each = var.allowed_ports
    content {
      from_port   = ingress.value
      to_port     = ingress.value
      protocol    = "tcp"
      cidr_blocks = [var.vpc_cidr]
    }
  }
}
```

`ingress.value` reads the current port. `content` defines the generated block. Avoid mixing inline and standalone rules on the same security group because the two approaches can overwrite each other's changes.

## 08. Resource lifecycle management

| Rule | Operational effect | Limit |
|---|---|---|
| `create_before_destroy = true` | Create a replacement first | Both objects must be able to coexist. The lab uses a unique name prefix. |
| `prevent_destroy = true` | Reject a plan that destroys or replaces the protected object | Removing the whole resource block also removes the protection. |
| `ignore_changes = [tags["Owner"]]` | Leave future updates to this tag to another system | Other attributes remain managed. |
| `replace_triggered_by` | Replace an object when specified managed resources or attributes change | Use only when replacement is necessary. |

The project configures replacement order on the application security group. Labs 4 and 5 test protection and drift handling on the VPC.

## 09. Provisioners and Ansible

| Task | Tool |
|---|---|
| Provision networking and servers | Terraform provider resources |
| Initialize a new VM at boot | Cloud-init |
| Configure packages and services repeatedly | Ansible |
| Execute a command on the Terraform runner | `local-exec` |
| Execute a remote command or transfer a file | `remote-exec` or `file` |

This lab uses provider resources throughout. No server login or provisioner is required.

## 10. AWS project architecture

```mermaid
flowchart TD
  V["VPC 10.0.0.0/16"] --> A["App A · 10.0.1.0/24"]
  V --> B["App B · 10.0.2.0/24"]
  V -. optional .-> M["Management · 10.0.10.0/24"]
  V --> SG["Application security group"]
  SG --> H["TCP 80 from VPC"]
  SG --> S["TCP 443 from VPC"]
```

The security group belongs to the VPC. No workload is attached. There is no internet gateway, NAT gateway, public IP allocation or compute instance. The rules permit internal traffic from the VPC range.

**Lab assumptions** — Use a fresh root directory and a sandbox in `us-east-1` with at least two standard Availability Zones. The application subnet values 1 and 2 also select AZ indexes 0 and 1. Reserve subnet number 10 for management. Changing AZ order or subnet numbers can cause replacements. For larger networks, configure AZ placement separately from CIDR allocation.

## 11. Complete AWS configuration

The following files reproduce the initial configuration before the lab edits. The ZIP includes all eight files and a Git ignore file. When working from the notes alone, save each block under its heading in one fresh `phase-04` directory.

### versions.tf

```hcl
terraform {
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
  region = var.aws_region
}
```

### variables.tf

```hcl
variable "aws_region" {
  type    = string
  default = "us-east-1"
}

variable "project_name" {
  type = string
}

variable "environment" {
  type    = string
  default = "dev"
}

variable "vpc_cidr" {
  type    = string
  default = "10.0.0.0/16"
}

variable "subnets" {
  type = map(number)
}

variable "enable_management_subnet" {
  type    = bool
  default = false
}

variable "allowed_ports" {
  type = map(number)
}
```

### dev.tfvars

```hcl
project_name = "DevOps"
environment  = "dev"
aws_region   = "us-east-1"
vpc_cidr     = "10.0.0.0/16"

subnets = {
  app-a = 1
  app-b = 2
}

enable_management_subnet = false

allowed_ports = {
  http  = 80
  https = 443
}
```

### locals.tf

```hcl
locals {
  name_prefix = lower("${var.project_name}-${var.environment}")

  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

### data.tf

```hcl
data "aws_availability_zones" "available" {
  state = "available"

  filter {
    name   = "zone-type"
    values = ["availability-zone"]
  }
}
```

### main.tf

```hcl
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-vpc"
  })
}

resource "aws_subnet" "application" {
  for_each = var.subnets

  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.vpc_cidr, 8, each.value)
  availability_zone       = data.aws_availability_zones.available.names[each.value - 1]
  map_public_ip_on_launch = false

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-${each.key}"
  })
}

resource "aws_subnet" "management" {
  count = var.enable_management_subnet ? 1 : 0

  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.vpc_cidr, 8, 10)
  availability_zone       = data.aws_availability_zones.available.names[0]
  map_public_ip_on_launch = false

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-management"
  })
}

resource "aws_security_group" "application" {
  name_prefix = "${local.name_prefix}-app-"
  description = "Application security group"
  vpc_id      = aws_vpc.main.id

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-app-sg"
  })

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_vpc_security_group_ingress_rule" "application" {
  for_each = var.allowed_ports

  security_group_id = aws_security_group.application.id
  description       = "Internal ${each.key} traffic"
  cidr_ipv4         = var.vpc_cidr
  from_port         = each.value
  to_port           = each.value
  ip_protocol       = "tcp"
}
```

### outputs.tf

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_ids" {
  value = { for name, subnet in aws_subnet.application : name => subnet.id }
}

output "subnet_cidrs" {
  value = { for name, subnet in aws_subnet.application : name => subnet.cidr_block }
}

output "management_subnet_ids" {
  value = aws_subnet.management[*].id
}

output "security_group_id" {
  value = aws_security_group.application.id
}

output "security_rule_count" {
  value = length(var.allowed_ports)
}
```

### .gitignore

```gitignore
**/.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tfplan
crash*.log
*.tfvars
!dev.tfvars
*.tfvars.json
.env
*.pem
```

## 12. Deployment, modification and verification

Follow these edits alongside the command sequence in [Section 13](#p13). Counts are expected for a clean state and unchanged AWS discovery results.

### Lab 1 — Deploy the baseline

Verify the AWS identity before planning. The initial plan adds one VPC, two application subnets, one security group and two ingress rules. The AZ data source is a read operation. Verify both subnet CIDRs and the empty management subnet output.

### Lab 2 — Enable the optional subnet

Replace this setting in `dev.tfvars`.

```hcl
enable_management_subnet = true
```

Expect one addition at `aws_subnet.management[0]`. Leave it enabled for the remaining labs.

### Lab 3 — Add and remove one named rule

Replace the ports map in `dev.tfvars`.

```hcl
allowed_ports = {
  http  = 80
  https = 443
  app   = 8080
}
```

Expect one addition at `aws_vpc_security_group_ingress_rule.application["app"]`. After verifying three rules, restore the original map below. The next plan should remove only the `app` rule.

```hcl
allowed_ports = {
  http  = 80
  https = 443
}
```

### Lab 4 — Block a destruction plan

Inside `aws_vpc.main` in `main.tf`, insert the following block before the resource's closing brace.

```hcl
lifecycle {
  prevent_destroy = true
}
```

Run the destroy **preview only**. Expect a protection error. Remove this temporary VPC lifecycle block after testing. Keep the security group's `create_before_destroy` block intact.

### Lab 5 — Test external tag ownership

Replace only the VPC resource with this complete block.

```hcl
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = merge(local.common_tags, {
    Name  = "${local.name_prefix}-vpc"
    Owner = "DevOps"
  })

  lifecycle {
    ignore_changes = [tags["Owner"]]
  }
}
```

Use the AWS CLI command in Section 13 to set the lab VPC's Owner tag to `Platform`. Terraform should leave that tag unchanged. Then remove only the VPC lifecycle block, keeping `Owner = "DevOps"`. Review the in-place tag correction before applying it.

### Lab 6 — Confirm convergence and clean up

Expect a no-change plan. The final destroy plan should list seven resources if management remains enabled and the temporary rule has been removed. Confirm the exact addresses before applying. Verify that state is empty and the AWS lookup returns `[]`.

## 13. All practical lab commands

Run each group separately in the same Bash session. Pause at every file edit and review each plan. Applying a saved plan skips the interactive approval prompt.

```bash
# 1. From the parent of the extracted project folder
cd phase-04
export AWS_PROFILE=devops-lab
export AWS_REGION=us-east-1
aws configure list-profiles
aws sts get-caller-identity
# Stop if this is not the intended sandbox account.

terraform init
terraform fmt -recursive
terraform validate
terraform providers
terraform console -var-file=dev.tfvars
# Enter the expressions in Section 2, then type exit.

terraform plan -var-file=dev.tfvars -out=dev.tfplan
terraform show dev.tfplan
terraform apply dev.tfplan

terraform output
terraform state list
terraform output subnet_cidrs
terraform state show 'aws_subnet.application["app-a"]'
VPC_ID=$(terraform output -raw vpc_id)
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'Subnets[].{CIDR:CidrBlock,AZ:AvailabilityZone}' --output table

# 2. Set enable_management_subnet to true
vim dev.tfvars
terraform plan -var-file=dev.tfvars
terraform apply -var-file=dev.tfvars
terraform output management_subnet_ids
terraform state list

# 3. Add app = 8080 to allowed_ports
vim dev.tfvars
terraform plan -var-file=dev.tfvars
terraform apply -var-file=dev.tfvars
terraform output security_rule_count
terraform state show 'aws_vpc_security_group_ingress_rule.application["app"]'

# Remove only app = 8080
vim dev.tfvars
terraform plan -var-file=dev.tfvars
terraform apply -var-file=dev.tfvars

# 4. Add prevent_destroy to the VPC only
vim main.tf
terraform plan -destroy -var-file=dev.tfvars
# Expected failure. Do not apply a destruction plan here.

# 5. Replace the VPC block with the Lab 5 version
vim main.tf
VPC_ID=$(terraform output -raw vpc_id)
aws ec2 create-tags --resources "$VPC_ID" --tags Key=Owner,Value=Platform
terraform plan -var-file=dev.tfvars

# Remove the VPC ignore_changes block, retain Owner = "DevOps"
vim main.tf
terraform plan -var-file=dev.tfvars
terraform apply -var-file=dev.tfvars

# 6. Verify no changes, then review cleanup
terraform fmt -recursive
terraform validate
terraform plan -var-file=dev.tfvars
terraform plan -destroy -var-file=dev.tfvars -out=destroy.tfplan
terraform show destroy.tfplan
terraform apply destroy.tfplan
terraform state list
aws ec2 describe-vpcs --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'Vpcs[].VpcId' --output json
rm -f dev.tfplan destroy.tfplan
```

**Profile troubleshooting** — If Terraform reports `failed to get shared config profile`, compare `aws configure list-profiles` with `AWS_PROFILE` in the same shell and OS user account. The provider file reads the environment. The example uses `devops-lab`. A successful identity check confirms the caller but does not verify VPC permissions.

## 14. Production best practices

- Keep map keys stable. Review plans for replacements after changing a key, CIDR or AZ.
- Use separate ingress rule resources for individual rule ownership. Limit sources to the required networks.
- Treat lifecycle exceptions as ownership decisions. Ignore only attributes maintained by an identified external system.
- Commit the generated `.terraform.lock.hcl` after initialization. Exclude state, saved plans, credentials and provider binaries.
- The included `dev.tfvars` contains public example values only. Keep private values outside version control.
- Use isolated state per environment. Never point the lab at an existing production state.

## 15. Official documentation

| Topic | References |
|---|---|
| Expressions | [Conditionals](https://developer.hashicorp.com/terraform/language/expressions/conditionals) · [Functions](https://developer.hashicorp.com/terraform/language/functions) · [cidrsubnet](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet) |
| Repetition | [count](https://developer.hashicorp.com/terraform/language/meta-arguments/count) · [for_each](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each) · [for](https://developer.hashicorp.com/terraform/language/expressions/for) · [Splats](https://developer.hashicorp.com/terraform/language/expressions/splat) |
| Operations | [Dynamic blocks](https://developer.hashicorp.com/terraform/language/expressions/dynamic-blocks) · [Lifecycle](https://developer.hashicorp.com/terraform/language/meta-arguments/lifecycle) |
| AWS provider 5.92 | [VPC](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/resources/vpc) · [Subnet](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/resources/subnet) · [Security group](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/resources/security_group) · [Ingress rule](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/resources/vpc_security_group_ingress_rule) |

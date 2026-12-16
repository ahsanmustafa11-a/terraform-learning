# Phase 03 — Variables, Outputs, Locals & Data Sources

**Terraform for DevOps / Platform Engineering / SRE**  
**Practical level:** Beginner to intermediate | **Cloud:** AWS | **Lab:** Reusable two-AZ VPC network foundation

## Table of Contents

| No. | Topic |
|---|---|
| 01 | [Hardcoded vs Dynamic Configuration](#01-hardcoded-vs-dynamic-configuration) |
| 02 | [Terraform Variables](#02-terraform-variables) |
| 03 | [Variable Syntax and Arguments](#03-variable-syntax-and-arguments) |
| 04 | [Primitive Data Types](#04-primitive-data-types) |
| 05 | [Complex Data Types](#05-complex-data-types) |
| 06 | [Variable Referencing and Interpolation](#06-variable-referencing-and-interpolation) |
| 07 | [Defaults and Required Inputs](#07-defaults-and-required-inputs) |
| 08 | [Providing Variable Values](#08-providing-variable-values) |
| 09 | [Variable Precedence](#09-variable-precedence) |
| 10 | [Variable Validation](#10-variable-validation) |
| 11 | [Sensitive, Nullable and Ephemeral Variables](#11-sensitive-nullable-and-ephemeral-variables) |
| 12 | [Local Values](#12-local-values) |
| 13 | [Output Values](#13-output-values) |
| 14 | [Sensitive Outputs](#14-sensitive-outputs) |
| 15 | [Data Sources](#15-data-sources) |
| 16 | [Resources vs Data Sources](#16-resources-vs-data-sources) |
| 17 | [Terraform Console](#17-terraform-console) |
| 18 | [Production Project Architecture](#18-production-project-architecture) |
| 19 | [Complete AWS Configuration](#19-complete-aws-configuration) |
| 20 | [Environment-Specific Inputs](#20-environment-specific-inputs) |
| 21 | [Deployment and Verification](#21-deployment-and-verification) |
| 22 | [Resource Modification and Cleanup](#22-resource-modification-and-cleanup) |
| 23 | [All Practical Lab Commands](#23-all-practical-lab-commands) |
| 24 | [Documentation-Driven Configuration](#24-documentation-driven-configuration) |
| 25 | [Practical Tasks with Solutions](#25-practical-tasks-with-solutions) |
| 26 | [Production Best Practices](#26-production-best-practices) |
| 27 | [Official Documentation](#27-official-documentation) |

---

## 01. Hardcoded vs Dynamic Configuration

Hardcoded configuration embeds infrastructure settings directly in resource blocks. Dynamic configuration takes inputs through variables so that the same code can be reused.

**Hardcoded example:**

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "devops-dev-vpc"
  }
}
```

**Variable-based example:**

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.vpc_cidr
  tags = {
    Name = "${var.project_name}-${var.environment}-vpc"
  }
}
```

| Hardcoded | Variable-based |
|---|---|
| Settings embedded in resource code | Settings supplied through inputs |
| Changes require editing resource blocks | Changes can be supplied through `.tfvars` |
| Limited reuse | Same configuration supports different requirements |

```mermaid
flowchart TD
  A[Development inputs] --> C[Reusable Terraform configuration]
  B[Production inputs] --> C
  C --> D[Environment-specific plan]
```

Separate input files do not isolate environments. Independent deployments also require separate state and appropriate access boundaries.

## 02. Terraform Variables

Input variables define the parameters accepted by a Terraform module. They are comparable to function parameters in programming or configurable inputs in Ansible.

| Term | Meaning | Example |
|---|---|---|
| Variable declaration | Defines an input | `variable "environment"` |
| Variable assignment | Supplies the input value | `environment = "dev"` |
| Variable reference | Reads the input | `var.environment` |
| Default | Fallback value | `default = "dev"` |
| Local value | Internally calculated or named value | `local.name_prefix` |
| Output | Exposed module result | `output "vpc_id"` |
| Data source | Reads information through a provider | `data.aws_availability_zones.available.names` |

| Ansible concept | Terraform equivalent (conceptual) |
|---|---|
| `vars` | `variable` blocks |
| Variable files | `.tfvars` files |
| `{{ environment }}` | `var.environment` |
| `--extra-vars` | `-var` / `-var-file` |

## 03. Variable Syntax and Arguments

```text
 Block type       Variable name
     |                  |
     v                  v
 variable           "environment" {
   description = "Deployment environment"
   type        = string
   default     = "dev"
      ^             ^
      |             |
   Argument      Value
 }
```

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}
```

| Argument | Purpose |
|---|---|
| `description` | Explains the input |
| `type` | Restricts the input type |
| `default` | Supplies a fallback; omission makes the input required |
| `validation` | Defines a custom rule |
| `sensitive` | Redacts the value in normal CLI displays |
| `nullable` | Controls whether null is accepted |
| `ephemeral` | Omits eligible temporary inputs from state and plans (Terraform 1.10+) |

## 04. Primitive Data Types

| Type | Meaning | Example |
|---|---|---|
| `string` | Text | `"us-east-1"` |
| `number` | Numeric value | `2`, `10.5` |
| `bool` | Boolean | `true`, `false` |

```hcl
variable "aws_region" {
  type    = string
  default = "us-east-1"
}

variable "instance_count" {
  type    = number
  default = 2
}

variable "enable_dns" {
  type    = bool
  default = true
}
```

The examples in sections 03–17 are standalone syntax examples, not files to append to the project. The complete runnable project starts in section 18.

## 05. Complex Data Types

```text
Terraform types
├── Primitive: string, number, bool
└── Complex
    ├── Collections: list, set, map
    └── Structural: object, tuple
```

| Type | Meaning | Access | Use case |
|---|---|---|---|
| `list(string)` | Ordered same-type values | `[0]` | Subnet CIDRs |
| `set(number)` | Unique values, no guaranteed order | Iteration / conversion | Allowed ports |
| `map(string)` | Keys with same-type values | `["Owner"]` | AWS tags |
| `object({...})` | Named attributes with specified types | `.instance_type` | Server settings |
| `tuple([...])` | Fixed sequence of individually typed elements | `[0]` | Fixed structured inputs |

### List

```hcl
variable "subnet_cidrs" {
  type    = list(string)
  default = ["10.0.1.0/24", "10.0.2.0/24"]
}
```

```text
 Index 0               Index 1
    |                     |
    v                     v
 ["10.0.1.0/24", "10.0.2.0/24"]
```

Reference: `var.subnet_cidrs[0]`.

### Set

```hcl
variable "allowed_ports" {
  type    = set(number)
  default = [80, 443, 443]
}
```

The resulting set contains 80 and 443. Direct numeric indexing is not supported. Sets are useful with `for_each` (Phase 04).

### Map

```hcl
variable "tags" {
  type = map(string)
  default = {
    Owner      = "DevOps"
    CostCenter = "Learning"
  }
}
```

Reference: `var.tags["Owner"]` or `var.tags.Owner`.

### Object — concept overview

```hcl
variable "server_config" {
  type = object({
    instance_type = string
    disk_size     = number
  })
  default = {
    instance_type = "t3.micro"
    disk_size     = 20
  }
}
```

Reference: `var.server_config.instance_type`.

### Tuple — concept overview

```hcl
variable "server_details" {
  type    = tuple([string, number, bool])
  default = ["web", 20, true]
}
```

Reference: `var.server_details[1]` returns 20. The `any` constraint permits Terraform to infer a concrete type; it is not a concrete type itself. Explicit types define clearer module interfaces.

## 06. Variable Referencing and Interpolation

```text
 var . environment
  |        |
  |        +-- Variable name
  +----------- Variable namespace
```

| Expression | Purpose |
|---|---|
| `var.aws_region` | Direct reference |
| `"${var.project_name}-${var.environment}"` | String interpolation |
| `var.subnet_cidrs[0]` | First list element |
| `var.tags["Owner"]` | Map lookup |
| `var.server_config.disk_size` | Object attribute |

```hcl
provider "aws" {
  region = var.aws_region
}
```

A direct reference is sufficient when the entire expression is a variable. Interpolation inserts a value into a larger string.

## 07. Defaults and Required Inputs

```hcl
variable "project_name" {
  type = string
}

variable "environment" {
  type    = string
  default = "dev"
}
```

`project_name` has no default and requires an input. Terraform can prompt for missing required inputs during interactive runs. With `-input=false`, missing required values cause an error rather than a prompt.

## 08. Providing Variable Values

| Method | Example | Behavior |
|---|---|---|
| Default | `default = "dev"` | Fallback |
| Interactive | `terraform plan` | Prompts for missing required inputs |
| CLI | `-var="environment=staging"` | Explicit override |
| Automatic file | `terraform.tfvars` | Automatically loaded |
| Custom file | `-var-file="dev.tfvars"` | Explicit selection |
| Environment | `TF_VAR_environment=staging` | Shell/pipeline input |

**HCL variable file (`dev.tfvars`):**

```hcl
project_name = "devops"
environment  = "dev"
```

**JSON variable file (syntax example):**

```json
{
  "project_name": "devops",
  "environment": "dev"
}
```

Terraform automatically loads `terraform.tfvars`, `terraform.tfvars.json`, `*.auto.tfvars` and `*.auto.tfvars.json`. Other variable file names must be selected with `-var-file`.

```bash
terraform plan -var-file=dev.tfvars
terraform plan -var-file=dev.tfvars -var="environment=staging"
export TF_VAR_environment=staging
unset TF_VAR_environment
```

Complex environment variable example:

```bash
export TF_VAR_subnet_cidrs='["10.0.1.0/24","10.0.2.0/24"]'
unset TF_VAR_subnet_cidrs
```

## 09. Variable Precedence

For normal Terraform CLI root-module runs, higher-priority sources override lower-priority sources.

```text
Highest priority
       |
       v
  -var / -var-file (in command-line order; last wins)
  *.auto.tfvars / *.auto.tfvars.json (lexical order)
  terraform.tfvars.json
  terraform.tfvars
  TF_VAR_name environment variables
  variable default
       |
Lowest priority
```

| Source | Example value |
|---|---|
| Default | `dev` |
| Environment variable | `staging` |
| `terraform.tfvars` | `dev` |
| Explicit `-var` | `prod` |

Effective value: `prod`. HCP Terraform has additional precedence rules. Interactive prompting is a fallback for missing required inputs, not an override of already supplied values.

## 10. Variable Validation

```hcl
variable "environment" {
  type    = string
  default = "dev"

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}
```

```text
 validation {
   condition     = <Boolean expression>
                       |
                       +-- true: accepted; false: error
   error_message = "Explanation of invalid input."
 }
```

| Term | Purpose |
|---|---|
| `contains()` | Tests membership in a collection |
| `condition` | Expression that must be true |
| `error_message` | Explanation shown for invalid input |

Basic numeric validation example (standalone):

```hcl
variable "instance_count" {
  type    = number
  default = 2

  validation {
    condition     = var.instance_count >= 1 && var.instance_count <= 5 && floor(var.instance_count) == var.instance_count
    error_message = "Instance count must be a whole number between 1 and 5."
  }
}
```

More complex validation involving regex, nested collections or multiple variables is an overview topic; it is not needed in this lab.

## 11. Sensitive, Nullable and Ephemeral Variables

```hcl
variable "database_password" {
  type      = string
  sensitive = true
}
```

```hcl
variable "project_name" {
  type     = string
  default  = "devops"
  nullable = false
}
```

| Argument | Meaning |
|---|---|
| `sensitive = true` | Redacts normal CLI output; does not encrypt or remove stored values |
| `nullable = false` | Effective input cannot be null; a non-null default can replace an explicit null |
| `ephemeral = true` | Omits eligible temporary values from state and plans; only usable in supported contexts, Terraform 1.10+ |

Ephemeral variables are an advanced concept overview. The project does not declare secrets or ephemeral variables. AWS authentication comes from the existing temporary credential profile.

## 12. Local Values

Local values define internal reusable expressions. They are part of Terraform itself and do **not** require the `hashicorp/local` provider.

```hcl
locals {
  name_prefix = "${var.project_name}-${var.environment}"
}
```

```text
 locals {
   name_prefix = "${var.project_name}-${var.environment}"
       |                        |
       |                        +-- Calculated expression
       +--------------------------- Local name
 }

 Reference: local.name_prefix
```

```hcl
locals {
  common_tags = merge(var.tags, {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  })
}
```

`merge()` combines maps or objects. For a duplicate key, the later argument wins, so the standard tags above override conflicting custom tags.

| Input variable | Local value |
|---|---|
| External input | Internal named expression |
| `variable` block | `locals` block |
| `var.name` | `local.name` (singular) |
| Can be overridden via `.tfvars` | Cannot be directly overridden via `.tfvars` |

## 13. Output Values

```hcl
output "vpc_id" {
  description = "ID of the VPC"
  value       = aws_vpc.main.id
}
```

```text
 Block type   Output name
      |           |
      v           v
   output      "vpc_id" {
     value = aws_vpc.main.id
                  |
                  +-- Managed resource attribute
   }
```

| Argument | Purpose |
|---|---|
| `value` | Expression exposed as an output |
| `description` | Documents the value |
| `sensitive` | Redacts normal CLI display |
| `depends_on` | Explicit dependency when needed |

```bash
terraform output
terraform output vpc_id
terraform output -raw vpc_id
terraform output -json
```

Root-module outputs are read from state. Child-module outputs expose values to their calling module.

```mermaid
flowchart LR
  A[Terraform-managed servers] --> B[IP and hostname outputs]
  B --> C[CI/CD inventory generation]
  C --> D[Ansible configuration]
```

This integration is a conceptual workflow; the Phase 03 project provisions networking only.

## 14. Sensitive Outputs

```hcl
output "database_password" {
  value     = var.database_password
  sensitive = true
}
```

Normal output is redacted as `<sensitive>`. Named output requests, `-raw` and `-json` can expose sensitive values. Root outputs are normally persisted in state. State and saved plans require protected storage and access controls. This example is not part of the project.

## 15. Data Sources

Data sources read information from an external API or provider without taking ownership of the remote object's lifecycle.

```hcl
data "aws_availability_zones" "available" {
  state = "available"
}
```

```text
 Block type       Data source type       Logical name
     |                    |                    |
     v                    v                    v
    data       "aws_availability_zones"   "available" {
      state = "available"
         |          |
         |          +-- Filter value
         +------------- Argument
    }

 data.aws_availability_zones.available.names
  |               |                |      |
  |               |                |      +-- Attribute
  |               |                +--------- Logical name
  |               +-------------------------- Data source type
  +------------------------------------------ Data namespace
```

| AWS data source | Usage |
|---|---|
| `aws_availability_zones` | Available AZ names and IDs |
| `aws_caller_identity` | Account ID and authenticated identity |
| `aws_vpc` | Existing VPC details |
| `aws_subnet` | Existing subnet details |
| `aws_ami` | Find a machine image |
| `aws_security_group` | Existing security group |
| `aws_iam_role` | Existing IAM role |
| `aws_route53_zone` | Existing DNS zone |

Example of retrieving an existing VPC (requires an actual VPC ID and a declared `vpc_id` variable):

```hcl
data "aws_vpc" "existing" {
  id = var.vpc_id
}
```

Data sources are normally read during planning. Reads may be deferred until apply if required inputs are not yet known.

Azure equivalents include `azurerm_client_config`, `azurerm_resource_group` and `azurerm_virtual_network`. No Azure provider is needed for this AWS lab.

## 16. Resources vs Data Sources

| Resource | Data source |
|---|---|
| Manages lifecycle | Reads information |
| `resource "aws_vpc" "main"` | `data "aws_vpc" "existing"` |
| `aws_vpc.main.id` | `data.aws_vpc.existing.id` |
| May create, modify or destroy an object | Does not take ownership of the queried object |

```mermaid
flowchart TD
  A[Input variables] --> C[Local naming and tags]
  B[AWS data sources] --> D[Managed VPC and subnets]
  A --> D
  C --> D
  D --> E[Terraform outputs]
```

Data source values can be recorded in state without making the remote object a managed resource.

## 17. Terraform Console

`terraform console` evaluates Terraform expressions. It does not apply resource changes. Run it inside an initialized configuration directory; it uses the configuration and available state.

```bash
terraform console -var-file=dev.tfvars
```

| Expression | Example result |
|---|---|
| `10 + 5` | `15` |
| `upper("devops")` | `"DEVOPS"` |
| `length(["a", "b", "c"])` | `3` |
| `contains(["dev", "prod"], "dev")` | `true` |
| `join("-", ["devops", "dev"])` | `"devops-dev"` |
| `toset([80, 443, 443])` | Set containing 80 and 443 |
| `merge({a=1}, {b=2})` | Object with a and b |
| `jsonencode({name="devops"})` | JSON string |
| `var.environment` | `"dev"` with the lab input |
| `local.name_prefix` | `"devops-dev"` |

Type `exit` to close the console. Functions and expressions are covered in more detail in Phase 04.

---

## 18. Production Project Architecture

### Project: Reusable AWS network foundation

A VPC with two isolated application subnets in distinct standard Availability Zones. The project demonstrates reusable environment inputs, standardized tags, AWS data source lookups and infrastructure outputs without adding compute or internet connectivity.

| Component | Configuration |
|---|---|
| Provider | AWS only (`hashicorp/aws`) |
| Region | `us-east-1` |
| Authentication | Existing `terraform-lab` profile |
| VPC CIDR | `10.0.0.0/16` |
| Application subnet A | `10.0.1.0/24` |
| Application subnet B | `10.0.2.0/24` |
| Availability Zones | Discovered using AWS data source |
| DNS | Enabled |
| Public IPv4 auto-assignment | Disabled on both subnets |
| Routing | AWS-created main route table, local VPC routes only |
| State | Local, isolated to the Phase 03 lab directory |

```mermaid
flowchart TD
  I[dev.tfvars] --> T[Terraform AWS provider]
  A[AWS availability zone lookup] --> T
  T --> V
  subgraph VPC["VPC 10.0.0.0/16"]
    V[DNS enabled / local routing]
    V --> S1["AZ A: isolated subnet 10.0.1.0/24"]
    V --> S2["AZ B: isolated subnet 10.0.2.0/24"]
  end
  VPC --> O[VPC ID and subnet IDs]
```

The VPC and subnets are a production-relevant foundation, not a complete production network. Two AZs allow future multi-AZ workloads but do not by themselves make an application highly available. No NAT gateway, internet gateway, endpoints, EC2, public IP addresses or databases are created. VPC and subnet resources alone have no additional AWS charge; surrounding services, account-level settings and other workloads may incur costs. AWS Budgets alerts are not hard spending limits.

Use a personal sandbox account with permission to describe availability zones and create, tag, describe, modify and delete VPCs and subnets. The lab assumes at least two available standard AZs in the chosen region and sufficient quotas. Region/CIDR/AZ changes can require replacement; plan review is required.

### Directory structure

```text
phase-03-aws/
├── versions.tf
├── providers.tf
├── variables.tf
├── locals.tf
├── data.tf
├── main.tf
├── outputs.tf
├── dev.tfvars
├── prod.tfvars
└── .gitignore
```

Use a new directory, not the previous local-file exercise's directory. Do not overwrite old configurations while they still manage resources.

## 19. Complete AWS Configuration

### Step 1 — `versions.tf`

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

The constraint permits AWS provider 5.92 and subsequent 5.x releases, but excludes 6.0 and later. Terraform records the selected version in `.terraform.lock.hcl`. This is a new project using the specified 5.x constraint, not a downgrade of Phase 02 state.

### Step 2 — `providers.tf`

```hcl
provider "aws" {
  region = var.aws_region
}
```

Credentials are supplied through `AWS_PROFILE`; no keys or tokens are embedded in the code.

### Step 3 — `variables.tf`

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

  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

variable "vpc_cidr" {
  type = string
}

variable "subnet_cidrs" {
  type = list(string)

  validation {
    condition     = length(var.subnet_cidrs) == 2
    error_message = "Provide exactly two subnet CIDRs."
  }
}

variable "enable_dns" {
  type    = bool
  default = true
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

| Variable | Type | Usage |
|---|---|---|
| `aws_region` | string | Provider region |
| `project_name` | string | Naming and tags |
| `environment` | string | Deployment environment |
| `vpc_cidr` | string | VPC address range |
| `subnet_cidrs` | list(string) | Two non-overlapping ranges within the VPC |
| `enable_dns` | bool | DNS support and hostnames |
| `tags` | map(string) | Additional resource tags |

The list length check ensures that both subnet indexes exist. AWS validates actual CIDR compatibility; this lab does not implement advanced CIDR validation.

### Step 4 — `locals.tf`

```hcl
locals {
  name_prefix = "${var.project_name}-${var.environment}"

  common_tags = merge(var.tags, {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  })
}
```

### Step 5 — `data.tf`

```hcl
data "aws_availability_zones" "available" {
  state = "available"

  filter {
    name   = "zone-type"
    values = ["availability-zone"]
  }
}

data "aws_caller_identity" "current" {}
```

The zone-type filter excludes Local Zones and Wavelength Zones. The project uses the first two standard AZ names returned by the provider; production designs may require explicitly selected stable AZs or AZ IDs, especially across accounts.

### Step 6 — `main.tf`

```hcl
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = var.enable_dns
  enable_dns_hostnames = var.enable_dns

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-vpc"
  })
}

resource "aws_subnet" "app_a" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.subnet_cidrs[0]
  availability_zone       = data.aws_availability_zones.available.names[0]
  map_public_ip_on_launch = false

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-app-a"
  })
}

resource "aws_subnet" "app_b" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.subnet_cidrs[1]
  availability_zone       = data.aws_availability_zones.available.names[1]
  map_public_ip_on_launch = false

  tags = merge(local.common_tags, {
    Name = "${local.name_prefix}-app-b"
  })
}
```

Two explicit subnet blocks keep Phase 03 focused on variables and data sources. Phase 04 introduces `for_each` to remove this repetition.

| Resource argument | Purpose |
|---|---|
| `cidr_block` | IP address range |
| `enable_dns_support` | VPC DNS resolution |
| `enable_dns_hostnames` | VPC DNS hostname support |
| `vpc_id` | Associates the subnet with the VPC; implicit dependency |
| `availability_zone` | Selects the subnet AZ |
| `map_public_ip_on_launch` | Controls automatic public IPv4 assignment at subnet level |
| `tags` | Resource metadata |

### Step 7 — `outputs.tf`

```hcl
output "vpc_id" {
  description = "Created VPC ID"
  value       = aws_vpc.main.id
}

output "subnet_ids" {
  description = "Application subnet IDs"
  value       = [aws_subnet.app_a.id, aws_subnet.app_b.id]
}

output "availability_zones" {
  description = "AZs used by the application subnets"
  value       = [aws_subnet.app_a.availability_zone, aws_subnet.app_b.availability_zone]
}

output "account_id" {
  description = "Authenticated AWS account ID"
  value       = data.aws_caller_identity.current.account_id
  sensitive   = true
}
```

AWS account ID is an identifier, not a credential. Marking it sensitive illustrates CLI redaction.

### Step 8 — `.gitignore`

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

The lab uses real `.tfvars` files locally. Publish sanitized `.tfvars.example` copies if inputs need to be documented in Git. Commit the dependency lock file, not provider binaries or state.

## 20. Environment-Specific Inputs

### `dev.tfvars`

```hcl
project_name = "devops"
environment  = "dev"
aws_region   = "us-east-1"
vpc_cidr     = "10.0.0.0/16"
subnet_cidrs = ["10.0.1.0/24", "10.0.2.0/24"]
enable_dns   = true

tags = {
  Owner      = "DevOps"
  CostCenter = "Learning"
}
```

### `prod.tfvars` — plan-only simulation

```hcl
project_name = "devops"
environment  = "prod"
aws_region   = "us-east-1"
vpc_cidr     = "10.1.0.0/16"
subnet_cidrs = ["10.1.1.0/24", "10.1.2.0/24"]
enable_dns   = true

tags = {
  Owner      = "Platform"
  CostCenter = "Production"
}
```

| Setting | Development | Production simulation |
|---|---|---|
| Environment | dev | prod |
| VPC CIDR | 10.0.0.0/16 | 10.1.0.0/16 |
| Subnets | 10.0.1.0/24, 10.0.2.0/24 | 10.1.1.0/24, 10.1.2.0/24 |
| Naming | devops-dev | devops-prod |

```mermaid
flowchart LR
  A[dev.tfvars] --> S[Same local state]
  B[prod.tfvars] --> S
  S --> R[Same resource addresses / replacement risk]
```

**Do not apply `prod.tfvars` against the development state.** Separate `.tfvars` files change inputs, not state ownership. Real environment isolation is covered in Phases 05 and 08.

## 21. Deployment and Verification

### Authenticate and initialize

```bash
export AWS_PROFILE=terraform-lab
export AWS_REGION=us-east-1
aws sts get-caller-identity
terraform init
terraform fmt -recursive
terraform validate
terraform providers
```

Verify the caller belongs to the sandbox account. Renew the existing temporary session if expired. Do not create new long-lived keys. A newly initialized project should install only the AWS provider.

### Plan and apply development

```bash
terraform plan -var-file=dev.tfvars -out=dev.tfplan
terraform show dev.tfplan
terraform apply dev.tfplan
```

Expected plan for an empty state: `3 to add, 0 to change, 0 to destroy` (one VPC, two subnets). Data source reads and AWS-created default VPC components are not counted as separately managed resources. Applying a saved plan does not prompt again; review it before applying.

### Verify Terraform outputs

```bash
terraform output
terraform output -raw vpc_id
terraform output subnet_ids
terraform state list
```

Expected managed addresses:

```text
aws_subnet.app_a
aws_subnet.app_b
aws_vpc.main
```

The state listing may also contain `data.aws_availability_zones.available` and `data.aws_caller_identity.current`. Actual IDs and AZ names are generated by AWS.

### Verify through AWS CLI

```bash
VPC_ID=$(terraform output -raw vpc_id)
aws ec2 describe-vpcs --vpc-ids "$VPC_ID" --region us-east-1 \
  --query 'Vpcs[].{ID:VpcId,CIDR:CidrBlock}' --output table
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --region us-east-1 \
  --query 'Subnets[].{ID:SubnetId,CIDR:CidrBlock,AZ:AvailabilityZone,PublicIP:MapPublicIpOnLaunch}' --output table
```

Expected: one VPC and two subnets in different AZs with automatic public IP assignment disabled. The VPC has no external routing in this configuration.

## 22. Resource Modification and Cleanup

The tag-update exercise (also listed in section 25, Task 5) modifies only the `tags` map in `dev.tfvars` by adding:

```hcl
  Department = "IT"
```

```bash
terraform plan -var-file=dev.tfvars
terraform apply -var-file=dev.tfvars
terraform plan -var-file=dev.tfvars
```

Expected: three in-place tag updates, followed by a no-change plan, assuming no external drift or AZ changes. Review the actual plan before applying; stop if unrelated deletion or replacement appears.

### Cleanup — after all tasks in section 25

```bash
terraform plan -destroy -var-file=dev.tfvars -out=destroy.tfplan
terraform show destroy.tfplan
terraform apply destroy.tfplan
terraform state list
aws ec2 describe-vpcs --filters "Name=vpc-id,Values=$VPC_ID" --region us-east-1 \
  --query 'Vpcs[].VpcId' --output json
rm -f dev.tfplan destroy.tfplan
```

Expected: three managed resources destroyed, no managed resource addresses remaining, and an empty VPC query result. Run the AWS verification in the same shell in which `VPC_ID` was set (or set it to the previously recorded lab VPC ID). AWS data sources do not delete their remote objects. Never delete state to perform cleanup.

---

## 23. All Practical Lab Commands

The command groups below are the complete execution sequence for the project and section 25 tasks. Execute them in order, inserting file contents from sections 19–20 before initialization. The invalid-input commands are expected to fail and are not deployment commands.

```bash
# 1. New project (separate from the earlier local-file exercise)
mkdir -p ~/terraform-learning/phase-03-aws
cd ~/terraform-learning/phase-03-aws
touch versions.tf providers.tf variables.tf locals.tf data.tf \
  main.tf outputs.tf dev.tfvars prod.tfvars .gitignore

# Insert the complete configurations from sections 19–20.
vim versions.tf
vim providers.tf
vim variables.tf
vim locals.tf
vim data.tf
vim main.tf
vim outputs.tf
vim dev.tfvars
vim prod.tfvars
vim .gitignore

# 2. AWS authentication
export AWS_PROFILE=terraform-lab
export AWS_REGION=us-east-1
aws sts get-caller-identity
aws ec2 describe-availability-zones --region us-east-1 \
  --filters Name=state,Values=available Name=zone-type,Values=availability-zone \
  --query 'AvailabilityZones[].ZoneName' --output table

# 3. Initialization
terraform init
terraform fmt -recursive
terraform validate
terraform providers

# 4. Development deployment
terraform plan -var-file=dev.tfvars -out=dev.tfplan
terraform show dev.tfplan
terraform apply dev.tfplan

# 5. Verification
terraform output
terraform output subnet_ids
terraform output availability_zones
terraform state list
terraform state show aws_vpc.main
VPC_ID=$(terraform output -raw vpc_id)
aws ec2 describe-vpcs --vpc-ids "$VPC_ID" --region us-east-1 \
  --query 'Vpcs[].{ID:VpcId,CIDR:CidrBlock}' --output table
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --region us-east-1 \
  --query 'Subnets[].{ID:SubnetId,CIDR:CidrBlock,AZ:AvailabilityZone,PublicIP:MapPublicIpOnLaunch}' --output table

# 6. Input validation (expected errors)
terraform plan -var-file=dev.tfvars -var="environment=testing"
terraform plan -var-file=dev.tfvars -var='subnet_cidrs=["10.0.1.0/24"]'

# 7. Variable precedence
export TF_VAR_environment=staging
printf '%s\n' 'var.environment' | terraform console -var-file=dev.tfvars
printf '%s\n' 'var.environment' | terraform console -var-file=dev.tfvars -var="environment=prod"
unset TF_VAR_environment

# 8. Terraform console
terraform console -var-file=dev.tfvars
# Evaluate the expressions in section 25, then type exit.

# 9. Production simulation (plan only; DO NOT APPLY)
terraform plan -var-file=prod.tfvars

# 10. Modify dev.tfvars: add Department = "IT" inside tags.
vim dev.tfvars
terraform fmt -recursive
terraform plan -var-file=dev.tfvars
terraform apply -var-file=dev.tfvars
terraform plan -var-file=dev.tfvars

# 11. Cleanup
terraform plan -destroy -var-file=dev.tfvars -out=destroy.tfplan
terraform show destroy.tfplan
terraform apply destroy.tfplan
terraform state list
aws ec2 describe-vpcs --filters "Name=vpc-id,Values=$VPC_ID" --region us-east-1 \
  --query 'Vpcs[].VpcId' --output json
rm -f dev.tfplan destroy.tfplan
```

## 24. Documentation-Driven Configuration

Terraform Registry resource documentation contains the information needed to write infrastructure configuration without memorizing every argument.

| Documentation section | Information |
|---|---|
| Example Usage | Resource or data source block structure |
| Argument Reference | Required and optional configuration inputs |
| Attribute Reference | Values available for outputs and references |
| Import | Existing resource adoption (Phase 09) |
| Timeouts | Supported operation timeout overrides |

| Requirement | Registry page | Fields used in project |
|---|---|---|
| Create VPC | [aws_vpc](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/resources/vpc) | `cidr_block`, DNS settings, `tags`, `id` |
| Create subnet | [aws_subnet](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/resources/subnet) | `vpc_id`, `cidr_block`, `availability_zone`, `map_public_ip_on_launch`, `tags`, `id` |
| Read AZs | [aws_availability_zones](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/data-sources/availability_zones) | `state`, `filter`, `names` |
| Read account identity | [aws_caller_identity](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/data-sources/caller_identity) | `account_id`, `arn`, `user_id` |

The links use the baseline 5.92.0 documentation; the Registry version selector can be changed to the exact installed version recorded in the lock file.

```mermaid
flowchart TD
  A[Infrastructure requirement] --> B[Select provider and version]
  B --> C[Identify resource or data source]
  C --> D[Read example and arguments]
  D --> E[Identify attributes]
  E --> F[Write configuration and references]
  F --> G[Format / validate / plan]
  G --> H[Review / apply / verify]
```

| File | Responsibility |
|---|---|
| `versions.tf` | Provider source and version requirements |
| `providers.tf` | Provider configuration |
| `variables.tf` | Input definitions |
| `locals.tf` | Internal calculations |
| `data.tf` | External data reads |
| `main.tf` | Managed infrastructure |
| `outputs.tf` | Exposed results |
| `dev.tfvars` | Environment input values |

These filenames are conventions; Terraform evaluates the module's configuration together.

## 25. Practical Tasks with Solutions

All tasks use the single AWS network project. No additional infrastructure or independent unsolved assignment is required. Run these tasks before the cleanup in section 22.

### Task 1 — Validate deployment inputs

**Solution:** The validation blocks in `variables.tf` reject unsupported environments and lists without exactly two subnet CIDRs.

```bash
terraform plan -var-file=dev.tfvars -var="environment=testing"
terraform plan -var-file=dev.tfvars -var='subnet_cidrs=["10.0.1.0/24"]'
```

Expected: both commands fail validation; no resources are changed.

### Task 2 — Test variable precedence

```bash
export TF_VAR_environment=staging
printf '%s\n' 'var.environment' | terraform console -var-file=dev.tfvars
# Expected: "dev"
printf '%s\n' 'var.environment' | terraform console -var-file=dev.tfvars -var="environment=prod"
# Expected: "prod"
unset TF_VAR_environment
```

The explicit variable file overrides the environment variable. The final CLI option overrides the explicit file.

### Task 3 — Inspect variables, locals and data sources

```bash
terraform console -var-file=dev.tfvars
```

Enter these expressions individually:

```hcl
var.project_name
var.environment
var.subnet_cidrs[0]
var.tags["Owner"]
local.name_prefix
local.common_tags
data.aws_availability_zones.available.names
aws_vpc.main.id
```

Expected: `devops`, `dev`, `10.0.1.0/24`, `DevOps`, `devops-dev`, calculated tags, AWS AZ names and the deployed VPC ID. Data source and resource values reflect the applied state available to the console. Type `exit`.

### Task 4 — Review a different environment

```bash
terraform plan -var-file=prod.tfvars
```

Expected: the VPC CIDR and both subnet CIDRs differ, so replacement is expected (typically three additions and three destructions). The plan must not be applied. The full production input solution is in section 20.

### Task 5 — Update standard tags and verify idempotency

Replace only the `tags` map in `dev.tfvars` with:

```hcl
tags = {
  Owner      = "DevOps"
  CostCenter = "Learning"
  Department = "IT"
}
```

```bash
terraform fmt -recursive
terraform plan -var-file=dev.tfvars
terraform apply -var-file=dev.tfvars
terraform plan -var-file=dev.tfvars
```

Expected: in-place updates to the VPC and two subnets, then no changes if the configuration and infrastructure remain stable. Complete cleanup using section 22.

## 26. Production Best Practices

| Practice | Production purpose |
|---|---|
| Declare meaningful typed inputs | Predictable module interfaces |
| Validate essential constraints | Reject incorrect deployment inputs |
| Use locals for names and tags | Consistent resource identification |
| Use data sources for existing infrastructure | Avoid duplicate infrastructure ownership |
| Expose useful outputs | Support pipelines, modules and downstream automation |
| Keep provider version constraints and lock file | Reproducible provider selection |
| Use temporary credentials and least privilege | Reduce credential exposure |
| Isolate state and access per environment | Reduce blast radius |
| Review every plan | Detect unintended replacement or deletion |
| Protect state and plan artifacts | Prevent exposure of infrastructure details and secrets |
| Manage network CIDRs and AZ selection intentionally | Avoid overlap and unintended replacement |
| Keep examples free of real secrets | Safe GitHub documentation |
| Verify deployment and cleanup | Confirm expected infrastructure and control cost |

### Quick Revision Table

| Component | Declaration | Reference / command |
|---|---|---|
| Variable | `variable "name"` | `var.name` |
| Local | `locals { ... }` | `local.name` |
| Output | `output "name"` | `terraform output name` |
| Resource | `resource "type" "name"` | `type.name.attribute` |
| Data source | `data "type" "name"` | `data.type.name.attribute` |
| List | `list(string)` | `var.name[0]` |
| Map | `map(string)` | `var.name["key"]` |
| Object | `object({...})` | `var.name.attribute` |
| Environment input | `TF_VAR_name` | `var.name` |
| Variable file | `dev.tfvars` | `-var-file=dev.tfvars` |
| Interpolation | `"${var.name}"` | Calculated string |
| Console | `terraform console` | Evaluate expressions |

## 27. Official Documentation

| Topic | Documentation |
|---|---|
| Input variables and precedence | [HashiCorp — Input Variables](https://developer.hashicorp.com/terraform/language/values/variables) |
| Types | [HashiCorp — Type Constraints](https://developer.hashicorp.com/terraform/language/expressions/type-constraints) |
| Locals | [HashiCorp — Local Values](https://developer.hashicorp.com/terraform/language/values/locals) |
| Outputs | [HashiCorp — Output Values](https://developer.hashicorp.com/terraform/language/values/outputs) |
| Data sources | [HashiCorp — Data Sources](https://developer.hashicorp.com/terraform/language/data-sources) |
| Sensitive data | [HashiCorp — Manage Sensitive Data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data) |
| Functions | [HashiCorp — Built-in Functions](https://developer.hashicorp.com/terraform/language/functions) |
| Console | [HashiCorp — Terraform Console](https://developer.hashicorp.com/terraform/cli/commands/console) |
| AWS provider | [Terraform Registry — AWS 5.92.0](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs) |
| VPC networking | [AWS — Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) |
| VPC pricing | [AWS — Amazon VPC Pricing](https://aws.amazon.com/vpc/pricing/) |

**Lab verification status:** Configuration and expected results are documented for execution in the sandbox; no live AWS deployment or Terraform CLI validation was performed while producing these notes.

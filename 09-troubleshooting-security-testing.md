# Phase 09 — Terraform Troubleshooting, Security & Testing

This phase uses an AWS network to practice diagnosing a failed deployment, preserving existing resources during a refactor and finding security issues before deployment. The first exercises use local checks. The AWS exercise uses one VPC and two subnets.

## Contents

| No. | Topic |
|---|---|
| 01 | [Diagnose a Terraform error](#p1) |
| 02 | [Read errors and debug logs](#p2) |
| 03 | [Recover from a partial apply](#p3) |
| 04 | [Investigate replacements and targeting](#p4) |
| 05 | [Provider version conflicts](#p5) |
| 06 | [Move count resources to for_each](#p6) |
| 07 | [Secrets and Terraform security](#p7) |
| 08 | [IAM and temporary credentials](#p8) |
| 09 | [Validation and native Terraform tests](#p9) |
| 10 | [TFLint — code quality](#p10) |
| 11 | [Trivy — find insecure infrastructure settings](#p11) |
| 12 | [Checkov — evaluate security policies](#p12) |
| 13 | [Policy as code and cost review](#p13) |
| 14 | [AWS project — recover and refactor a network](#p14) |
| 15 | [Essential commands and operating practices](#p15) |
| 16 | [Official documentation](#p16) |

<a name="p1"></a>

## 01. Diagnose a Terraform error

**Troubleshooting** means locating the first failed operation and testing a specific explanation. For example, an unknown resource argument points to the configuration. A rejected subnet range can come from AWS after Terraform has already created the VPC.

```mermaid
flowchart TD
 A["Read the first error and file name"] --> B{"When did it fail?"}
 B -->|Init| C["Check backend, profile and versions"]
 B -->|Validate| D["Check syntax, references and cycles"]
 B -->|Plan| E["Check identity, state key and proposed changes"]
 B -->|Apply| F["Compare AWS objects with Terraform state"]
 F --> G["Fix the cause and review a fresh plan"]
```

| Message or symptom | First check | Fix |
|---|---|---|
| Failed to get shared config profile | Does the same Linux user have the named profile? | Match the profile in the provider and backend to `devops-lab`. |
| AccessDenied | Identify the denied operation, identity and resource | Check the relevant permission in AWS IAM. A failed S3 lock write and a denied VPC creation need different permissions. |
| Already exists | Compare the existing AWS ID with `terraform state list` | Check ownership before importing or renaming. |
| Missing resource | Confirm the account, region and state key | Inspect the actual AWS object before approving recreation. |
| Cycle | Follow references in both directions | Remove the reverse dependency. Adding another `depends_on` cannot break a cycle. |
| Everything looks new | Check the S3 key and workspace | Stop before applying. An unused state key can initialize successfully. |

### Create the files

Use a fresh folder in Bash. Run all commands from `phase-09`. The `-chdir` option selects the project for a single command.

```bash
mkdir -p ~/terraform-learning/phase-09/{network/tests,scan-only}
cd ~/terraform-learning/phase-09
touch README.md .gitignore network/{versions.tf,main.tf,outputs.tf,.tflint.hcl}
touch network/tests/network.tftest.hcl scan-only/example.tf
```

| Folder | Purpose |
|---|---|
| `network/` | Terraform network configuration and mock tests |
| `network/tests/` | Automated checks that use a simulated AWS provider |
| `scan-only/` | Static analysis examples. Never run Terraform apply from this folder. |

Save this document as `README.md`. In your editor, paste the following into **.gitignore**.

```gitignore
**/.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tfplan
*.log
.env
*.pem
network/backend.tf
network/providers.tf
network/fault.tf
```

Keep the provider lock file in Git. The backend and profile examples are documented in Section 14. Save their active copies locally only when starting the AWS lab.

<a name="p2"></a>

## 02. Read errors and debug logs

**Validation** checks whether Terraform can understand the configuration. **Debug logging** records more detail about what Terraform tried. Start with the normal diagnostic, which usually includes the file, line and reason.

### Working baseline — network/versions.tf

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

### network/main.tf

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.90.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name = "phase09-vpc"
  }
}

resource "aws_subnet" "app" {
  count = 2

  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet("10.90.0.0/16", 8, count.index + 1)
  map_public_ip_on_launch = false

  tags = {
    Name = "phase09-app-${count.index + 1}"
  }
}
```

### network/outputs.tf

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_ids" {
  value = { for subnet in aws_subnet.app : subnet.cidr_block => subnet.id }
}
```

**Why key the output by CIDR?** Each subnet keeps its address range when the Terraform indexes change. You can compare the two ID mappings before and after the move.

### Lab 1 — Find an unsupported argument

Initialize without a backend for the local checks. This downloads the provider. It does not deploy the network.

```bash
terraform -chdir=network init -backend=false
terraform -chdir=network validate
```

In the VPC block only, deliberately change `cidr_block` to `cidr_blok`. Run `terraform -chdir=network validate` again. Look for an unsupported argument. A missing argument diagnostic may also appear. Both can come from the same typo.

**Fix** — Restore `cidr_block = "10.90.0.0/16"` and validate again. A parsing error such as a missing closing brace must also be repaired before Terraform can interpret the file.

### Lab 2 — Break a circular dependency

In the VPC block, temporarily insert `depends_on = [aws_subnet.app]`. The subnet already needs the VPC ID. The VPC would now wait for the subnet while the subnet waits for the VPC. Validate and observe the cycle. **Remove that one line** and validate again. The original `vpc_id = aws_vpc.main.id` supplies the correct dependency.

### Optional diagnostic command

```bash
TF_LOG=DEBUG terraform -chdir=network validate 2>terraform-debug.log
```

The logging setting applies to one command. Inspect the local log only if the normal error is unclear. Logs can expose confidential values. Delete the log after diagnosis and keep it out of tickets and Git.

<a name="p3"></a>

## 03. Recover from a partial apply

A **partial apply** occurs when some operations succeed before another fails. Terraform normally records successful objects. A failed apply does not automatically undo them.

**Example** — AWS creates the VPC and two subnets. A third subnet request conflicts with an existing range. Repeating the same apply leaves the conflict unresolved.

1. Stop competing runs and read the first AWS error.
2. Open **VPC → Your VPCs** and **VPC → Subnets**. Match the IDs with Terraform's state.
3. Fix the request that failed. Never delete state to clear an error.
4. Review a fresh full plan. If an existing AWS object is missing from state, resolve its ownership before retrying.

Section 14 reproduces this failure in a sandbox. If the error is about saving state, preserve any recovery file, stop deployments and resolve the backend failure before retrying.

<a name="p4"></a>

## 04. Investigate replacements and targeting

A **replacement** deletes and recreates a resource. A **targeted plan** limits the preview to selected resources and their dependencies. It can omit other pending changes.

| Plan symbol | Meaning | Example |
|---|---|---|
| `+` | Create | New subnet |
| `~` | Update in place | Change an Owner tag |
| `-` | Destroy | Remove a resource |
| `-/+` | Destroy and recreate | Replace a subnet |
| `+/-` | Create replacement first | Replacement with compatible lifecycle rules |

After the AWS deployment and before the address migration, run these **previews only**. The single quotes preserve the indexed resource address in Bash.

```bash
terraform -chdir=network plan -replace='aws_subnet.app[0]'
terraform -chdir=network plan -target='aws_subnet.app[0]'
terraform -chdir=network plan
```

The first preview requests replacement even if the subnet is healthy. The second narrows the plan and may show no changes. The last reviews the complete deployment. Do not apply the replacement. Routine changes use a full plan. For an unexpected replacement, locate the attribute marked `forces replacement` and compare it with AWS before approval.

<a name="p5"></a>

## 05. Provider version conflicts

A **version constraint** defines which releases are allowed. The **dependency lock file** records the release selected for the project. `~> 5.92` accepts 5.92 and later 5.x versions below 6.0.

| Symptom | Resolution |
|---|---|
| A module requires AWS 6.x while the root requires 5.x | Inspect `terraform -chdir=network providers`. Choose compatible module and provider requirements. |
| A locked provider no longer satisfies the intended constraint | Review the intended upgrade in a branch, run `terraform -chdir=network init -upgrade`, then inspect the lock file and full plan. |
| A recent argument is unsupported | Open the Registry documentation for the installed version. |

**Local exercise** — With the baseline initialized, temporarily replace `~> 5.92` with `>= 6.0, < 6.0` in `network/versions.tf`. Run `terraform -chdir=network init -backend=false`. No version satisfies both conditions. Restore `~> 5.92` and repeat initialization. Do not upgrade the lab just to clear this error.

<a name="p6"></a>

## 06. Move count resources to for_each

**Refactoring** changes how code identifies resources while preserving the AWS objects. Numeric indexes depend on position. Named keys make it easier to remove one application subnet without shifting the others.

| Existing address | New address | CIDR and AWS name to preserve |
|---|---|---|
| `aws_subnet.app[0]` | `aws_subnet.app["web"]` | `10.90.1.0/24` · `phase09-app-1` |
| `aws_subnet.app[1]` | `aws_subnet.app["api"]` | `10.90.2.0/24` · `phase09-app-2` |

**Wait until Section 14, Lab 8** to make this change. A move needs the original indexed resources in state. Replace only the subnet block in `network/main.tf` with all three blocks below. Keep the original VPC and outputs.

```hcl
resource "aws_subnet" "app" {
  for_each = {
    web = 1
    api = 2
  }

  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet("10.90.0.0/16", 8, each.value)
  map_public_ip_on_launch = false

  tags = {
    Name = "phase09-app-${each.value}"
  }
}

moved {
  from = aws_subnet.app[0]
  to   = aws_subnet.app["web"]
}

moved {
  from = aws_subnet.app[1]
  to   = aws_subnet.app["api"]
}
```

The mapping follows the original CIDRs. Alphabetical order would place `api` first, which would be the wrong mapping. The expected result is two address moves with zero infrastructure additions, changes or deletions.

<a name="p7"></a>

## 07. Secrets and Terraform security

A **secret** grants access to a system. Examples include AWS secret access keys, passwords and API tokens. Terraform's `sensitive` flag hides many normal displays, but values can still be stored in plans and state.

| Location | Safe handling |
|---|---|
| Terraform files | Use the existing profile. Keep credential values out of the files. |
| State and backups | Restrict read access. Enable S3 versioning, encryption and public access blocking. |
| Plans and debug logs | Treat them as sensitive. Never publish them in a public repository. |
| Runtime secrets | Let the application retrieve secrets with its IAM role when possible. |

**Example** — An EC2 application that needs one object can receive permission to read that object. It has no reason to read Terraform state. If a real key is committed, revoke or rotate it immediately, then review exposure and clean up the history.

<a name="p8"></a>

## 08. IAM and temporary credentials

**Least privilege** means granting only the permissions required for the job. **Temporary credentials** expire. A profile name alone does not establish whether its credentials are temporary.

In **AWS Console → IAM → Roles or Users → Permissions**, check the identity behind the sandbox profile. Review access to the network operations and the separate S3 state prefix. A successful identity check alone does not prove permission to create subnets.

| Failure | Check |
|---|---|
| Missing profile | Check `aws configure list-profiles` under the same operating-system user. |
| Expired session | Renew the configured sign-in session. For an IAM Identity Center profile, use `aws sso login --profile devops-lab`. |
| State read succeeds but the lock fails | Check access to the exact `.tflock` object, including delete permission for releasing it. |
| AWS denies subnet creation | Check the named EC2 action, region and any organization restrictions. |

Use short-lived role credentials for automation. Do not grant administrator access just to suppress an error.

<a name="p9"></a>

## 09. Validation and native Terraform tests

**Validation** checks configuration structure. **Testing** checks expected behavior. A **mock provider** simulates AWS so a test can inspect a plan without creating cloud resources.

### Lab 3 — Test both network rules locally

Create **network/tests/network.tftest.hcl** with the following content. Keep the baseline in `count` form until the live lab. Both assertions also work after refactoring.

```hcl
mock_provider "aws" {}

run "network_defaults" {
  command = plan

  assert {
    condition     = length(aws_subnet.app) == 2
    error_message = "The lab must have exactly two application subnets."
  }

  assert {
    condition     = alltrue([for s in aws_subnet.app : s.map_public_ip_on_launch == false])
    error_message = "Application subnets must disable automatic public IPv4 assignment."
  }
}
```

```bash
terraform -chdir=network fmt -recursive
terraform -chdir=network validate
terraform -chdir=network test
```

Expect one passing test run with two assertions. To see a failure, change the expected count in the test from `2` to `3`, run the test, then restore `2` and rerun. The AWS configuration stays unchanged. Only this mock test is designed to avoid deployment. Terraform tests that use real providers and apply operations can create billable resources.

<a name="p10"></a>

## 10. TFLint — code quality

A **linter** finds suspicious or unused code. The AWS plugin adds provider-specific rules. These exercises use Podman on CentOS Stream 9. Pulling the official images installs the scanner tools locally as containers. Run them from the project root before adding the real backend. Only the selected lab folder is mounted, read-only.

### Lab 4 — Find an unused declaration

```bash
sudo dnf install -y podman
podman pull ghcr.io/terraform-linters/tflint:latest
podman pull docker.io/aquasec/trivy:latest
podman pull docker.io/bridgecrew/checkov:latest
```

### network/.tflint.hcl

```hcl
plugin "terraform" {
  enabled = true
  preset  = "recommended"
}

plugin "aws" {
  enabled = true
  version = "0.48.0"
  source  = "github.com/terraform-linters/tflint-ruleset-aws"
}
```

Temporarily append the following block to `network/main.tf`.

```hcl
variable "unused_name" {
  type = string
}
```

```bash
podman run --rm -v "$PWD/network:/data:ro,Z" -w /data \
  --entrypoint /bin/sh ghcr.io/terraform-linters/tflint:latest \
  -c 'tflint --init && tflint'
```

Find `terraform_unused_declarations`. **Fix** — delete the entire `unused_name` block and run the same scan again. The plugin installation runs inside the temporary container and needs internet access. A download failure is a tool setup problem, not a clean scan. The `Z` option labels this dedicated folder for SELinux. Never mount your home directory or AWS credentials.

<a name="p11"></a>

## 11. Trivy — find insecure infrastructure settings

**Static scanning** reads configuration files without provisioning their resources. A security finding identifies a particular risk in the configuration.

### Lab 5 — Detect unrestricted SSH

Use **scan-only/example.tf** exclusively for the following example. It is deliberately insecure and has no deployment step.

```hcl
resource "aws_security_group" "example" {
  name        = "phase09-example"
  description = "Static scan exercise"

  ingress {
    description = "Unrestricted SSH example"
    protocol    = "tcp"
    from_port   = 22
    to_port     = 22
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

```bash
podman run --rm -v "$PWD/scan-only:/src:ro,Z" \
  docker.io/aquasec/trivy:latest config /src
```

Look for unrestricted inbound access. `0.0.0.0/0` includes every IPv4 address. If attached to a reachable server, this rule would permit SSH attempts from any IPv4 address. Leave the file unchanged until you run Checkov once.

<a name="p12"></a>

## 12. Checkov — evaluate security policies

**Checkov** compares infrastructure declarations with built-in security policies. A failed check identifies a policy, resource and location. It provides evidence for a review, not a complete compliance audit.

### Lab 6 — Compare findings and fix the source

```bash
podman run --rm -v "$PWD/scan-only:/src:ro,Z" \
  docker.io/bridgecrew/checkov:latest -d /src --framework terraform
```

Look for the unrestricted SSH check, commonly `CKV_AWS_24`. Exact findings depend on rule versions. This service does not need administrative access, so remove the inbound rule entirely. Replace **scan-only/example.tf** with the complete corrected example.

```hcl
resource "aws_security_group" "example" {
  name        = "phase09-example"
  description = "No inbound access required"
  ingress     = []
  egress      = []
}
```

Rerun both scanner commands. Verify the open SSH finding disappears. Check the tool output for files actually scanned, skipped policies, errors and other findings. A different finding can remain after this fix.

Scan the real network configuration separately before deployment.

```bash
podman run --rm -v "$PWD/network:/src:ro,Z" \
  docker.io/aquasec/trivy:latest config /src
podman run --rm -v "$PWD/network:/src:ro,Z" \
  docker.io/bridgecrew/checkov:latest -d /src --framework terraform
```

Review any reported issues. For example, a VPC flow logging policy may flag this small lab. Record the missing control and evaluate the logging destination and cost before adding it. Do not silently suppress checks. Do not place policy exceptions or real secrets in the scan folders.

<a name="p13"></a>

## 13. Policy as code and cost review

**Policy as code** turns a requirement into an automated check. For example, a pull request that opens SSH to the internet fails the Checkov check until the rule is removed or a documented exception is approved. The pipeline must enforce the check's exit status.

**Cost estimation** predicts spending before deployment. Review additions and replacements in the plan. Use [AWS Pricing Calculator](https://calculator.aws/) for services with hourly or usage charges. This lab creates no EC2 instances, NAT gateways or public IPv4 addresses. S3 requests and stored state versions can incur charges.

<a name="p14"></a>

## 14. AWS project — recover and refactor a network

### Lab 7 — Recover from a subnet conflict

Use a sandbox AWS account. Start with the original `count = 2` configuration from Section 2. Remove all deliberate errors from earlier exercises. Keep `scan-only` outside `network`.

1. Open the AWS console account menu. Compare the account ID with the command below. If your existing sandbox profile has another name, use that name in the command and both files.
2. Open **S3 → Buckets** and select the existing Phase 05 state bucket. Record its name and region. Check **Properties → Bucket Versioning** and **Permissions → Block public access**.
3. Under **Objects**, verify that `phase-09/dev/terraform.tfstate` is unused. If it exists, inspect its ownership before proceeding. Leave earlier state files alone.
4. Open **VPC → Your VPCs** in **US East (N. Virginia)**. Confirm you are in the intended sandbox.

```bash
aws sts get-caller-identity --profile devops-lab --query Account --output text
touch network/{providers.tf,backend.tf,fault.tf}
```

### network/providers.tf

The provider determines where Terraform creates the network.

```hcl
provider "aws" {
  region  = "us-east-1"
  profile = "devops-lab"
}
```

### network/backend.tf

The **backend** determines where Terraform stores state. Replace the bucket name. Set this block's region to the bucket's actual region. The **key** is the object's path inside the bucket. The **lock file** prevents simultaneous writers using the same locking configuration.

```hcl
terraform {
  backend "s3" {
    bucket       = "replace-with-your-existing-bucket"
    key          = "phase-09/dev/terraform.tfstate"
    region       = "us-east-1"
    profile      = "devops-lab"
    encrypt      = true
    use_lockfile = true
  }
}
```

### network/fault.tf

This temporary resource requests the same range as subnet 1. The explicit dependency makes Terraform wait for both valid subnets before attempting the duplicate.

```hcl
resource "aws_subnet" "conflict" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.90.1.0/24"
  depends_on = [aws_subnet.app]
}
```

```bash
terraform -chdir=network init
terraform -chdir=network workspace show
terraform -chdir=network apply
```

Use the `default` workspace. Stop if initialization asks to migrate unexpected state or if the workspace differs. For a fresh state, review **4 to add, 0 to change, 0 to destroy** before entering `yes`. Expect AWS to reject the duplicate with `InvalidSubnet.Conflict`. If the failure differs, diagnose that error first.

```bash
terraform -chdir=network state list
```

| Expected state address | AWS console verification |
|---|---|
| `aws_vpc.main` | **VPC → Your VPCs** shows `phase09-vpc` |
| `aws_subnet.app[0]` | **VPC → Subnets** shows `phase09-app-1` with `10.90.1.0/24` |
| `aws_subnet.app[1]` | The same VPC contains `phase09-app-2` with `10.90.2.0/24` |

**Fix** — Delete only `network/fault.tf` in the editor. The desired network has two subnets. There is no need to invent a third range.

```bash
terraform -chdir=network plan
```

Expect no resource changes. If Terraform needs to save outputs, run `terraform -chdir=network apply` and approve only the output changes. If the plan proposes recreating existing resources, stop and compare the state key, account and IDs.

```bash
terraform -chdir=network output subnet_ids
```

Record both subnet IDs beside their CIDRs. Try the preview commands in Section 4 now.

### Lab 8 — Preserve the subnet IDs

Replace the subnet block using Section 6, including both `moved` blocks. Keep the VPC unchanged.

```bash
terraform -chdir=network fmt
terraform -chdir=network validate
terraform -chdir=network test
terraform -chdir=network plan
```

Look for `[0]` moving to `["web"]` and `[1]` moving to `["api"]`. Expect **0 to add, 0 to change, 0 to destroy**. If a replacement appears, check the key-to-CIDR mapping and both move addresses before proceeding.

```bash
terraform -chdir=network apply
terraform -chdir=network state list
terraform -chdir=network output subnet_ids
terraform -chdir=network plan
```

Review the moves again before approving. Confirm the new state addresses, compare both IDs with your saved values and verify them in **VPC → Subnets**. The final plan should show no changes. Keep the move declarations in Git so older deployments can follow the same migration.

### Clean up

```bash
terraform -chdir=network destroy
terraform -chdir=network state list
```

Approve only the two lab subnets and the lab VPC. Verify the state list is empty and the resources are gone in the VPC console. Keep the shared S3 bucket and its state history.

<a name="p15"></a>

## 15. Essential commands and operating practices

| Task | Command from `phase-09` |
|---|---|
| Check formatting without edits | `terraform -chdir=network fmt -check -recursive` |
| Check configuration | `terraform -chdir=network validate` |
| Run the mock test | `terraform -chdir=network test` |
| Preview all changes | `terraform -chdir=network plan` |
| Inspect one subnet after the move | `terraform -chdir=network state show 'aws_subnet.app["web"]'` |
| Review changes made outside Terraform | `terraform -chdir=network plan -refresh-only` |

- After a failed deployment, compare AWS with state before retrying. Reverting a Git commit restores code. Recovering deleted data requires a separate backup or recovery procedure.
- If state is locked, identify the owner and check for running jobs. Release a stale lock only after verifying the original writer has stopped.
- In CI, pin reviewed scanner versions or image digests and commit `network/.terraform.lock.hcl`. Keep credentials, state, plans and logs out of Git.

<a name="p16"></a>

## 16. Official documentation

| Topic | Documentation |
|---|---|
| State and locking | [S3 backend and IAM permissions](https://developer.hashicorp.com/terraform/language/backend/s3) |
| Diagnostics | [Debug logging](https://developer.hashicorp.com/terraform/internals/debugging) · [Plan options](https://developer.hashicorp.com/terraform/cli/commands/plan) |
| Refactoring and tests | [Moved blocks](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring) · [Mock providers](https://developer.hashicorp.com/terraform/language/tests/mocking) |
| Linting | [TFLint](https://github.com/terraform-linters/tflint) · [AWS plugin](https://github.com/terraform-linters/tflint-ruleset-aws) |
| Security scanning | [Trivy](https://github.com/aquasecurity/trivy) · [Checkov container usage](https://www.checkov.io/4.Integrations/Docker.html) |

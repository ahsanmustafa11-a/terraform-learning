# Phase 05 — Terraform State Management, Remote Backends & Import

Terraform state connects resources in code to real AWS resources. This phase moves local state to Amazon S3, tests locking, resolves configuration drift, and brings an existing subnet under Terraform management.

## Table of contents

| No. | Topic |
|---:|---|
| 01 | [How Terraform state works](#p1) |
| 02 | [State files and terminology](#p2) |
| 03 | [Local and remote state](#p3) |
| 04 | [First deployment and state inspection](#p4) |
| 05 | [Backend configuration](#p5) |
| 06 | [Create the S3 bucket in the AWS Console](#p6) |
| 07 | [Security, versioning and access](#p7) |
| 08 | [Migrate local state to S3](#p8) |
| 09 | [Test native S3 locking](#p9) |
| 10 | [Detect and resolve drift](#p10) |
| 11 | [Import a subnet created in AWS](#p11) |
| 12 | [Import blocks and configuration generation](#p12) |
| 13 | [Rename resources without recreation](#p13) |
| 14 | [Backup, recovery and troubleshooting](#p14) |
| 15 | [Environment isolation and cleanup](#p15) |
| 16 | [Essential commands in lab order](#p16) |
| 17 | [Production practices and documentation](#p17) |

<a name="p1"></a>

## 01. How Terraform state works

**Terraform state** is Terraform’s saved record of the objects it manages and their last known properties. A **resource address** is the name Terraform uses in your code. A **binding** connects that address to one real object.

A VPC has two identities. Terraform calls it `aws_vpc.main`. AWS assigns an ID such as `vpc-0123456789abcdef0`. State connects them so Terraform can update the correct VPC.

```mermaid
flowchart TD
  A["Configuration · desired settings"] --> P["Terraform plan"]
  B["State · recorded resource IDs"] --> P
  C["AWS · current settings"] --> P
  P --> D{"Any differences?"}
  D -->|Yes| E["Review proposed changes"]
  D -->|No| F["No action"]
```

| Term | Example |
|---|---|
| Desired state | The configuration sets `Environment = "dev"`. |
| Recorded state | The last saved snapshot records `dev`. |
| Actual state | Someone changed the AWS tag to `staging` in the console. |
| Drift | The AWS tag differs from the recorded value. A normal plan proposes restoring the configured value. |

<a name="p2"></a>

## 02. State files and terminology

A **snapshot** is a saved copy of state at a particular point in time. For example, a snapshot from before the import records the VPC and one subnet. A later snapshot also records the imported subnet. Both belong to the same lineage, but the later snapshot has a higher serial number.

| Name | Meaning |
|---|---|
| `terraform.tfstate` | Active state when using the default local backend |
| `terraform.tfstate.backup` | An earlier local snapshot, when generated |
| `.terraform/` | Local provider files and backend settings. Keep private. |
| `.terraform.lock.hcl` | Selected provider versions and checksums. Commit this file. |
| `terraform.tfstate.tflock` | Temporary S3 lock object during a state operation |
| Serial | Revision number within a Terraform state history |
| Lineage | Identifier for that history |
| S3 version ID | Identifier AWS assigns to a particular stored object version |

**Two different locks** — The provider lock file makes plugin installation repeatable. The temporary S3 lock coordinates Terraform operations that share a state key.

<a name="p3"></a>

## 03. Local and remote state

**Local state** means Terraform saves the active snapshot in your project folder. **Remote state** means Terraform stores it in a service such as Amazon S3.

**Example** — You create a network from your laptop, then a pipeline runs the same configuration. With only local state, the pipeline might see an empty project and propose another VPC. With the same S3 bucket, key, workspace and permissions, it can read the existing resource IDs.

| Question | Local backend | S3 backend in this lab |
|---|---|---|
| Where is the active snapshot? | Project directory | Private bucket in N. Virginia |
| Who can read it? | Users with filesystem access | Authorized AWS identities |
| How are writes coordinated? | Local file locking | Native S3 lock object |
| How can an older snapshot be found? | Local backups | S3 object versions |

A remote backend shares the state with authorized team members. It does not share the project source code. Keep the Terraform files in Git and protect the state separately.

<a name="p4"></a>

## 04. First deployment and state inspection

**Initialization** prepares the project and installs its provider. A **plan** previews proposed changes. **Apply** presents the plan for approval and performs the accepted changes. An **output** exposes a useful result, such as the created VPC ID.

In this lab a **VPC** is a private network in AWS. A **subnet** is a range of addresses inside it. The VPC uses `10.50.0.0/16`, and its first subnet uses the smaller range `10.50.1.0/24`.

Use a fresh folder named `phase-05`. Open it in your editor and use **Terminal → New Terminal**. Use **New File** to create only the three files shown here. Copy each code block into the file named above it. Add the [Git exclusions](#p17) before committing anything. Create `backend.tf` only when you reach Section 8.

Use Terraform CLI 1.10 or newer, the existing `devops-lab` AWS profile, and a sandbox account. In the AWS Console select **US East (N. Virginia) · us-east-1**. Compare the account number in the top-right account menu with the result of this one identity check.

```bash
aws sts get-caller-identity --profile devops-lab --query Account --output text
```

Stop if the accounts differ. The configuration uses the same profile for infrastructure and state access. No shell variables, credentials in code, or variable files are needed.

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

### main.tf

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.50.0.0/16"
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = {
    Name        = "phase05-vpc"
    Environment = "dev"
    ManagedBy   = "Terraform"
  }
}

resource "aws_subnet" "application" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.50.1.0/24"
  map_public_ip_on_launch = false

  tags = {
    Name      = "phase05-application"
    ManagedBy = "Terraform"
  }
}

output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_id" {
  value = aws_subnet.application.id
}
```

### Lab 1 — Create the network

```bash
terraform init
terraform apply
```

Review the plan. Approve only **2 to add, 0 to change, 0 to destroy**. Enter `yes` when prompted.

**Verify in AWS**

1. Open [VPC Console](https://console.aws.amazon.com/vpc/home?region=us-east-1) → **Your VPCs**. Search for `phase05-vpc` and confirm the CIDR is `10.50.0.0/16`.
2. Open **Subnets**. Select `phase05-application`. Confirm `10.50.1.0/24` and the same VPC ID.
3. Record both IDs privately. They should remain unchanged through migration and renaming.

**Verify in Terraform**

```bash
terraform state list
```

Expect `aws_vpc.main` and `aws_subnet.application`. AWS shows what exists. The state list shows which addresses Terraform tracks. To inspect one binding, use `terraform state show aws_vpc.main`.

Before migration, use the file manager to **copy** `terraform.tfstate` into a private, access-restricted backup folder outside the Git repository. Leave the original in place. Avoid opening or editing raw state.

<a name="p5"></a>

## 05. Backend configuration

**What is a backend?** A backend is the part of Terraform that decides where to read and save state. Some backends also coordinate access through locking. Without a backend block, Terraform uses its local backend.

**What is a provider?** A provider is a plugin that talks to a service API to read and manage resources. The AWS provider creates the VPC and subnet. The S3 backend records their IDs.

**Example** — When you change a VPC tag, Terraform reads the existing VPC ID from the backend. The AWS provider updates that VPC. Terraform then saves the latest snapshot to the backend.

| Question | Lab answer |
|---|---|
| Which service stores the snapshot? | Amazon S3 |
| Which container holds it? | Your S3 bucket |
| Which object identifies this deployment? | `dev/phase-05/terraform.tfstate`, called the key |
| Which component changes the VPC? | The AWS provider |

```mermaid
flowchart TD
  T["Terraform CLI"] --> P["AWS provider"]
  T --> B["S3 backend"]
  P --> V["VPC and subnets"]
  B --> S["State object"]
  B --> L["Temporary lock"]
  S --> H["Version history"]
```

| Backend setting | Purpose |
|---|---|
| `bucket` | The bucket name copied from S3 |
| `key` | The exact object path for this deployment |
| `region` | Region of the bucket |
| `profile` | Local AWS credential profile |
| `encrypt` | Request server-side encryption |
| `use_lockfile` | Coordinate writes using S3 native locking |

<a name="p6"></a>

## 06. Create the S3 bucket in the AWS Console

**Backend bootstrapping** means preparing the storage Terraform needs before it can use a remote backend. A **bucket** is an S3 container. An **object** is an item stored inside it. The **key** is the object's full name inside the bucket.

**Example** — You create the bucket in the console. Terraform creates the state object during migration. Because the bucket was created separately, destroying this lab's VPC leaves the bucket available for the next project.

### Lab 2 — Prepare state storage

If a dedicated lab bucket already exists in `us-east-1`, skip creation. Check its settings in Section 7 and confirm the Phase 05 key has no existing state or historical versions. Keep existing team buckets and their settings untouched.

1. Open the [Amazon S3 Console](https://console.aws.amazon.com/s3/home?region=us-east-1).
2. Select **General purpose buckets → Create bucket**.
3. Set the following options. Leave other settings at their defaults.

| Console field | Selection |
|---|---|
| AWS Region | US East (N. Virginia) |
| Bucket type | General purpose |
| Bucket namespace, if shown | Global namespace |
| Bucket name | A unique lowercase name such as `tfstate-devops-p05-7c39b12e`. Change the suffix. |
| Object Ownership | ACLs disabled |
| Block Public Access | Keep **Block all public access** selected |
| Bucket Versioning | **Enable** |
| Default encryption | **Server-side encryption with Amazon S3 managed keys (SSE-S3)** |
| Object Lock | Leave disabled. Terraform uses its own temporary lock object. |

4. Choose **Create bucket**. Open the bucket and copy its exact name.
5. Allow 15 minutes after enabling versioning for the first time before writing state. Use this interval to verify the settings below.

Terraform creates the object path on migration. No manual folder creation or state upload is needed.

<a name="p7"></a>

## 07. Security, versioning and access

| Control | What it means | Example in this lab |
|---|---|---|
| Versioning | S3 keeps earlier copies when an object changes. | Retrieve a snapshot from before a subnet import. |
| SSE-S3 | Amazon S3 encrypts stored data using keys it manages. | S3 encrypts each state object at rest. |
| Block Public Access | S3 restricts public access through policies and access lists. | The state bucket stays private. |
| IAM | AWS Identity and Access Management defines who can perform which actions. | A deployment role can save state and remove its temporary lock. |
| Least privilege | Grant only the actions required for a specific role. | A normal deployment role can release a lock without deleting the state object. |

State may contain confidential information. Anyone authorized to download a snapshot may be able to read those values even when Terraform hides them in its normal output.

| Console location | Expected setting |
|---|---|
| S3 → bucket → **Properties → Bucket Versioning** | Enabled |
| **Properties → Default encryption** | SSE-S3 for this lab |
| **Permissions → Block public access** | All settings enabled |
| **Objects → Show versions** | No previous state at `dev/phase-05/terraform.tfstate` before the first migration |

If the destination already contains state or a delete marker, pause and identify the deployment that owns it. A missing current object alone does not establish that the key is unused.

**IAM access** — In **IAM → Users** or **Roles**, select the identity behind the profile and open **Permissions**. The following table separates everyday access from recovery access.

| Scope | Access required |
|---|---|
| Bucket and relevant prefix | `s3:ListBucket` |
| Exact state object | `s3:GetObject` and `s3:PutObject` |
| Exact `.tflock` object | `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject` |
| Version history and recovery | `s3:ListBucketVersions` and `s3:GetObjectVersion` |

The usual default-workspace workflow does not need deletion rights on the state itself. Console browsing, bucket setup and network operations can require additional permissions. Check the denied action and resource if AWS returns **AccessDenied**.

<a name="p8"></a>

## 08. Migrate local state to S3

**State migration** copies the existing record of managed resources to a new backend. The original AWS objects keep their IDs. **Reconfiguration** changes which backend Terraform reads without transferring the old snapshot.

**Example** — Before migration, your computer holds the record for `aws_vpc.main`. After migration, S3 holds that record. The VPC and subnet should have exactly the same IDs in both checks.

### Lab 3 — Move state while keeping both AWS IDs

Create `backend.tf` beside `main.tf` and paste the block below. Replace the placeholder with the bucket name from Section 6. Use the plain name without `s3://`.

### backend.tf

```hcl
terraform {
  backend "s3" {
    bucket       = "REPLACE-WITH-YOUR-BUCKET-NAME"
    key          = "dev/phase-05/terraform.tfstate"
    region       = "us-east-1"
    profile      = "devops-lab"
    encrypt      = true
    use_lockfile = true
  }
}
```

```bash
terraform init -migrate-state
```

Confirm the copy only when the source is your current local state and the destination is the empty lab key. If Terraform asks to overwrite existing remote state, stop.

**Verify the migration**

1. In **S3 → bucket → Objects**, open **dev → phase-05**. Confirm `terraform.tfstate` exists.
2. Run the two commands below. Compare both IDs with the IDs recorded in Lab 1.
3. Expect **No changes**. If Terraform proposes creating both resources again, stop and check the backend key and account.

```bash
terraform output
terraform plan
```

| Initialization option | Effect |
|---|---|
| `-migrate-state` | Copies the existing state to a new backend after confirmation |
| `-reconfigure` | Initializes the specified backend without copying old state |

After migration, `.terraform/terraform.tfstate` contains local backend metadata. The active network state is in S3.

<a name="p9"></a>

## 09. Test native S3 locking

**State locking** gives one Terraform operation exclusive access to the state while it works. A **lock timeout** is how long another operation will wait. A **stale lock** is a lock left behind after its owner stopped running.

**Example** — Engineer A is approving a tag change. Engineer B starts a plan against the same state key. B waits until A releases the lock or the timeout expires. The lock protects Terraform operations on that state key. It cannot prevent an AWS Console edit.

### Lab 4 — Two Terraform sessions

1. Add `Department = "IT"` inside the **VPC** tags in `main.tf`. Save the file.
2. In **Terminal 1**, run `terraform apply`. Expect one in-place tag update. Leave the approval prompt open.
3. Refresh **S3 → bucket → Objects → dev → phase-05** with **Show versions** off. During the operation, look for `terraform.tfstate.tflock` beside the state object.
4. Open **Terminal 2** in the same project folder and run the command below.

```bash
terraform plan -lock-timeout=10s
```

When the first session holds the lock, the second should time out with a state lock error. If the second succeeds, check both sessions use the same backend key and that the first operation is still active.

5. Return to Terminal 1 and approve the tag change. Refresh S3. The current lock object should disappear.
6. Retry `terraform plan` in Terminal 2. Expect no changes.

A versioned bucket can retain historical lock versions. These do not indicate a current active lock. Never delete lock objects manually to bypass a running operation.

<a name="p10"></a>

## 10. Detect and resolve drift

**Drift** is a change made outside Terraform that differs from what Terraform last recorded. **Reconciliation** means deciding whether to restore the code's intended value or update the code to accept the external change.

**Refresh-only** updates Terraform’s view of AWS without changing the AWS resources. For example, recording the new `staging` tag in state alone leaves `dev` in the configuration. The next normal plan will still propose `dev`.

### Lab 5 — Change one tag outside Terraform

Open **VPC → Your VPCs → phase05-vpc → Tags → Manage tags**. Depending on the console layout, **Manage tags** may be under **Actions**. Change `Environment` from `dev` to `staging` and save.

```bash
terraform plan
```

Expect Terraform to propose changing `staging` back to `dev`. Choose the workflow that matches who owns the change.

| Situation | Action | Verification |
|---|---|---|
| Accidental edit | Run `terraform apply` and approve only the tag correction | Refresh the VPC Tags tab. It should show `dev`. |
| Approved change | Set `Environment = "staging"` in the VPC tags in `main.tf`. Run `terraform apply -refresh-only` and review the recorded differences. | A normal `terraform plan` should show no changes. |

To practice both, complete the first row, repeat the console edit, then complete the second row. Keep the Department tag. A refresh-only operation updates state. The configuration edit makes the approved change permanent.

<a name="p11"></a>

## 11. Import a subnet created in AWS

**What is Terraform import?** Import links an existing AWS object to a Terraform resource address so Terraform can manage its future changes. The object keeps its original AWS ID. The CLI import command writes the binding to state immediately and requires a matching resource block.

**Example** — A colleague created `phase05-imported` in the AWS Console. Your code calls it `aws_subnet.imported`. Import connects the two, allowing the next plan to compare the code with that exact subnet.

```mermaid
flowchart TD
  A["Existing subnet in AWS"] --> B{"What should Terraform do?"}
  B -->|Read its ID only| C["Use a data source"]
  B -->|Manage future changes| D["Import the subnet ID"]
  D --> E["State links the ID to aws_subnet.imported"]
  E --> F["Check the plan for unexpected changes"]
```

| Part of the import | Example | Where it comes from |
|---|---|---|
| Resource type | `aws_subnet` | AWS provider documentation |
| Logical name | `imported` | Your resource block |
| Resource address | `aws_subnet.imported` | Type and logical name joined by a dot |
| Import ID | `subnet-0123456789abcdef0` | Subnet ID copied from the AWS Console |

**Ownership matters.** Adopting a resource lets Terraform change or delete it later. Use only the new lab subnet below. A shared subnet managed by another team should generally be read through a data source.

### Lab 6 — Create an existing resource in the console

1. Open **VPC → Subnets → Create subnet**.
2. Select the VPC ID recorded in Lab 1. Confirm its CIDR is `10.50.0.0/16`.
3. Enter the following values and select **Create subnet**.

| Setting | Value |
|---|---|
| Subnet name | `phase05-imported` |
| Availability Zone | No preference, or an available standard AZ |
| IPv4 VPC CIDR block | `10.50.0.0/16` |
| IPv4 subnet CIDR block | `10.50.2.0/24` |

4. Select the new subnet and copy its **Subnet ID**. Under **Details**, confirm automatic public IPv4 assignment is disabled. Check the **Name** tag.
5. Run `terraform state list`. The console now shows two subnets, but Terraform still tracks just the original subnet and VPC.

**Choose one import method for this subnet.** Use Section 12 for a reviewable import plan, or follow the CLI method below. Once imported, skip the other method. Each AWS object should have one Terraform address.

### Method A — CLI import

Create `imported.tf` beside `main.tf` and paste the full block below.

### imported.tf

```hcl
resource "aws_subnet" "imported" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.50.2.0/24"
  map_public_ip_on_launch = false

  tags = {
    Name = "phase05-imported"
  }
}
```

Replace `subnet-EXAMPLE` with the copied Subnet ID. Run the import before any normal apply.

```bash
terraform import aws_subnet.imported subnet-EXAMPLE
terraform plan
```

The CLI writes the binding directly to state. Expect no changes. If replacement is proposed, compare the ID, VPC, CIDR, AZ and tags with the console before proceeding.

| Requirement | Terraform approach |
|---|---|
| Look up a shared subnet owned by another team | Data source |
| Adopt a subnet that this project will manage | Import |
| Provision a new subnet | Resource block and apply |

<a name="p12"></a>

## 12. Import blocks and configuration generation

An **import block** describes an adoption request in Terraform code. It gives the team a chance to review the planned import before approval. **Configuration generation** reads an existing object and drafts its resource block when one has not been written yet.

**Example** — For the subnet in Section 11, `to` names the destination in Terraform. `id` identifies the actual subnet in AWS. The import block tells Terraform which object to adopt. The resource block describes how it should be managed afterward.

### Lab 7 — Method B, an alternative to Lab 6’s CLI import

Start with the console-created subnet still outside state. Skip this section if Method A succeeded. Create `imports.tf` beside `main.tf` and paste the block below. Replace the ID placeholder with the real Subnet ID.

### imports.tf

```hcl
import {
  to = aws_subnet.imported
  id = "REPLACE-WITH-SUBNET-ID"
}
```

| Field | Meaning |
|---|---|
| `to` | Destination Terraform address |
| `id` | Existing AWS identifier copied from Subnets |

**With a known configuration** — Create `imported.tf` using the complete resource block in Section 11. Go directly to **Review the import** below.

**To generate a starting configuration** — Leave `imported.tf` absent and ensure `generated.tf` does not exist. Run this command once.

```bash
terraform plan -generate-config-out=generated.tf
```

Open `generated.tf` in the editor. Compare its CIDR, VPC and tags with the console. Generated code may contain defaults or conflicting arguments. To use the clean lab configuration, rename the generated file to `generated.tf.example` and copy the Section 11 resource block into `imported.tf`. Keep just one active resource definition. If generation failed before creating a file, use the same clean block.

**Review the import**

```bash
terraform apply
```

At the approval prompt expect **1 to import, 0 to add, 0 to change, 0 to destroy**. Approve only that result. After success, remove the one-time `imports.tf` file using the editor. Keep `imported.tf`.

**Verify either method** — Run `terraform state show aws_subnet.imported`. The ID must match the console subnet. A normal `terraform plan` should report no changes. Imported infrastructure is now included in future destroy plans.

<a name="p13"></a>

## 13. Rename resources without recreation

**Refactoring** changes how code is organized while preserving the existing infrastructure. A **moved block** tells Terraform that an old address and a new address refer to the same object.

**Example** — You shorten `aws_subnet.application` to `aws_subnet.app`. An import connects a previously unmanaged subnet to Terraform. A move updates the address of a subnet already in state. Both operations should preserve its AWS ID.

### Lab 8 — Change a Terraform address

In `main.tf`, replace the existing application subnet block and both output blocks with the code below. Keep the VPC block above them unchanged. Leave `imported.tf` alone.

```hcl
resource "aws_subnet" "app" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.50.1.0/24"
  map_public_ip_on_launch = false

  tags = {
    Name      = "phase05-application"
    ManagedBy = "Terraform"
  }
}

output "vpc_id" {
  value = aws_vpc.main.id
}

output "subnet_id" {
  value = aws_subnet.app.id
}
```

Create `moved.tf` in the same folder before applying the rename.

### moved.tf

```hcl
moved {
  from = aws_subnet.application
  to   = aws_subnet.app
}
```

```bash
terraform apply
```

Approve only an address move with **zero additions, changes or destructions**. Check **VPC → Subnets**. The application subnet ID should be identical to Lab 1. The subnet's AWS Name tag also stays unchanged.

| Operation | Effect on Terraform | Effect on AWS |
|---|---|---|
| `moved` block | Changes the address through a reviewed plan | Keeps the object |
| `terraform state mv` | Changes the address immediately | Keeps the object |
| `terraform state rm` | Forgets the binding | Leaves the object running |
| `terraform destroy` | Removes bindings as managed objects are deleted | Deletes managed objects |

**CLI alternative only** — With the same two code edits and no `moved.tf`, `terraform state mv aws_subnet.application aws_subnet.app` performs the rename. Skip it if the move already succeeded.

For a safe preview of removing ownership, use `terraform state rm -dry-run aws_subnet.imported`. It changes nothing. A real removal with the resource block still present can lead to an attempted duplicate creation.

<a name="p14"></a>

## 14. Backup, recovery and troubleshooting

A **backup** is a saved snapshot that can be retrieved later. **Recovery** means using a verified snapshot to restore Terraform's record of the infrastructure after loss or damage.

**Example** — A snapshot saved before the import contains two managed objects. A snapshot saved afterward contains three. Restoring the earlier version could leave the imported subnet running in AWS without a binding. Restoring state alone cannot recreate a deleted subnet.

### Lab 9 — Retrieve an earlier snapshot through S3

1. Open **S3 → bucket → Objects → dev → phase-05**.
2. Open `terraform.tfstate` and select **Versions**, or enable **Show versions** in the object list.
3. Choose an older version of the exact state object using its timestamp and version ID. Ignore lock objects and delete markers.
4. Choose **Actions → Download** or **Download**. Save the snapshot in a restricted backup folder outside Git. Use a date in its local filename.
5. In your file manager, confirm the file was saved and has a nonzero size. The console should still show the original latest version.

This exercise retrieves a backup. A successful download alone cannot prove the snapshot is suitable for a live restore. For an actual incident, pause deployments, preserve the current version, and verify the selected snapshot's lineage, serial and resource IDs before restoring it. Review the next plan before resuming automation. Restoring state does not recreate deleted AWS resources.

| Symptom | First check |
|---|---|
| Profile missing | Verify that the terminal uses the OS account where `devops-lab` is configured. |
| S3 access denied | Check account, bucket region, object prefix and the denied IAM action. |
| State lock error | Identify the owning terminal or pipeline and wait for it to finish. Only use `terraform force-unlock LOCK_ID` for your own confirmed abandoned lock. |
| Import says object missing | Check account, region and Subnet ID in the console. |
| Unexpected recreation | Stop. Check the backend key, resource address and existing state binding. |

<a name="p15"></a>

## 15. Environment isolation and cleanup

**State isolation** gives each environment its own record of resources and its own lock. **Cleanup** removes the managed objects that belong to a particular lab.

**Example** — Development and production can both use the address `aws_vpc.main` if each has a different state key. Each key then maps that address to its own AWS VPC ID. Changing a variable file alone does not change the active state key.

Use separate root directories, state keys and appropriate IAM boundaries for independent environments.

| Deployment | Example S3 key |
|---|---|
| Current lab | `dev/phase-05/terraform.tfstate` |
| Next lab | `dev/phase-06/terraform.tfstate` |
| Production network | `prod/network/terraform.tfstate` |

Keep the current key unchanged during cleanup. A different key points at a different state history.

### Lab 10 — Remove only the lab network

1. Run `terraform state list`. Expect `aws_vpc.main`, `aws_subnet.app` and `aws_subnet.imported` after the rename.
2. Check the VPC and both subnet IDs against the AWS Console. If the imported subnet is missing from state, finish the import before continuing.
3. Run the command below. At the confirmation prompt, review all three addresses. Enter `yes` only if they match the dedicated lab resources.

```bash
terraform destroy
```

4. In **VPC → Subnets**, refresh and search for the previous subnet IDs. In **Your VPCs**, confirm the lab VPC ID is gone.
5. In **S3 → General purpose buckets**, confirm the bucket and its version history remain. The bucket was created separately. Keeping it for Phase 06 can incur storage and request charges.

<a name="p16"></a>

## 16. Essential commands in lab order

These are the same operations used above. Run each at the matching step. The AWS Console handles bucket setup, tags, subnet creation, version downloads and visual checks.

| Step | Command | Check |
|---|---|---|
| Account | `aws sts get-caller-identity --profile devops-lab --query Account --output text` | Matches the console account |
| Initialize | `terraform init` | Local backend |
| Deploy | `terraform apply` | Two additions |
| Inspect | `terraform state list` | VPC and application subnet |
| Migrate | `terraform init -migrate-state` | Confirm the copy to the empty S3 key |
| Verify | `terraform output` then `terraform plan` | Original IDs, no changes |
| Test locking | `terraform apply` in Terminal 1, then `terraform plan -lock-timeout=10s` in Terminal 2 | Second operation waits or times out |
| Drift | `terraform plan` | Review the changed tag |
| Restore or accept | `terraform apply` or `terraform apply -refresh-only` | Follow Section 10 |
| Import A | `terraform import aws_subnet.imported subnet-EXAMPLE` | Replace the sample ID |
| Import B | Optional `terraform plan -generate-config-out=generated.tf`, then `terraform apply` | Follow Section 12 instead of A |
| Verify import | `terraform state show aws_subnet.imported` then `terraform plan` | Same subnet ID, no changes |
| Rename | `terraform apply` with the moved block | Address change only |
| Clean up | `terraform destroy` | Three lab objects only |

<a name="p17"></a>

## 17. Production practices and documentation

- Commit Terraform code, the sanitized examples and `.terraform.lock.hcl`. Keep state, plans, private backups and real deployment identifiers outside Git.
- The project ignores its local `backend.tf` because it contains the chosen bucket name. Section 8 contains the full backend block. A new working copy for an existing deployment must restore the correct backend configuration **before** initialization.
- Keep one managed address per cloud object. Coordinate imports and renames with other operators.
- Use S3 version history for recovery and Terraform locking for concurrent operations. Each solves a different problem.

### Git exclusions

A `.gitignore` file tells Git which untracked files to skip. For example, the entries below exclude local state and saved plans. They do not remove files already committed. Create this file in the project folder before the first commit.

### .gitignore

```gitignore
**/.terraform/
*.tfstate
*.tfstate.*
*.tflock
*.tfplan
tfplan
*.tfvars*
crash*.log
.env
*.pem
backend.tf
imports.tf
generated.tf*
```

### Official documentation

| Topic | Documentation |
|---|---|
| S3 Console | [Create a bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html) · [Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/versioning-workflows.html) · [Retrieve older versions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/RetrievingObjectVersions.html) |
| VPC Console | [Create a subnet](https://docs.aws.amazon.com/vpc/latest/userguide/create-subnets.html) |
| State storage | [S3 backend and IAM](https://developer.hashicorp.com/terraform/language/backend/s3) · [Migration](https://developer.hashicorp.com/terraform/cli/commands/init) · [Locking](https://developer.hashicorp.com/terraform/language/state/locking) |
| Adoption | [CLI import](https://developer.hashicorp.com/terraform/cli/import/usage) · [Configuration generation](https://developer.hashicorp.com/terraform/language/import/generating-configuration) · [Subnet import ID](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/resources/subnet#import) |
| Maintenance | [Refresh-only planning](https://developer.hashicorp.com/terraform/cli/commands/plan) · [Moved blocks](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring) · [State recovery](https://developer.hashicorp.com/terraform/cli/state/recover) |

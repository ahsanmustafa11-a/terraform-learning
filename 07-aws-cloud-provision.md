# Phase 07 — Deploy an AWS web server with Terraform

Terraform creates a VPC, launches an Amazon Linux EC2 instance and gives it permission to read one page from a private S3 bucket. Nginx serves the page to your browser. You can verify each step in the AWS Console.

## Contents

| No. | Topic |
|---|---|
| 01 | [What happens when you open the website?](#p1) |
| 02 | [Account, cost and state checks](#p2) |
| 03 | [Create the project in your editor](#p3) |
| 04 | [Public and isolated subnets](#p4) |
| 05 | [Internet gateway and routing](#p5) |
| 06 | [Security group and browser access](#p6) |
| 07 | [Private S3 application storage](#p7) |
| 08 | [IAM role and instance profile](#p8) |
| 09 | [EC2, User Data and Nginx](#p9) |
| 10 | [Deploy and verify through the AWS Console](#p10) |
| 11 | [Modify the page and troubleshoot](#p11) |
| 12 | [Load balancing and scaling](#p12) |
| 13 | [AWS database and container services](#p13) |
| 14 | [Cleanup and essential commands](#p14) |
| 15 | [Official documentation](#p15) |

<a name="p1"></a>

## 01. What happens when you open the website?

There are two separate connections. Your browser requests a page from EC2. During first boot, EC2 downloads the page from S3 using its own identity. Once the page is on disk, Nginx serves the local copy.

```mermaid
flowchart TD
  B["Your browser"] -->|"HTTP from your IPv4 only"| G["Internet gateway"]
  G --> E["EC2 in the public subnet"]
  R["IAM role via instance profile"] -->|"Temporary credentials"| E
  E -->|"HTTPS during startup"| S["Private S3 object · index.html"]
  E --> N["Nginx serves the downloaded file"]
  P["Isolated subnet"] -.->|"Reserved for a later workload"| F["No internet route"]
```

| Component | Meaning | Example in this project |
|---|---|---|
| VPC | An AWS network with its own address range | `10.70.0.0/16` |
| Subnet | A part of a VPC within one Availability Zone | Web servers use `10.70.1.0/24` |
| EC2 | A virtual server | One `t3.micro` instance |
| AMI | The operating system image used to launch EC2 | Amazon Linux 2023 x86-64 |
| EBS | Disk storage attached to an instance | Encrypted 8 GiB root volume |
| S3 | Object storage | A private file called `index.html` |
| IAM role | Permissions an AWS service can assume temporarily | Read the one HTML object |
| Security group | Stateful network rules attached to a resource | Your IPv4 can reach TCP 80 |
| User Data | Startup instructions supplied when EC2 launches | Install Nginx and download the page |

**Scope** — This is a short-lived, single-server lab. HTTP carries a demonstration page with no secrets. A production public website typically uses HTTPS, multiple application instances and a load balancer. None of those additional services are created here.

<a name="p2"></a>

## 02. Account, cost and state checks

1. In **AWS Console → account menu**, confirm the sandbox account. Select **US East (N. Virginia)**. In **Billing and Cost Management → Budgets**, check the alert and email destination. A budget alert does not enforce a spending cap.
2. **Costs begin after deployment.** EC2, EBS, a public IPv4 address, S3 storage and requests can incur charges. Credits and Free Tier eligibility vary. The public IPv4 price alone is $0.005 per hour at the standard rate. Check [VPC pricing](https://aws.amazon.com/vpc/pricing/), [EC2 pricing](https://aws.amazon.com/ec2/pricing/on-demand/) and [EBS pricing](https://aws.amazon.com/ebs/pricing/). Destroy the lab after verification. Stopping EC2 leaves storage behind.
3. Open **S3 → General purpose buckets**. Choose the existing Phase 05 state bucket. Check its region, **Properties → Bucket Versioning** and **Permissions → Block public access**. Keep the bucket private and versioning enabled.
4. Under **Objects**, check the full path `dev/phase-07/terraform.tfstate`. Enable **Show versions** to check for an earlier deployment. A fresh lab requires an unused key. If the key already holds state, identify its deployment before proceeding.
5. Use a fresh `phase-07` folder. In your editor, select **Terminal → New Terminal**. Compare this account number with the AWS Console account number.

```bash
aws sts get-caller-identity --profile devops-lab --query Account --output text
```

Stop if the accounts differ. The local profile needs permission to manage this lab's network, EC2, S3 and IAM resources, pass the specific EC2 role, read the public AMI parameter and use the new state key and its lock. Never give the web server access to the state bucket.

**State key example** — `dev/phase-07/terraform.tfstate` and `phase-07/dev/terraform.tfstate` are different S3 objects. Initialization can succeed with either path. Success alone does not prove you opened the intended state. Use the first path throughout this lab. The S3 backend creates that path automatically.

<a name="p3"></a>

## 03. Create the project in your editor

Use **File → Open Folder** to open `phase-07`. Create the folders and files below through the editor. Copy each code block into its named file. Run Terraform from `phase-07` only.

| Folder | Files |
|---|---|
| `phase-07/` | `.gitignore`, `versions.tf`, `providers.tf`, `backend.tf`, `main.tf` |
| `phase-07/` | `security.tf`, `storage.tf`, `index.html`, `iam.tf`, `compute.tf`, `outputs.tf` |
| `phase-07/modules/network/` | `versions.tf`, `main.tf`, `outputs.tf` |

```bash
mkdir -p ~/terraform-learning/phase-07/modules/network

cd ~/terraform-learning/phase-07

touch .gitignore versions.tf providers.tf backend.tf main.tf \
security.tf storage.tf index.html iam.tf compute.tf outputs.tf

touch modules/network/{versions.tf,main.tf,outputs.tf}

tree -a
```

Two local edits are required before deploying. Enter your existing state bucket name in `backend.tf` and your browser's public IPv4 address in `security.tf`. The lab uses the `devops-lab` profile, Terraform 1.10 or newer and AWS provider 5.x.

### .gitignore

```gitignore
**/.terraform/
*.tfstate
*.tfstate.*
*.tfplan
tfplan
*.tfvars*
backend.tf
security.tf
*.pem
.env
crash*.log
```

The two customized files contain your bucket name and public IP. For GitHub, keep sanitized copies as `backend.tf.example` and `security.tf.example` using the placeholders below. Keep the generated `.terraform.lock.hcl` in Git.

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

Replace the bucket placeholder with the bucket name alone, without `s3://`.

```hcl
terraform {
  backend "s3" {
    bucket       = "REPLACE-WITH-YOUR-STATE-BUCKET"
    key          = "dev/phase-07/terraform.tfstate"
    region       = "us-east-1"
    profile      = "devops-lab"
    encrypt      = true
    use_lockfile = true
  }
}
```

### main.tf

The root calls a local module, as in Phase 06. One input supplies the network range. The child returns the IDs the server needs.

```hcl
module "network" {
  source = "./modules/network"
  cidr   = "10.70.0.0/16"
}
```

<a name="p4"></a>

## 04. Public and isolated subnets

A **public subnet** has a route to an internet gateway. An EC2 instance also needs a public IPv4 address for direct IPv4 internet access. A **private subnet** has no direct route to an internet gateway. This lab's second subnet is isolated because it has no internet egress route either.

| Subnet | CIDR | Route beyond the VPC | Use |
|---|---|---|---|
| `phase07-public` | `10.70.1.0/24` | Internet gateway | EC2 web server |
| `phase07-isolated` | `10.70.2.0/24` | None | Empty, for comparison |

The module uses the first two available standard AZs. It assumes a /16 VPC range and two available AZs. It is a new configuration, separate from the Phase 06 state.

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

### modules/network/main.tf — first part

```hcl
variable "cidr" {
  type = string
}

data "aws_availability_zones" "available" {
  state = "available"

  filter {
    name   = "zone-type"
    values = ["availability-zone"]
  }
}

resource "aws_vpc" "main" {
  cidr_block           = var.cidr
  enable_dns_support   = true
  enable_dns_hostnames = true
  tags                = { Name = "phase07-vpc" }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.cidr, 8, 1)
  availability_zone       = data.aws_availability_zones.available.names[0]
  map_public_ip_on_launch = false
  tags                    = { Name = "phase07-public" }
}

resource "aws_subnet" "isolated" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.cidr, 8, 2)
  availability_zone       = data.aws_availability_zones.available.names[1]
  map_public_ip_on_launch = false
  tags                    = { Name = "phase07-isolated" }
}
```

Automatic public IPv4 assignment is off for both subnets. Section 9 explicitly assigns a public address to the single web server.

<a name="p5"></a>

## 05. Internet gateway and routing

A **route table** decides where traffic goes. An **internet gateway** connects the VPC to the internet. The route `0.0.0.0/0` matches IPv4 destinations without a more specific route. This route controls traffic direction. The security group separately controls who can connect.

A **NAT gateway** could provide outbound access to instances in a private subnet. This lab leaves the second subnet isolated and avoids NAT gateway charges.

### modules/network/main.tf — append below the first part

```hcl
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "phase07-igw" }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = { Name = "phase07-public-rt" }
}

resource "aws_route_table_association" "web" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}
```

The isolated subnet keeps the new VPC's main route table with its local route.

### modules/network/outputs.tf

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}

output "public_subnet_id" {
  value      = aws_subnet.public.id
  depends_on = [aws_route_table_association.web]
}
```

The server needs working routing when it starts installing software. The output explicitly waits for the public route table association.

<a name="p6"></a>

## 06. Security group and browser access

A **security group** is a stateful firewall. An **inbound** rule accepts a new connection to the server. An **outbound** rule lets the server start a connection. Replies to permitted connections are automatically allowed.

| Direction | Port | Source or destination | Reason |
|---|---|---|---|
| Inbound | TCP 80 | Your public IPv4 address only | Open the page in your browser |
| Outbound | TCP 443 | IPv4 destinations | Download packages and the private S3 object |
| Inbound | TCP 22 | No rule | SSH is unnecessary for this lab |

Open [AWS Check IP](https://checkip.amazonaws.com/) in the browser you will use for testing. If it displays an IPv4 address, copy it and add `/32`. For example, the documentation address `203.0.113.24` becomes `203.0.113.24/32`. Replace the example with your own address below. If your browser is IPv6-only, use an IPv4-capable connection for this IPv4 lab. Leave HTTP restricted to your own address.

### security.tf

```hcl
resource "aws_security_group" "web" {
  name_prefix = "phase07-web-"
  description = "Browser access to the Phase 07 web server"
  vpc_id      = module.network.vpc_id
  tags        = { Name = "phase07-web-sg" }
}

resource "aws_vpc_security_group_ingress_rule" "browser" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "203.0.113.24/32"
  ip_protocol       = "tcp"
  from_port         = 80
  to_port           = 80
}

resource "aws_vpc_security_group_egress_rule" "https" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "tcp"
  from_port         = 443
  to_port           = 443
}
```

<a name="p7"></a>

## 07. Private S3 application storage

An **S3 object** is a file stored under a key. Here, `index.html` is the key. Terraform uploads the page to a new private application bucket. Keep this bucket separate from the existing Terraform state bucket.

### index.html

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Phase 07 | AWS</title>
  <style>
    body { margin: 12vh auto; max-width: 42rem; padding: 2rem;
           background: #10223c; color: #fff; font: 1.2rem system-ui; }
    small { color: #70e0c0; letter-spacing: .12em; }
  </style>
</head>
<body>
  <small>TERRAFORM / PHASE 07</small>
  <h1>My AWS web server is running</h1>
  <p>Nginx on EC2 downloaded this page from private S3.</p>
  <p>Release 1</p>
</body>
</html>
```

### storage.tf

```hcl
resource "aws_s3_bucket" "site" {
  bucket_prefix = "phase07-site-"
}

resource "aws_s3_bucket_public_access_block" "site" {
  bucket                  = aws_s3_bucket.site.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_object" "page" {
  bucket       = aws_s3_bucket.site.id
  key          = "index.html"
  source       = "${path.module}/index.html"
  source_hash  = filemd5("${path.module}/index.html")
  content_type = "text/html"

  depends_on = [aws_s3_bucket_public_access_block.site]
}
```

The generated bucket suffix avoids a hardcoded globally unique name. The file checksum lets Terraform detect content changes. The only uploaded object is the HTML page.

<a name="p8"></a>

## 08. IAM role and instance profile

An **IAM role** gives AWS services temporary credentials. A **trust policy** says who may assume the role. A **permissions policy** says what the role may do. An **instance profile** attaches the role to EC2.

| Question | Lab answer |
|---|---|
| Who assumes the role? | The EC2 service |
| What operation is permitted? | `s3:GetObject` |
| Which object? | Only the application bucket's `index.html` |
| Where are static access keys stored? | None are placed on the server or in User Data |

### iam.tf

```hcl
data "aws_iam_policy_document" "trust" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "web" {
  name_prefix        = "phase07-web-"
  assume_role_policy = data.aws_iam_policy_document.trust.json
}

data "aws_iam_policy_document" "read_page" {
  statement {
    actions   = ["s3:GetObject"]
    resources = [aws_s3_object.page.arn]
  }
}

resource "aws_iam_role_policy" "read_page" {
  name   = "read-one-page"
  role   = aws_iam_role.web.id
  policy = data.aws_iam_policy_document.read_page.json
}

resource "aws_iam_instance_profile" "web" {
  name_prefix = "phase07-web-"
  role        = aws_iam_role.web.name
}
```

Terraform builds the policy documents from HCL. No policy text needs to be pasted into the IAM console.

<a name="p9"></a>

## 09. EC2, User Data and Nginx

An **AMI** supplies the operating system. The public Systems Manager parameter resolves the current Amazon Linux 2023 image in the provider region. **Cloud-init** runs the User Data shell script as root on first boot. The commands inside that script run on EC2 automatically.

An **SSH key pair** provides interactive login when configured with a matching network rule. This project uses browser and console verification, so it creates no key pair and opens no SSH port.

### compute.tf

```hcl
data "aws_ssm_parameter" "al2023" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}

resource "aws_instance" "web" {
  ami                         = data.aws_ssm_parameter.al2023.value
  instance_type               = "t3.micro"
  subnet_id                   = module.network.public_subnet_id
  associate_public_ip_address = true
  vpc_security_group_ids      = [aws_security_group.web.id]
  iam_instance_profile        = aws_iam_instance_profile.web.name

  metadata_options {
    http_tokens = "required"
  }

  root_block_device {
    volume_type           = "gp3"
    volume_size           = 8
    encrypted             = true
    delete_on_termination = true
  }

  user_data_replace_on_change = true

  user_data = <<-BOOT
    #!/bin/bash
    set -eu
    # Page revision: ${aws_s3_object.page.source_hash}
    dnf install -y nginx
    for attempt in 1 2 3 4 5 6; do
      if aws s3api get-object --region us-east-1 --bucket ${aws_s3_bucket.site.id} --key index.html /tmp/phase07.html >/dev/null; then
        install -m 0644 /tmp/phase07.html /usr/share/nginx/html/index.html
        systemctl enable --now nginx
        echo "Phase 07 page installed" > /dev/console
        exit 0
      fi
      sleep 10
    done
    echo "Phase 07 S3 download failed" > /dev/console
    exit 1
  BOOT

  depends_on = [
    aws_iam_role_policy.read_page,
    aws_vpc_security_group_egress_rule.https
  ]

  tags = { Name = "phase07-web" }
}
```

### outputs.tf

```hcl
output "website_url" {
  value = "http://${aws_instance.web.public_ip}"
}

output "site_bucket" {
  value = aws_s3_bucket.site.id
}

output "vpc_id" {
  value = module.network.vpc_id
}
```

**Why the revision comment matters** — The server downloads the file only at startup. Including the file checksum in User Data makes a page edit change that script. With `user_data_replace_on_change = true`, Terraform then replaces this disposable server. A fresh AMI release may also trigger replacement on a later plan.

<a name="p10"></a>

## 10. Deploy and verify through the AWS Console

Choose one path. With either path, use the root folder, confirm both placeholders were replaced and verify the sandbox identity first.

**Review only** — To study the deployment without creating the workload, run the following commands and stop at the plan. Terraform reads AWS data sources and uses the existing S3 backend. S3 request charges can still apply.

```bash
terraform init
terraform validate
terraform plan
```

**Live deployment** — If you already initialized and validated, run only the final command.

```bash
terraform init
terraform validate
terraform apply
```

For a new empty key, expect **16 additions**. The count includes 6 network resources, 3 security resources, 3 S3 resources, 3 IAM resources and 1 instance. Data source reads are separate. Review the actual plan for account, source IP, instance type and any unrelated changes before approving.

| AWS Console location | What to verify |
|---|---|
| VPC → Your VPCs → `phase07-vpc` → Resource map | One VPC, two subnets, an internet gateway and route tables |
| VPC → Subnets → `phase07-public` → Route table | `0.0.0.0/0` points to an internet gateway |
| VPC → Subnets → `phase07-isolated` → Route table | Local routing only |
| EC2 → Instances → `phase07-web` | Running, status checks passed and a public IPv4 address assigned |
| EC2 → instance → Security | TCP 80 from your IPv4 /32 and an IAM role attached |
| IAM → Roles → the role linked from EC2 | `read-one-page` allows reading the application object |
| S3 → bucket starting `phase07-site-` → Objects | `index.html` exists and public access remains blocked |
| S3 → state bucket → dev → phase-07 | The separate Phase 07 state object exists |

**Browser test** — Allow a few minutes for first boot. Open the exact `http://` URL displayed by Terraform. If your browser upgrades to HTTPS automatically, use HTTP for this sandbox address only. The expected page shows **My AWS web server is running** and **Release 1**. The default Nginx page does not confirm that the S3 download succeeded.

<a name="p11"></a>

## 11. Modify the page and troubleshoot

**Optional replacement exercise** — Edit `index.html` and change `Release 1` to `Release 2`. Run `terraform apply` and read the proposed actions. Expect the S3 object to update and the EC2 instance to be replaced. No network replacement should be necessary. Approve only if a short interruption and a new public IP are acceptable. Open the new output URL after startup. Verify **Release 2**.

| Symptom | First check | Resolution |
|---|---|---|
| Backend access denied | Bucket name, profile and state prefix | Confirm access to the new key and lock object. Phase 05 permissions may cover only its old prefix. |
| IAM role cannot be passed | Deployment identity | Confirm `iam:PassRole` for the specific EC2 role. |
| No public IPv4 | EC2 → instance → Networking | Confirm the public subnet and instance address setting. |
| Browser timeout | Browser IP, security group and route table | Check your IP again after a VPN or network change. Update the /32 in code and review the apply. |
| Connection refused | EC2 → instance → Actions → Monitor and troubleshoot → Get system log | Wait for startup. Look for cloud-init messages and the Phase 07 success or failure line. |
| S3 download failed | Instance role, object key and HTTPS egress | Verify the exact object and role policy. Allow for IAM propagation. |
| Old page after S3 update | EC2 instance ID and URL | Confirm replacement completed and use the current IP. |

If the first boot failed, correct the underlying configuration first. A reboot normally does not rerun User Data. For this disposable server only, `terraform apply -replace=aws_instance.web` requests a fresh instance. Inspect the replacement plan and use its new URL. If an apply was only partly successful, inspect the console and plan before retrying or cleaning up.

<a name="p12"></a>

## 12. Load balancing and scaling

These concepts explain how the lab would change for a public application. No additional deployment is required.

| AWS service | Purpose | Example |
|---|---|---|
| Application Load Balancer | Routes HTTP or HTTPS to healthy targets | Send requests to servers in two AZs |
| Target group | Defines backends and health checks | Check the web server's health path |
| Auto Scaling group | Maintains desired capacity | Replace failed instances and scale with demand |
| Launch template | Stores reusable EC2 launch settings | AMI, instance type, role and startup instructions |
| AWS Certificate Manager | Manages TLS certificates | Enable HTTPS on the load balancer |

A production design can put the load balancer in two public subnets and the web servers in private subnets. Permit web traffic to the servers from the load balancer security group. Private instances still need a planned path to installation packages and S3. The current isolated subnet has no such path.

<a name="p13"></a>

## 13. AWS database and container services

| Service | Definition | When it fits |
|---|---|---|
| RDS | Managed relational database service | An application needs persistent SQL data, backups and maintenance |
| ECR | Private container image registry | A CI pipeline publishes a versioned image |
| ECS | AWS container orchestration | Run a web service as tasks without managing Kubernetes |
| EKS | Managed Kubernetes service | Deploy applications using Kubernetes APIs, Helm or Argo CD |

The HTML page in this lab needs no database or container platform. These services are design examples only.

<a name="p14"></a>

## 14. Cleanup and essential commands

If you stopped at a plan and never created resources, skip destruction. For a live deployment, keep the files, credentials and backend available until cleanup completes.

```bash
terraform destroy
```

Review the listed objects before entering `yes`. A fully deployed lab normally lists 16 managed objects. Confirm the application bucket is listed and the original state bucket is absent. A partial deployment may list fewer. If the application bucket contains additional objects, identify their owner before removing anything. The configuration deliberately leaves forced bucket deletion disabled.

1. **EC2 → Instances** — Check `phase07-web` is terminated. Under **Volumes**, verify its root disk was removed.
2. **VPC → Your VPCs** — Confirm the lab VPC has disappeared.
3. **S3 → General purpose buckets** — Confirm the application bucket was deleted and the original state bucket remains.
4. **IAM → Roles** — Confirm the generated Phase 07 role was removed.

| Task | Essential command |
|---|---|
| Prepare the provider, local module and backend | `terraform init` |
| Check configuration | `terraform validate` |
| Preview only | `terraform plan` |
| Review and deploy | `terraform apply` |
| Recover a forgotten URL | `terraform output -raw website_url` |
| Remove the lab workload | `terraform destroy` |

<a name="p15"></a>

## 15. Official documentation

| Topic | Reference |
|---|---|
| Terraform | [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3) · [AWS provider](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs) |
| Networking | [Internet gateways](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html) · [Route tables](https://docs.aws.amazon.com/vpc/latest/userguide/route-table-options.html) |
| EC2 | [AMI parameters](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/finding-an-ami-parameter-store.html) · [User Data](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) · [Instance arguments](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/resources/instance) |
| Identity and storage | [EC2 roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2.html) · [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| Security | [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) · [Ingress rule](https://registry.terraform.io/providers/hashicorp/aws/5.92.0/docs/resources/vpc_security_group_ingress_rule) |

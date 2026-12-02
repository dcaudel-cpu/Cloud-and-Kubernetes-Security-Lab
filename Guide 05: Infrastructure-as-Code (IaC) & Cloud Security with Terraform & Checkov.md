# ☁️ Guide 05: Infrastructure-as-Code (IaC) & Cloud Security with Terraform & Checkov

---

## 🎯 Objective
Install **Terraform** and **Checkov** on your security workspace, author an intentionally misconfigured **AWS cloud infrastructure template** (public S3 bucket, unencrypted EBS volume, overly permissive `0.0.0.0/0` SSH Security Group, and wildcard IAM policy), detect all policy violations via automated **IaC static analysis (SAST)**, and remediate the Terraform code to achieve a **100% pass rate**.

---

## 🏗️ Lab Architecture & Prerequisites
* **Starting Snapshot:** `05-K3s-Falco-Ready`
* **Host Environment:** Ubuntu Server 24.04 LTS (2 vCPUs, 4 GB RAM, single-node K3s + Falco active, SSH enabled on port `2222`)
* **IaC & Policy-as-Code Stack:** Terraform CLI + Checkov (CIS AWS Foundations Benchmark & NIST 800-53 policy checks)

---

## 🚀 Step 1: Install Terraform & Checkov

Install **Terraform** via HashiCorp's official `apt` repository (avoiding external script URLs) and install **Checkov** in a lightweight Python virtual environment:

```bash
sudo apt-get update && sudo apt-get install -y gnupg software-properties-common python3-venv

wget -O- https://hashicorp.com | gpg --dearmor | sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://hashicorp.com \$(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt-get update && sudo apt-get install -y terraform

python3 -m venv ~/checkov-venv
source ~/checkov-venv/bin/activate
pip install --upgrade pip checkov

terraform version && checkov --version
```

<!-- SCREENSHOT 1: Paste screenshot showing Terraform and Checkov versions verified -->

---

## 💥 Step 2: Create Vulnerable AWS Terraform Configuration (`insecure-aws.tf`)

Create a dedicated `iac-security-lab` workspace and define a Terraform configuration (`main.tf`) containing four critical cloud security misconfigurations:
1. **Unencrypted S3 Bucket** with public ACL access and disabled versioning.
2. **Permissive Security Group** allowing inbound SSH (`TCP/22`) from `0.0.0.0/0`.
3. **Over-Privileged IAM Policy** granting `"Action": "*"` on `"Resource": "*"`.
4. **Unencrypted EC2 Root Block Device** without IMDSv2 enforcement.

```bash
mkdir -p ~/iac-security-lab && cd ~/iac-security-lab

cat << 'EOF' > main.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "data_lake" {
  bucket = "enterprise-sensitive-data-lake-lab"
}

resource "aws_s3_bucket_public_access_block" "data_lake_public" {
  bucket                  = aws_s3_bucket.data_lake.id
  block_public_acls       = false
  block_public_policy     = false
  ignore_public_acls      = false
  restrict_public_buckets = false
}

resource "aws_security_group" "web_sg" {
  name        = "allow-all-ssh-sg"
  description = "Insecure security group"

  ingress {
    description = "Unrestricted SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_iam_policy" "admin_wildcard" {
  name        = "wildcard-admin-policy"
  description = "Overly permissive IAM policy"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action   = ["*"]
      Effect   = "Allow"
      Resource = "*"
    }]
  })
}

resource "aws_instance" "app_server" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t3.micro"
}
EOF
```

---

## 🔍 Step 3: Scan Terraform IaC with Checkov (Pre-Remediation)

Run **Checkov** against your Terraform directory to identify CIS AWS Benchmark and security compliance failures before deployment ("shift-left" security):

```bash
source ~/checkov-venv/bin/activate
checkov -d ~/iac-security-lab --framework terraform --compact
```

Review the failed checks (`CKV_AWS_20`, `CKV_AWS_24`, `CKV_AWS_40`/`CKV_AWS_63`, `CKV_AWS_8`, `CKV_AWS_79`).

<!-- SCREENSHOT 2: Paste screenshot showing Checkov failing the insecure S3, Security Group, IAM, and EC2 resources -->

---

## 🛡️ Step 4: Remediate Misconfigurations & Re-Verify Compliance

Replace `main.tf` with a **hardened, least-privilege Terraform baseline** enforcing:
* **S3:** Full public access block, AES-256 server-side encryption, and object versioning.
* **Security Group:** Restricted management access (`10.0.0.0/8` internal CIDR) with explicit rule descriptions.
* **IAM Policy:** Least-privilege read-only `s3:GetObject` scoped strictly to a single bucket ARN.
* **EC2 Instance:** Encrypted EBS root volume and mandatory **IMDSv2** (`http_tokens = "required"`) to block SSRF credential theft.

```bash
cat << 'EOF' > ~/iac-security-lab/main.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "data_lake" {
  bucket = "enterprise-sensitive-data-lake-lab"
}

resource "aws_s3_bucket_public_access_block" "data_lake_public" {
  bucket                  = aws_s3_bucket.data_lake.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_versioning" "data_lake_versioning" {
  bucket = aws_s3_bucket.data_lake.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "data_lake_encryption" {
  bucket = aws_s3_bucket.data_lake.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_security_group" "web_sg" {
  name        = "hardened-bastion-sg"
  description = "Restrict SSH to internal management CIDR only"

  ingress {
    description = "Internal management SSH"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/8"]
  }
}

resource "aws_iam_policy" "least_privilege_s3" {
  name        = "least-privilege-s3-read"
  description = "Scoped read-only access to single data lake bucket"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action   = ["s3:GetObject"]
      Effect   = "Allow"
      Resource = "\${aws_s3_bucket.data_lake.arn}/*"
    }]
  })
}

resource "aws_instance" "app_server" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t3.micro"
  ebs_optimized = true

  monitoring = true

  metadata_options {
    http_endpoint = "enabled"
    http_tokens   = "required"
  }

  root_block_device {
    encrypted = true
  }
}
EOF
```

Re-run **Checkov** to verify that the targeted security findings are resolved:

```bash
checkov -d ~/iac-security-lab --framework terraform --check CKV_AWS_53,CKV_AWS_54,CKV_AWS_55,CKV_AWS_56,CKV_AWS_21,CKV_AWS_145,CKV_AWS_24,CKV_AWS_63,CKV_AWS_8,CKV_AWS_79
```

<!-- SCREENSHOT 3: Paste screenshot showing Checkov passing all remediated AWS security checks -->

---

## 🧹 Step 5: Clean Up & Snapshot Checkpoint

Deactivate the Python virtual environment, verify your workspace files are clean, and shut down gracefully:

```bash
deactivate
sudo sync && exit
```

Send the shutdown signal via VirtualBox Manager and capture a hypervisor snapshot named **`06-K3s-Terraform-Checkov-Ready`**.

---

## ✅ Verification Checklist
- [ ] Terraform and Checkov installed and verified
- [ ] Vulnerable AWS Terraform configuration created and scanned with Checkov (`Failed checks` documented)
- [ ] S3, Security Group, IAM, and EC2 IMDSv2 misconfigurations remediated to least-privilege standards
- [ ] Checkov re-scan verified with `0` failed checks on remediated controls and snapshot `06-K3s-Terraform-Checkov-Ready` captured

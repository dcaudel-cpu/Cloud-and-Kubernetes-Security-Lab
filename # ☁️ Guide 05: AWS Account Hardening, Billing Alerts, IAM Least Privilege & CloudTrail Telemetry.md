# ☁️ Guide 05: AWS Account Hardening, Billing Alerts, IAM Least Privilege & CloudTrail Telemetry

---

## 🎯 Objective
Harden a fresh **AWS Free Tier** account from day one by enforcing **Root MFA**, configuring a **$5 AWS Budgets zero-spend/threshold billing alert** as a hard cost guardrail, replacing root usage with a **least-privilege IAM Admin/Security group**, and enabling **AWS CloudTrail** management event logging for centralized audit telemetry.

---

## 🏗️ Lab Architecture & Prerequisites
* **Cloud Platform:** AWS Free Tier Account (Root + IAM Identity)
* **Cost Guardrail:** AWS Budgets threshold alert capped at **$5.00 USD** ($0–$5 lab budget)
* **Local CLI Workspace (Optional):** Ubuntu Server 24.04 LTS (`05-K3s-Falco-Ready` snapshot) with AWS CLI v2 configured for terminal verification

---

## 🔐 Step 1: Secure the Root Account & Enable MFA

Log into the **AWS Management Console** as the Root user, open **IAM → Security recommendations**, and lock down root access:
1. **Enable Root MFA:** Register a virtual authenticator app (Google Authenticator / Authy) on the Root account (`Add MFA` → `Authenticator app`).
2. **Verify Zero Root Access Keys:** Confirm under **My Security Credentials → Access keys** that `0` active root access keys exist.

<!-- SCREENSHOT 1: Paste screenshot showing IAM Dashboard with Root MFA enabled and zero root access keys -->

---

## 💵 Step 2: Configure a $5 AWS Budgets Cost Guardrail

Before deploying any cloud services, configure a mandatory billing alert to prevent accidental charges:
1. Open **AWS Billing and Cost Management → Budgets → Create budget**.
2. Select **Customize (advanced) → Cost budget**, set the monthly budgeted amount to **`$5.00`**, and configure email notifications at **50% ($2.50)**, **80% ($4.00)**, and **100% ($5.00)** of forecasted or actual spend.
3. Under **Billing preferences**, enable **Receive AWS Free Tier alerts** and **Receive CloudWatch billing alerts**.

<!-- SCREENSHOT 2: Paste screenshot showing the $5.00 AWS Budget guardrail active -->

---

## 🛡️ Step 3: Enforce IAM Least Privilege (Users, Groups & Custom Policy)

Eliminate daily Root logins by creating a dedicated IAM group (`Security-Engineers`), an IAM user (`sec-engineer`), and a **scoped least-privilege IAM policy** (granting CloudTrail and IAM read-only audit permissions without full `*:*` wildcard access):

1. Navigate to **IAM → Policies → Create policy → JSON** and paste:
   ```json
   {
       "Version": "2012-10-17",
       "Statement": [
           {
               "Sid": "SecurityAuditLeastPrivilege",
               "Effect": "Allow",
               "Action": [
                   "cloudtrail:DescribeTrails",
                   "cloudtrail:GetTrailStatus",
                   "cloudtrail:LookupEvents",
                   "iam:GetAccountSummary",
                   "iam:ListUsers",
                   "iam:ListGroups",
                   "budgets:ViewBudget"
               ],
               "Resource": "*"
           }
       ]
   }
   ```
2. Save the policy as **`SecurityAudit-LeastPrivilege`**.
3. Create an IAM Group named **`Security-Engineers`**, attach **`SecurityAudit-LeastPrivilege`**, create user **`sec-engineer`** with console access + MFA enabled, and sign in via the **IAM sign-in alias URL**.

<!-- SCREENSHOT 3: Paste screenshot showing the IAM user, Security-Engineers group, and custom least-privilege policy -->

---

## 📡 Step 4: Enable AWS CloudTrail Management Telemetry

Enable **AWS CloudTrail** so every API call across your AWS account (logins, IAM changes, S3/EC2 actions) is recorded for threat detection in Guide 06:
1. Open **CloudTrail → Trails → Create trail**.
2. Name the trail **`aws-security-lab-trail`**, select **Create new S3 bucket** (keep **SSE-S3 encryption** and **Log file validation** enabled), and select **Management events** (**Read** and **Write** API activity).
3. Open **CloudTrail → Event history** and verify live API events (`ConsoleLogin`, `CreateTrail`, `CreatePolicy`) are populating.

<!-- SCREENSHOT 4: Paste screenshot showing CloudTrail Event history logging management API calls -->

---

## ✅ Verification Checklist
- [ ] Root MFA enabled and zero root access keys verified
- [ ] $5.00 AWS Budgets threshold alert and Free Tier billing notifications active
- [ ] Custom least-privilege IAM policy, `Security-Engineers` group, and MFA-enabled IAM user configured
- [ ] AWS CloudTrail multi-region management trail active with log file validation and Event History verified


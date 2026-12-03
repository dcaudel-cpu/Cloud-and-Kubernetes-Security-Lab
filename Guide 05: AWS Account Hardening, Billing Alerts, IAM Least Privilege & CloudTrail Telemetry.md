# ☁️ Guide 05: AWS Account Hardening, Billing Guardrails, IAM Least Privilege & CloudTrail Telemetry

---

## 🎯 Objective
Harden a fresh **AWS Free Plan** workspace from day one by enforcing **account-level spend caps and a $5.00 AWS Budgets threshold alert**, replacing long-lived static IAM user credentials with an **ephemeral least-privilege IAM Role (`SecurityAudit-Role`)**, and enabling **AWS CloudTrail** multi-region management event logging with SHA-256 log file validation for centralized audit telemetry.

---

## 🏗️ Lab Architecture & Prerequisites
* **Cloud Platform:** AWS Free Plan Workspace (`$120.00` Free Tier credit cap, `$0` billing safeguard)
* **Cost Guardrail:** AWS Budgets monthly threshold alert capped at **`$5.00 USD`** (`Lab-5-Dollar-Guardrail`)
* **Identity Architecture:** Role-based access control (`SecurityAudit-Role`, 1-hour max session duration) paired with custom least-privilege policy (`SecurityAudit-LeastPrivilege`) — eliminating long-lived static IAM user access keys
* **Audit Telemetry:** Multi-region AWS CloudTrail (`aws-security-lab-trail`) writing encrypted (SSE-S3) and digest-validated logs to S3

---

## 🔐 Step 1: Verify Free Plan Spend Cap & Account Security Baseline

Confirm the AWS workspace is locked to the **Free Plan** (preventing unintended charges beyond promotional credits) and verify identity protection settings:
1. Open the top-right workspace menu and select **Billing** to verify **Current plan: `Free`** (*No charges while on the free plan*) and confirm active credit coverage.
2. Open **Profile** from the workspace menu (or **IAM → Root access management**) to verify multi-factor authentication (MFA) and confirm zero static root access keys exist.

<img width="947" height="202" alt="image" src="https://github.com/user-attachments/assets/bb45ff4c-c2bd-415f-829d-0e44eb8d2cfc" />


---

## 💵 Step 2: Configure a $5.00 AWS Budgets Cost Guardrail

Before deploying any cloud detection or red-team infrastructure, configure a mandatory billing threshold alert to monitor gross usage:
1. Open **Billing and Cost Management → Budgets → Create budget**.
2. Select **Customize (advanced) → Cost budget**, name the budget **`Lab-5-Dollar-Guardrail`**, set the recurring monthly budgeted amount to **`$5.00`**, and configure email notifications at **50% (`$2.50` Actual)**, **80% (`$4.00` Actual)**, and **100% (`$5.00` Forecasted)**.
3. Verify the budget shows green **`OK`** status under **Budgets → Overview**.

<img width="1289" height="595" alt="image" src="https://github.com/user-attachments/assets/70355b1f-6cf9-48e3-8081-6d912bc17a71" />

---

## 🛡️ Step 3: Enforce IAM Least Privilege via Ephemeral IAM Roles

Rather than provisioning long-lived static IAM user credentials, enforce modern AWS least privilege using a **scoped customer-managed IAM policy** attached to an **ephemeral IAM Role** (`1 hour` maximum session duration):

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
3. Navigate to **IAM → Roles → Create role**, select **AWS account** as the trusted entity, attach **`SecurityAudit-LeastPrivilege`**, and save the role as **`SecurityAudit-Role`** (`1 hour` max session duration).
   > **Separation of Duties Design Note:** `SecurityAudit-Role` is intentionally restricted to read-only SOC/audit telemetry. In Guide 06, a separate scoped lab operator role/policy will be provisioned for deploying AWS GuardDuty and running simulated attack scenarios so audit identities remain isolated from administrative actions.

<img width="1297" height="1067" alt="image" src="https://github.com/user-attachments/assets/1fbad597-f23d-45b4-a45e-f8e3ea8e4c67" />

---

## 📡 Step 4: Enable AWS CloudTrail Management Telemetry

Enable **AWS CloudTrail** so management API calls across the account are recorded with tamper-evident log validation for threat detection in Guide 06:
1. Open **CloudTrail → Trails → Create trail**.
2. Name the trail **`aws-security-lab-trail`**, select **Create new S3 bucket** (keep default **SSE-S3 encryption** and enable **Log file validation** for SHA-256 digest integrity; leave CloudWatch Logs and custom KMS unchecked).
3. Under **Choose log events**, select **Management events** (**Read** and **Write** API activity) only.
   > **Free Tier Cost Guardrail:** AWS includes **one free management trail** per account/region. Leave **Data events**, **Insights events**, and **Network activity events** unchecked to prevent per-event billing charges.
4. Open **CloudTrail → Event history** and verify live management API events are populating.

<img width="1349" height="680" alt="image" src="https://github.com/user-attachments/assets/c1b45b00-7bea-4d59-a37c-ec61f90cf58a" />

---

## ✅ Verification Checklist
- [x] Free Plan spend cap (`$0` surprise-bill protection) and `$100.00` credit baseline verified
- [x] `$5.00` AWS Budgets threshold alert (`Lab-5-Dollar-Guardrail`) active with `OK` status
- [x] Custom least-privilege policy (`SecurityAudit-LeastPrivilege`) and ephemeral IAM Role (`SecurityAudit-Role`) configured
- [x] AWS CloudTrail (`aws-security-lab-trail`) active with SSE-S3 encryption, SHA-256 log file validation, and Event History verified



# 🚨 Guide 06: AWS Threat Detection with GuardDuty & CloudTrail Attack Investigation

---

## 🎯 Objective
Deploy **AWS GuardDuty** for managed cloud threat detection, generate **MITRE ATT&CK-mapped threat findings** (both GuardDuty sample findings and live simulated reconnaissance/privilege-escalation API activity via **AWS CloudShell**), investigate the resulting telemetry in **AWS CloudTrail**, and cleanly decommission paid detection services to preserve the **`$0–$5` lab budget**.

---

## 🏗️ Lab Architecture & Prerequisites
* **Cloud Platform:** AWS Free Plan Workspace (`$120.00` credit cap, `$5.00` Budget Guardrail active)
* **Prerequisite Baseline:** Guide 05 completed (`aws-security-lab-trail` active, `SecurityAudit-Role` configured)
* **Detection Engine:** Amazon GuardDuty (**30-Day Free Trial** — foundational CloudTrail management event & DNS log monitoring)
* **Execution Environment:** Browser-based **AWS CloudShell** (eliminates long-lived local IAM access keys while testing live AWS CLI reconnaissance/audit commands)

---

## 🛡️ Step 1: Enable Amazon GuardDuty (30-Day Free Trial)

Activate **Amazon GuardDuty** in your active lab region (`us-east-2` / Ohio) to continuously analyze CloudTrail management events, VPC Flow Logs, and DNS query logs for anomalous behavior:

1. Open the AWS Console search bar, type **`GuardDuty`**, and select **GuardDuty**.
2. Confirm your region in the top-right bar matches your CloudTrail region (`US East (Ohio)`).
3. Click **Get started** → **Enable GuardDuty** to initiate the **30-Day Free Trial** (`$0.00` during trial window).
4. Navigate to **Settings** in the left sidebar and confirm **GuardDuty status: `Enabled`** alongside the active free trial usage estimator.

<!-- SCREENSHOT 1: Paste screenshot showing Amazon GuardDuty enabled with 30-Day Free Trial active -->

---

## 🧪 Step 2: Generate MITRE ATT&CK Threat Findings (Sample Detections)

Generate GuardDuty's built-in threat scenarios to validate alerting across **IAM credential compromise**, **EC2 crypto-mining**, and **S3 data exfiltration** vectors without deploying costly EC2 instances:

1. In the left GuardDuty sidebar, click **Settings**.
2. Scroll down to **Sample findings** and click **Generate sample findings**.
3. Open **Findings** in the left sidebar and inspect the generated high- and medium-severity alerts (e.g., `UnauthorizedAccess:IAMUser/MaliciousIPCaller.Custom`, `CryptoCurrency:EC2/BitcoinTool.B!DNS`, and `Exfiltration:S3/MaliciousIPCaller`).
4. Click a **High-severity** finding to review the **Overview**, **Resource affected**, **Actor / IP reputation**, and **Action** details in the right-hand inspection pane.

<!-- SCREENSHOT 2: Paste screenshot showing GuardDuty Findings dashboard with High/Medium severity alerts and detail pane -->

---

## ⚔️ Step 3: Simulate Live Cloud Reconnaissance & Policy Tampering via CloudShell

Use **AWS CloudShell** (an ephemeral, browser-based shell authenticated to your current session) to simulate common cloud post-exploitation discovery and IAM privilege-escalation attempts, generating real telemetry in CloudTrail:

1. Click the **CloudShell** terminal icon (`>_`) in the top navigation bar of the AWS Console and wait ~30 seconds for the environment to initialize.
2. **Simulate Cloud Discovery & Enumeration (`T1580` / `T1087.004`):**
   ```bash
   aws sts get-caller-identity
   aws iam list-roles --query 'Roles[*].RoleName'
   aws iam list-policies --scope Local
   aws s3 ls
   aws cloudtrail describe-trails
   ```
3. **Simulate Unauthorized Privilege Escalation Attempt (`T1098.001` — GuardDuty Defense Evasion / Tampering Indicator):**
   Attempt to attach `AdministratorAccess` to `SecurityAudit-Role` (or run a dry-run IAM simulation) to generate high-signal write/tampering telemetry:
   ```bash
   aws iam attach-role-policy \
     --role-name SecurityAudit-Role \
     --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
   ```
4. **Immediately Remediate (Restore Least Privilege):**
   ```bash
   aws iam detach-role-policy \
     --role-name SecurityAudit-Role \
     --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
   ```

<!-- SCREENSHOT 3: Paste screenshot showing AWS CloudShell executing discovery and simulated IAM policy escalation/remediation -->

---

## 🔎 Step 4: Investigate Telemetry in AWS CloudTrail Event History

Pivot from detection to SOC investigation by tracing the exact API calls executed during Step 3 inside **CloudTrail**:

1. Open **CloudTrail → Event history** (ensure region is set to **`US East (N. Virginia)`** for global IAM events, or **`US East (Ohio)`** for S3/CloudTrail events).
2. Filter **Lookup attributes** by **Event name** and search for **`AttachRolePolicy`** and **`DetachRolePolicy`**.
3. Click the **`AttachRolePolicy`** event record to inspect the raw JSON **Event record**, identifying:
   * `eventSource`: `://amazonaws.com`
   * `eventName`: `AttachRolePolicy`
   * `sourceIPAddress`: `AWS CloudShell` / session IP
   * `requestParameters`: `roleName: "SecurityAudit-Role"`, `policyArn: "arn:aws:iam::aws:policy/AdministratorAccess"`

<!-- SCREENSHOT 4: Paste screenshot showing CloudTrail Event record JSON detailing the AttachRolePolicy escalation event -->

---

## 🧹 Step 5: Cost Hygiene & Teardown (Protect Free Tier Credits)

To ensure zero ongoing charges after the 30-day trial window expires, suspend or disable GuardDuty once screenshots and verification are complete:

1. Return to **GuardDuty → Settings**.
2. Scroll to **Suspend or disable GuardDuty**:
   * Select **Disable GuardDuty** (deletes GuardDuty metadata and stops all future telemetry ingestion at **`$0.00`** cost).
3. Open **Billing and Cost Management → Budgets** and confirm **`Lab-5-Dollar-Guardrail`** remains **`OK`** (`$0.00` spend).

<!-- SCREENSHOT 5: Paste screenshot showing GuardDuty disabled and $5.00 Budget guardrail intact at $0.00 spend -->

---

## ✅ Verification Checklist
- [ ] Amazon GuardDuty enabled via 30-Day Free Trial in `us-east-2`
- [ ] Sample MITRE ATT&CK threat findings generated and triaged in GuardDuty console
- [ ] Live cloud enumeration and simulated `AttachRolePolicy` escalation + remediation executed in AWS CloudShell
- [ ] `AttachRolePolicy` JSON event record investigated and verified in CloudTrail Event History
- [ ] GuardDuty disabled post-lab and `$5.00` budget guardrail verified at `$0.00` spend

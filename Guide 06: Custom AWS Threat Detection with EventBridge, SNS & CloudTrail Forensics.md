# 🚨 Guide 06: Custom AWS Threat Detection with EventBridge, SNS & CloudTrail Forensics

---

## 🎯 Objective
Engineer a real-time, serverless cloud threat detection pipeline on an **AWS Free Plan** workspace using **Amazon EventBridge** and **Amazon SNS** to detect **MITRE ATT&CK IAM privilege escalation (`T1098.001`)** in real time, simulate cloud reconnaissance and policy tampering via **AWS CloudShell**, investigate the resulting raw JSON telemetry in **AWS CloudTrail**, and clean up lab resources to preserve the **`$0–$5` budget**.

---

## 🏗️ Lab Architecture & Prerequisites
* **Cloud Platform:** AWS Free Plan Workspace (`$120.00` credit cap, `$5.00` Budget Guardrail active)
* **Prerequisite Baseline:** Guide 05 completed (`aws-security-lab-trail` active, `SecurityAudit-Role` configured)
* **Detection & Alerting Stack:** Amazon EventBridge (custom CloudTrail API event pattern rule in `us-east-1`) → Amazon SNS (`AWS-IAM-Security-Alerts` email notifications)
* **Execution Environment:** Browser-based **AWS CloudShell** (eliminates long-lived local IAM access keys while executing live AWS CLI reconnaissance and escalation tests)

---

## 🔔 Step 1: Configure Amazon SNS Security Alerting (`us-east-1`)

Provision an **Amazon SNS** topic in **`US East (N. Virginia)` (`us-east-1`)**—the global AWS control-plane region where all IAM CloudTrail events are emitted—to deliver real-time security alerts:

1. Switch the AWS Console region selector (top-right bar) to **`US East (N. Virginia)` (`us-east-1`)**.
2. Open **Simple Notification Service (SNS) → Topics → Create topic**.
3. Select **Standard**, name the topic **`AWS-IAM-Security-Alerts`**, and click **Create topic**.
4. Click **Create subscription**, choose **Protocol: `Email`**, enter your alert email address, and click **Create subscription**.
5. Open your inbox, click **Confirm subscription** in the *AWS Notification* email, and verify the subscription status displays **`Confirmed`** in the SNS console.

<img width="619" height="350" alt="image" src="https://github.com/user-attachments/assets/27e91316-03f0-46d8-a1b8-88c22c8339ef" />

---

## 🛡️ Step 2: Build an EventBridge IAM Privilege Escalation Detection Rule

Author a custom **Amazon EventBridge** detection rule mapped to **MITRE ATT&CK `T1098.001` (Account Manipulation: Additional Cloud Credentials / Permissions)** that triggers whenever an IAM policy is attached or modified across the account:

1. Stay in **`US East (N. Virginia)` (`us-east-1`)** and open **Amazon EventBridge → Rules → Create rule**.
2. Name the rule **`Detect-IAM-Privilege-Escalation`**, keep **Event bus: `default`**, select **Rule with an event pattern**, and click **Next**.
3. Under **Event pattern**, select **Custom pattern (JSON editor)** and paste:
   ```json
   {
     "source": ["aws.iam"],
     "detail-type": ["AWS API Call via CloudTrail"],
     "detail": {
       "eventSource": ["://amazonaws.com"],
       "eventName": [
         "AttachRolePolicy",
         "PutRolePolicy",
         "AttachUserPolicy",
         "PutUserPolicy",
         "CreatePolicyVersion"
       ]
     }
   }
   ```
4. Click **Next**, select **Target 1: `AWS service` → `SNS topic`**, choose **`AWS-IAM-Security-Alerts`**, and click **Next → Next → Create rule**.

<img width="1268" height="964" alt="image" src="https://github.com/user-attachments/assets/2c85cfc3-4e4f-4422-9c89-3352bed4408e" />


---

## ⚔️ Step 3: Simulate Cloud Discovery & IAM Escalation via CloudShell

Use **AWS CloudShell** (an ephemeral, browser-based shell authenticated to your active session) to execute cloud discovery (`T1580`) and simulate unauthorized privilege escalation (`T1098.001`) against `SecurityAudit-Role`:

1. Click the **CloudShell** icon (`>_`) in the top-right navigation bar of the AWS Console.
2. **Simulate Cloud Discovery & Enumeration (`T1580`):**
   ```bash
   aws sts get-caller-identity
   aws iam list-roles --query 'Roles[*].RoleName'
   aws iam list-policies --scope Local
   aws s3 ls
   aws cloudtrail describe-trails --region us-east-2
   ```
3. **Simulate Privilege Escalation (`T1098.001` — Attaching `AdministratorAccess` to `SecurityAudit-Role`):**
   ```bash
   aws iam attach-role-policy \
     --role-name SecurityAudit-Role \
     --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
   ```
4. **Verify Real-Time Alert Delivery:** Check your email inbox for the automated **AWS Notification** JSON alert triggered by EventBridge within seconds of the `AttachRolePolicy` API call.
5. **Immediately Remediate (Restore Least Privilege):**
   ```bash
   aws iam detach-role-policy \
     --role-name SecurityAudit-Role \
     --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
   ```

<!-- SCREENSHOT 3: Paste screenshot showing AWS CloudShell commands and/or the real-time SNS security alert email triggered by AttachRolePolicy -->

---

## 🔎 Step 4: Investigate Telemetry in AWS CloudTrail Event History

Pivot from automated alerting to SOC forensic investigation by inspecting the raw CloudTrail event record in **`US East (N. Virginia)` (`us-east-1`)**:

1. Open **CloudTrail → Event history** (confirm region is **`US East (N. Virginia)`**).
2. Filter **Lookup attributes** by **Event name** and search for **`AttachRolePolicy`**.
3. Click the **`AttachRolePolicy`** event entry to inspect the full JSON **Event record**, verifying:
   * `eventSource`: `://amazonaws.com`
   * `eventName`: `AttachRolePolicy`
   * `awsRegion`: `us-east-1`
   * `requestParameters`: `roleName: "SecurityAudit-Role"`, `policyArn: "arn:aws:iam::aws:policy/AdministratorAccess"`

<!-- SCREENSHOT 4: Paste screenshot showing CloudTrail Event record JSON detailing the AttachRolePolicy escalation event -->

---

## 🧹 Step 5: Cost Hygiene & Budget Verification

Confirm all detection rules remain safely within the `$0.00` Free Tier thresholds (EventBridge custom rules on AWS management events are free, and SNS email notifications include 1,000 free deliveries/month):

1. Open **Billing and Cost Management → Budgets** and confirm **`Lab-5-Dollar-Guardrail`** remains **`OK`** at **`$0.00`** spend.
2. *(Optional)* Keep `Detect-IAM-Privilege-Escalation` enabled as a live defensive guardrail for your lab environment, or disable it under **EventBridge → Rules** if desired.

---

## ✅ Verification Checklist
- [ ] Amazon SNS topic `AWS-IAM-Security-Alerts` created in `us-east-1` with email subscription `Confirmed`
- [ ] Custom EventBridge rule `Detect-IAM-Privilege-Escalation` configured for IAM policy attachment/modification events
- [ ] Live cloud enumeration and simulated `AttachRolePolicy` escalation + remediation executed in AWS CloudShell
- [ ] Real-time SNS alert email received and `AttachRolePolicy` JSON record verified in CloudTrail Event History
- [ ] `$5.00` AWS Budget guardrail verified at `$0.00` spend


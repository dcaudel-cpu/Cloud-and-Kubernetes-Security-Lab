# 🚨 Guide 06: Custom AWS Threat Detection with EventBridge, SNS & CloudTrail Forensics

---

## 🎯 Objective
Engineer a real-time, serverless cloud threat detection pipeline on an **AWS Free Plan** workspace using **Amazon EventBridge** and **Amazon SNS** to detect **MITRE ATT&CK IAM privilege escalation (`T1098.001`)** and **S3/CloudTrail security tampering (`T1562.008`)** in real time, simulate live reconnaissance and bucket security tampering via **AWS CloudShell**, investigate the resulting telemetry in **AWS CloudTrail**, and maintain the **`$0–$5` lab budget**.

---

## 🏗️ Lab Architecture & Prerequisites
* **Cloud Platform:** AWS Free Plan Workspace (`$120.00` credit cap, `$5.00` Budget Guardrail active in `us-east-2` / Ohio)
* **Prerequisite Baseline:** Guide 05 completed (`aws-security-lab-trail` active, `SecurityAudit-Role` configured)
* **Detection & Alerting Stack:** Amazon EventBridge (`Detect-Security-Policy-Tampering` rule matching CloudTrail API calls) → Amazon SNS (`AWS-IAM-Security-Alerts` email notifications)
* **Execution Environment:** Browser-based **AWS CloudShell** (eliminates long-lived local IAM access keys while executing live AWS CLI reconnaissance and security tampering simulations)

---

## 🔔 Step 1: Configure Amazon SNS Security Alerting (`us-east-2`)

Provision an **Amazon SNS** topic in the active project region (**`US East (Ohio)` / `us-east-2`**) to deliver real-time security notifications when critical cloud control-plane API calls occur:

1. Open **Simple Notification Service (SNS) → Topics → Create topic**.
2. Select **Standard**, name the topic **`AWS-IAM-Security-Alerts`**, and click **Create topic**.
3. Click **Create subscription**, choose **Protocol: `Email`**, enter your alert email address, and click **Create subscription**.
4. Open your inbox, click **Confirm subscription** in the *AWS Notification* email, and verify the subscription status displays **`Confirmed`** in the SNS console.

<img width="619" height="350" alt="image" src="https://github.com/user-attachments/assets/27e91316-03f0-46d8-a1b8-88c22c8339ef" />

---

## 🛡️ Step 2: Build an EventBridge Security Policy Tampering Detection Rule

Author a custom **Amazon EventBridge** detection rule mapped to **MITRE ATT&CK `T1098.001` (Account Manipulation)** and **`T1562.008` (Impair Defenses: Disable or Modify Cloud Logs / Security Controls)** that fires whenever IAM policies, S3 public-access blocks, or CloudTrail logging configurations are modified:

1. Open **Amazon EventBridge → Event buses → `default` → Create rule**.
2. Name the rule **`Detect-Security-Policy-Tampering`**, select **Rule with an event pattern**, and paste the following custom JSON pattern:
   ```json
   {
     "source": ["aws.iam", "aws.s3", "aws.cloudtrail"],
     "detail-type": ["AWS API Call via CloudTrail"],
     "detail": {
       "eventName": [
         "AttachRolePolicy",
         "PutRolePolicy",
         "DeleteBucketPublicAccessBlock",
         "PutBucketPolicy",
         "StopLogging"
       ]
     }
   }
   ```
3. Under **Targets**, attach **`AWS service` → `SNS topic` → `AWS-IAM-Security-Alerts`**, verify rule status is **`Enabled`**, and save.

<img width="1268" height="964" alt="image" src="https://github.com/user-attachments/assets/2c85cfc3-4e4f-4422-9c89-3352bed4408e" />

---

## ⚔️ Step 3: Simulate Cloud Discovery & Security Control Tampering via CloudShell

Use **AWS CloudShell** (an ephemeral, browser-based shell authenticated to your active session) to simulate cloud discovery (`T1580`), IAM policy escalation/remediation (`T1098.001`), and S3 Public Access Block removal (`T1562.008`):

1. Click the **CloudShell** icon (`>_`) in the AWS Console navigation bar.
2. **Simulate Cloud Discovery & IAM Policy Escalation/Remediation:**
   ```bash
   aws sts get-caller-identity
   aws iam list-roles --query 'Roles[*].RoleName'
   aws iam attach-role-policy --role-name SecurityAudit-Role --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
   aws iam detach-role-policy --role-name SecurityAudit-Role --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
   ```
3. **Simulate S3 Public Access Block Tampering (`DeleteBucketPublicAccessBlock`) & Immediate Cleanup:**
   ```bash
   BUCKET="caudel-sec-test-\$RANDOM"
   aws s3api create-bucket --bucket \$BUCKET --region us-east-2 --create-bucket-configuration LocationConstraint=us-east-2
   aws s3api delete-public-access-block --bucket \$BUCKET --region us-east-2
   aws s3api delete-bucket --bucket \$BUCKET --region us-east-2
   ```
4. **Verify Real-Time Alert Delivery:** Inspect the automated **AWS Notification** JSON alert delivered to your inbox within seconds, confirming `eventName: "DeleteBucketPublicAccessBlock"`, `eventSource: "://amazonaws.com"`, `awsRegion: "us-east-2"`, and `CloudShell` userAgent metadata.

<img width="1187" height="780" alt="image" src="https://github.com/user-attachments/assets/d5e51289-ee4f-4528-a179-f1de656a4dcd" />

---

## 🔎 Step 4: Investigate Telemetry in AWS CloudTrail Event History

Pivot from automated alerting to SOC forensic investigation inside **AWS CloudTrail**:

1. Open **CloudTrail → Event history** (`US East (Ohio)`).
2. Filter **Lookup attributes** by **Event name** and search for **`DeleteBucketPublicAccessBlock`**.
3. Verify the logged event timestamp, source (`://amazonaws.com`), and acting identity match the real-time EventBridge alert payload.

<img width="1392" height="504" alt="image" src="https://github.com/user-attachments/assets/da999535-a5fc-4b58-9c8f-c1fd1db56185" />

---

## 🧹 Step 5: Cost Hygiene & Budget Verification

Confirm all temporary S3 test buckets were deleted during Step 3 and verify the detection pipeline remains safely within the `$0.00` Free Tier thresholds:

1. Open **Billing and Cost Management → Budgets** and confirm **`Lab-5-Dollar-Guardrail`** remains **`OK`** at **`$0.00`** spend.
2. Leave `Detect-Security-Policy-Tampering` enabled as a zero-cost active defensive guardrail for the lab environment.

---

## ✅ Verification Checklist
- [x] Amazon SNS topic `AWS-IAM-Security-Alerts` created in `us-east-2` with email subscription `Confirmed`
- [x] Custom EventBridge rule `Detect-Security-Policy-Tampering` enabled for IAM, S3, and CloudTrail tamper events
- [x] Live cloud discovery, IAM role policy attach/detach, and S3 `DeleteBucketPublicAccessBlock` simulation + cleanup executed in AWS CloudShell
- [x] Real-time SNS JSON alert received and verified against CloudTrail Event History (`DeleteBucketPublicAccessBlock`)
- [x] Temporary S3 bucket deleted and `$5.00` AWS Budget guardrail verified at `$0.00` spend

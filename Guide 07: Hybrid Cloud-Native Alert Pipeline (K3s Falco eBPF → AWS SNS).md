# 🔗 Guide 07: Hybrid Cloud-Native Alert Pipeline (K3s Falco eBPF → AWS SNS)

---

## 🎯 Objective
Physically unify **Phase 1 (Local K3s Runtime Security)** and **Phase 2 (AWS Cloud Detection Pipeline)** into a single **Hybrid Cloud-Native Detection & Response (CNDR)** architecture by forwarding real-time **Falco eBPF** container runtime alerts from the Ubuntu K3s cluster directly to **Amazon SNS (`AWS-IAM-Security-Alerts`)** using **ephemeral 1-hour AWS STS credentials**—eliminating long-lived static keys while keeping total cost at **`$0.00`**.

---

## 🏗️ Hybrid Pipeline Architecture & Prerequisites

```text
┌─────────────────────────────────────┐      ┌─────────────────────────────────────┐
│   ON-PREM / LOCAL K3S CLUSTER       │      │        AWS CLOUD CONTROL PLANE      │
│   Ubuntu Server 24.04 LTS           │      │        Region: us-east-2 (Ohio)     │
│                                     │      │                                     │
│  [Rogue Pod /bin/sh or /etc/shadow] │      │  [IAM Role: Falco-SNS-Publisher]    │
│                 │                   │      │   └─ Scoped sns:Publish Policy      │
│                 ▼                   │      │                 ▲                   │
│  [Falco modern_ebpf DaemonSet]      │      │                 │ (1-Hr STS Token)  │
│                 │                   │      │                 ▼                   │
│                 ▼                   │      │  [Amazon SNS Topic]                 │
│  [Falco-to-SNS Forwarder Script] ───┼─────►│   AWS-IAM-Security-Alerts           │
└─────────────────────────────────────┘      └─────────────────┬───────────────────┘
                                                               │
                                                               ▼
                                             [Unified SOC Email Alert Inbox]
                                             (K8s Runtime + AWS Control Plane)
```

* **Local Environment:** Ubuntu Server 24.04 LTS (`05-K3s-Falco-Ready` snapshot) with K3s, Falco (`modern_ebpf`), and AWS CLI v2
* **AWS Environment:** AWS Free Plan Workspace (`us-east-2` / Ohio) with `AWS-IAM-Security-Alerts` SNS topic active (from Guide 06)
* **Authentication Model:** Least-privilege IAM Role (`Falco-SNS-Publisher`) accessed via temporary **1-hour AWS STS session credentials** (zero long-lived access keys stored on disk)

---

## 🔐 Step 1: Provision a Scoped IAM Publisher Role on AWS

Create a strictly scoped IAM Role that permits **only** `sns:Publish` to your `AWS-IAM-Security-Alerts` topic:

1. Open **IAM → Policies → Create policy → JSON** and paste (replacing `<ACCOUNT_ID>` with your 12-digit AWS Account ID):
   ```json
   {
       "Version": "2012-10-17",
       "Statement": [
           {
               "Sid": "AllowFalcoPublishToSecurityAlerts",
               "Effect": "Allow",
               "Action": "sns:Publish",
               "Resource": "arn:aws:sns:us-east-2:<ACCOUNT_ID>:AWS-IAM-Security-Alerts"
           }
       ]
   }
   ```
2. Save the policy as **`Falco-SNS-PublishOnly`**.
3. Open **IAM → Roles → Create role**, select **AWS account** (this account) as the trusted entity, attach **`Falco-SNS-PublishOnly`**, and save the role as **`Falco-SNS-Publisher`** (`1 hour` max session duration).

<img width="1825" height="1123" alt="image" src="https://github.com/user-attachments/assets/3e27211f-07cb-455a-8472-08c2e1836fea" />


---

## 🎟️ Step 2: Generate Ephemeral 1-Hour AWS STS Credentials via CloudShell

Rather than storing static credentials on the local Ubuntu VM, generate temporary **1-hour STS session tokens** from **AWS CloudShell**:

1. Click the **CloudShell** icon (`>_`) in the AWS Console top bar.
2. Assume the `Falco-SNS-Publisher` role to generate temporary credentials (replace `<ACCOUNT_ID>` with your 12-digit AWS Account ID):
   ```bash
   aws sts assume-role \
     --role-arn arn:aws:iam::<ACCOUNT_ID>:role/Falco-SNS-Publisher \
     --role-session-name k3s-falco-bridge \
     --duration-seconds 3600
   ```
3. Copy the returned `AccessKeyId`, `SecretAccessKey`, and `SessionToken` values for use in Step 3.

<img width="2215" height="624" alt="image" src="https://github.com/user-attachments/assets/77f488c4-f1c4-4596-ab18-de2c165b1967" />


---

## 🌉 Step 3: Deploy the Falco-to-SNS Alert Forwarder on Ubuntu K3s

Boot your Ubuntu Server 24.04 LTS VM (`05-K3s-Falco-Ready`), install the AWS CLI if not already present, export your ephemeral STS session variables, and run the real-time Falco log forwarder:

1. **Install AWS CLI v2 (if not already installed):**
   ```bash
   sudo apt-get update && sudo apt-get install -y unzip curl
   curl "https://amazonaws.com" -o "awscliv2.zip"
   unzip -q awscliv2.zip && sudo ./aws/install
   rm -rf aws awscliv2.zip
   ```

2. **Export Ephemeral STS Credentials in Your Terminal Session:**
   ```bash
   export AWS_ACCESS_KEY_ID="<PASTE_ACCESS_KEY_ID>"
   export AWS_SECRET_ACCESS_KEY="<PASTE_SECRET_ACCESS_KEY>"
   export AWS_SESSION_TOKEN="<PASTE_SESSION_TOKEN>"
   export AWS_DEFAULT_REGION="us-east-2"
   export SNS_TOPIC_ARN="arn:aws:sns:us-east-2:<ACCOUNT_ID>:AWS-IAM-Security-Alerts"
   ```

3. **Create & Run the Real-Time Falco-to-SNS Forwarder (`falco-sns-bridge.sh`):**
   ```bash
   cat << 'EOF' > ~/falco-sns-bridge.sh
   #!/usr/bin/env bash
   echo "[*] Streaming Falco eBPF runtime alerts to AWS SNS (\$SNS_TOPIC_ARN)..."
   kubectl logs -n falco -l app.kubernetes.io/name=falco -f --tail=0 | while IFS= read -r line; do
     if echo "\$line" | grep -qE "Notice|Warning|Error|Critical"; then
       echo "[!] Alert detected — forwarding to AWS SNS: \$line"
       aws sns publish \
         --topic-arn "\$SNS_TOPIC_ARN" \
         --subject "🚨 [K3s Falco Runtime Alert] Container Threat Detected" \
         --message "Source: Ubuntu K3s Cluster (Falco eBPF)
   Timestamp: \$(date -u +"%Y-%m-%dT%H:%M:%SZ")
   Alert Details:
   \$line" > /dev/null
     fi
   done
   EOF
   chmod +x ~/falco-sns-bridge.sh
   ~/falco-sns-bridge.sh &
   ```

---

## 🚨 Step 4: Trigger a Cross-Environment Detection & Verify Unified Alerting

Simulate a container intrusion inside your local K3s cluster and verify that the alert routes end-to-end through **Falco eBPF → AWS SNS → Unified SOC Email Inbox**:

1. **Trigger a Live Container Intrusion in K3s:**
   ```bash
   kubectl create namespace hybrid-test
   kubectl run compromised-pod --image=alpine:latest -n hybrid-test -- sleep 3600
   kubectl wait --for=condition=Ready pod/compromised-pod -n hybrid-test --timeout=60s
   kubectl exec compromised-pod -n hybrid-test -- cat /etc/shadow
   ```
2. **Confirm Forwarder Output & Unified SOC Inbox:**
   * Verify the terminal prints `[!] Alert detected — forwarding to AWS SNS...`.
   * Open your email inbox and confirm the **AWS Notification** email (`🚨 [K3s Falco Runtime Alert] Container Threat Detected`) arrives alongside your AWS CloudTrail alerts from Guide 06.

<img width="1386" height="289" alt="image" src="https://github.com/user-attachments/assets/d2b26097-c506-465c-98bc-2b9d518cbd4c" />

---

## 🧹 Step 5: Environment Cleanup & Cost Verification

1. **Stop the Background Forwarder & Remove Test Namespace:**
   ```bash
   pkill -f falco-sns-bridge.sh
   kubectl delete namespace hybrid-test
   unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
   ```
2. **Verify Zero Cloud Cost:** Confirm `Lab-5-Dollar-Guardrail` in AWS Budgets remains at **`$0.00`** spend (SNS includes 1,000 free email publishes per month).

---

## ✅ Verification Checklist
- [ ] Scoped IAM Role `Falco-SNS-Publisher` created with `sns:Publish`-only permissions
- [ ] Ephemeral 1-hour AWS STS credentials generated via CloudShell (`aws sts assume-role`)
- [ ] Real-time Falco-to-SNS forwarder deployed on Ubuntu K3s host without static keys on disk
- [ ] Simulated `/etc/shadow` read inside K3s pod forwarded to AWS SNS and received in unified SOC inbox
- [ ] Test namespace and background script cleaned up with `$0.00` cloud spend verified

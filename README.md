# 🛡️ Cloud & Kubernetes Security Engineering Lab

`☸️ Kubernetes (K3s)` • `🦅 Falco eBPF` • `🔍 Trivy` • `☁️ AWS Cloud Security` • `🎯 MITRE ATT&CK`

A hands-on, end-to-end **Cloud & Kubernetes Security Engineering** portfolio built across three phases:
1. **Phase 1 — Local Kubernetes & Container Security (Guides 01–04):** Hardening a K3s cluster on Ubuntu Server 24.04 LTS, auditing images and workloads with **Trivy**, enforcing zero-trust **RBAC** and **NetworkPolicies**, and detecting container post-exploitation activity in real time using **Falco (`modern_ebpf`)**.
2. **Phase 2 — AWS Cloud Hardening & Serverless Threat Detection (Guides 05–06):** Securing an **AWS Free Plan** environment under a strict **`$0–$5` cost guardrail**, implementing ephemeral **least-privilege IAM Roles**, enabling SHA-256 validated **CloudTrail** telemetry, and engineering real-time **EventBridge → SNS** threat detections validated via **AWS CloudShell** simulations.
3. **Phase 3 — Hybrid Cloud-Native Detection & Response (Guide 07):** Physically unifying on-prem K3s runtime security and AWS cloud alerting by streaming real-time **Falco eBPF** container alerts to **Amazon SNS** using **ephemeral 1-hour AWS STS session tokens** with zero static keys stored on disk.

---

## 🏗️ Lab Architecture Overview

```text
┌────────────────────────────────────────────────────────────────────────────┐
│               PHASE 1: LOCAL KUBERNETES & CONTAINER SECURITY               │
│  Ubuntu Server 24.04 LTS (16 GB RAM Host | Hypervisor Snapshot Rollbacks)  │
│                                                                            │
│   [K3s Cluster] ──► [Trivy CLI] (Image CVE Scans & Pod Hardening Audits)   │
│         │                                                                  │
│         ├──► [Zero-Trust Controls] (Least-Privilege RBAC & NetworkPolicy)  │
│         └──► [Falco modern_ebpf] (Real-Time Syscall & Custom Recon Rules)  │
└─────────────────────────────────────┬──────────────────────────────────────┘
                                      │ (1-Hr Ephemeral AWS STS Token)
                                      ▼
┌────────────────────────────────────────────────────────────────────────────┐
│        PHASE 2 & 3: AWS CLOUD HARDENING & HYBRID DETECTION PIPELINE        │
│      AWS Free Plan (\$120 Credit Cap | \$5.00 AWS Budgets Threshold Guard) │
│                                                                            │
│   [IAM Roles] (SecurityAudit-Role & Falco-SNS-Publisher, 1-Hr Sessions)    │
│   [AWS CloudTrail] (Multi-Region Management Logs + SHA-256 Validation)     │
│         │                                                                  │
│         ├──► [Amazon EventBridge] (MITRE ATT&CK T1098.001 / T1562.008)     │
│         └──► [Falco-to-SNS Bridge] (Real-Time K3s Runtime Alerts)          │
│                                     │                                      │
│                                     ▼                                      │
│                    [Amazon SNS: AWS-IAM-Security-Alerts]                   │
│                                     │                                      │
│                                     ▼                                      │
│                    [Unified SOC Email Alert Inbox]                         │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 📚 Lab Guides & Walkthroughs

### Phase 1: Kubernetes & Container Runtime Security

| Guide | Focus Area | Key Technologies & Controls |
| :--- | :--- | :--- |
| **[Guide 01](/Guide%2001:%20Local%20Kubernetes%20Cluster%20Deployment%20(K3s)%20&%20%60kubectl%60%20Fundamentals.md)** | **K3s Cluster Baseline & Hypervisor Hygiene** | Ubuntu Server 24.04 LTS, K3s deployment, clean hypervisor snapshot management |
| **[Guide 02](Guide%2002:%20Container%20Image%20&%20Cluster%20Vulnerability%20Scanning%20with%20Trivy.md)** | **Container Vulnerability Scanning & Pod Hardening** | Aqua Trivy (`ctr` containerd integration), CVE remediation, `securityContext` hardening (`runAsNonRoot`, `readOnlyRootFilesystem`, dropped capabilities) |
| **[Guide 03](Guide%2003:%20Kubernetes%20RBAC,%20Pod%20Security%20Standards%20&%20Network%20Policies.md)** | **Kubernetes Zero-Trust Access & Microsegmentation** | Namespaced least-privilege `Role` / `RoleBinding`, default-deny ingress/egress `NetworkPolicy` enforcement |
| **[Guide 04](Guide%2004:%20Runtime%20Threat%20Detection%20with%20Falco.md)** | **eBPF Runtime Threat Detection & Custom Rules** | Falco (`modern_ebpf`), detecting container shell spawns, `/etc/shadow` reads, `apk` container drift, and custom network recon rules |

### Phase 2: AWS Cloud Security & Detection Engineering

| Guide | Focus Area | Key Technologies & Controls |
| :--- | :--- | :--- |
| **[Guide 05](Guide%2005:%20AWS%20Account%20Hardening,%20Billing%20Alerts,%20IAM%20Least%20Privilege%20&%20CloudTrail%20Telemetry.md)** | **AWS Account Hardening, FinOps Guardrails & Telemetry** | Free Plan spend cap, `\$5.00` AWS Budgets threshold alert (`Lab-5-Dollar-Guardrail`), ephemeral `SecurityAudit-Role` + custom least-privilege JSON policy, CloudTrail with SSE-S3 & SHA-256 log validation |
| **[Guide 06](Guide%2006:%20Custom%20AWS%20Threat%20Detection%20with%20EventBridge,%20SNS%20&%20CloudTrail%20Forensics.md)** | **Serverless Threat Detection & CloudTrail Forensics** | Custom EventBridge rule (`Detect-Security-Policy-Tampering`), Amazon SNS real-time alerting, AWS CloudShell attack simulation (`T1580`, `T1098.001`, `T1562.008`), CloudTrail JSON event investigation |

### Phase 3: Hybrid Cloud-Native Detection & Response (CNDR)

| Guide | Focus Area | Key Technologies & Controls |
| :--- | :--- | :--- |
| **[Guide 07](Guide%2007:%20Hybrid%20Cloud-Native%20Alert%20Pipeline%20(K3s%20Falco%20eBPF%20→%20AWS%20SNS).md)** | **Hybrid K3s-to-AWS Unified Alert Pipeline** | Ephemeral 1-hour AWS STS credentials (`aws sts assume-role`), scoped `Falco-SNS-Publisher` IAM Role (`sns:Publish`), real-time Falco eBPF → Amazon SNS log bridge |

---

## 🎯 Key Security Engineering Outcomes

* **Zero-Trust Identity & Ephemeral Access:** Eliminated static long-lived AWS IAM user credentials in favor of scoped IAM Roles (`1-hour` max session duration) and enforced strict separation of duties between read-only SOC audit identities (`SecurityAudit-Role`), scoped alert publishers (`Falco-SNS-Publisher`), and administrative actions.
* **Defense-in-Depth Hybrid Telemetry & Detection:** Unified detection coverage across both **on-prem container syscalls** (Falco eBPF monitoring `execve` and `/etc/shadow` file access inside K3s pods) and **cloud control-plane API activity** (EventBridge + CloudTrail alerting on IAM policy tampering and S3 `DeleteBucketPublicAccessBlock`) into a single SOC email alert pipeline.
* **MITRE ATT&CK Alignment:** Validated detections against real-world adversary techniques including Discovery (`T1580`), Account Manipulation (`T1098.001`), Credential Access (`T1003.008`), Container Administration Command (`T1609`), and Impair Defenses (`T1562.008`).
* **Cloud FinOps & Operational Discipline:** Maintained **`\$0.00` actual spend** across the entire cloud and hybrid phases through automated AWS Budgets alerts, Free Tier architectural scoping, and immediate post-simulation resource cleanup.

---

## 🛠️ Core Stack
* **Container & Orchestration:** K3s (Lightweight Kubernetes), containerd (`ctr`), Helm, kubectl
* **Container Security:** Aqua Security Trivy, CNCF Falco (`modern_ebpf`), Kubernetes RBAC & NetworkPolicies
* **Cloud & Detection Engineering:** AWS IAM, AWS STS, AWS CloudTrail, Amazon EventBridge, Amazon SNS, AWS CloudShell, AWS Budgets
* **Operating Systems & Automation:** Ubuntu Server 24.04 LTS, Bash, YAML, JSON

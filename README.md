# 🛡️ Cloud & Kubernetes Security Engineering Lab

<p align="left">
  <img src="https://shields.io" alt="Kubernetes" />
  <img src="https://shields.io" alt="Falco" />
  <img src="https://shields.io" alt="Trivy" />
  <img src="https://shields.io" alt="AWS" />
  <img src="https://shields.io" alt="MITRE ATT&CK" />
</p>

A hands-on, end-to-end **Cloud & Kubernetes Security Engineering** portfolio built across two phases:
1. **Phase 1 — Local Kubernetes & Container Security (Guides 01–04):** Hardening a K3s cluster on Ubuntu Server 24.04 LTS, auditing images and workloads with **Trivy**, enforcing zero-trust **RBAC** and **NetworkPolicies**, and detecting container post-exploitation activity in real time using **Falco (`modern_ebpf`)**.
2. **Phase 2 — AWS Cloud Hardening & Serverless Threat Detection (Guides 05–06):** Securing an **AWS Free Plan** environment under a strict **`$0–$5` cost guardrail**, implementing ephemeral **least-privilege IAM Roles**, enabling SHA-256 validated **CloudTrail** telemetry, and engineering real-time **EventBridge → SNS** threat detections validated via **AWS CloudShell** simulations.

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
└────────────────────────────────────────────────────────────────────────────┘
                                      │
                                      ▼
┌────────────────────────────────────────────────────────────────────────────┐
│             PHASE 2: AWS CLOUD HARDENING & DETECTION PIPELINE              │
│      AWS Free Plan (\$120 Credit Cap | \$5.00 AWS Budgets Threshold Guard) │
│                                                                            │
│   [IAM Role: SecurityAudit-Role] (Scoped Read-Only Policy, 1-Hr Session)   │
│   [AWS CloudTrail] (Multi-Region Management Logs + SHA-256 Validation)     │
│         │                                                                  │
│         ▼                                                                  │
│   [Amazon EventBridge] ──► Custom MITRE ATT&CK Rule (T1098.001 / T1562.008)│
│         │                                                                  │
│         ▼                                                                  │
│   [Amazon SNS] ──► Real-Time SOC Email Alerts + CloudTrail Forensics       │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 📚 Lab Guides & Walkthroughs

### Phase 1: Kubernetes & Container Runtime Security

| Guide | Focus Area | Key Technologies & Controls |
| :--- | :--- | :--- |
| **[Guide 01](./Guide-01-K3s-Lab-Baseline.md)** | **K3s Cluster Baseline & Hypervisor Hygiene** | Ubuntu Server 24.04 LTS, K3s deployment, clean hypervisor snapshot management |
| **[Guide 02](./Guide-02-Trivy-Scanning-Pod-Hardening.md)** | **Container Vulnerability Scanning & Pod Hardening** | Aqua Trivy (`ctr` containerd integration), CVE remediation, `securityContext` hardening (`runAsNonRoot`, `readOnlyRootFilesystem`, dropped capabilities) |
| **[Guide 03](./Guide-03-K8s-RBAC-NetworkPolicies.md)** | **Kubernetes Zero-Trust Access & Microsegmentation** | Namespaced least-privilege `Role` / `RoleBinding`, default-deny ingress/egress `NetworkPolicy` enforcement |
| **[Guide 04](./Guide-04-Falco-Runtime-Detection.md)** | **eBPF Runtime Threat Detection & Custom Rules** | Falco (`modern_ebpf`), detecting container shell spawns, `/etc/shadow` reads, `apk` container drift, and custom network recon rules |

### Phase 2: AWS Cloud Security & Detection Engineering

| Guide | Focus Area | Key Technologies & Controls |
| :--- | :--- | :--- |
| **[Guide 05](./Guide-05-AWS-Hardening-IAM-CloudTrail.md)** | **AWS Account Hardening, FinOps Guardrails & Telemetry** | Free Plan spend cap, `$5.00` AWS Budgets threshold alert (`Lab-5-Dollar-Guardrail`), ephemeral `SecurityAudit-Role` + custom least-privilege JSON policy, CloudTrail with SSE-S3 & SHA-256 log validation |
| **[Guide 06](./Guide-06-AWS-EventBridge-SNS-Detections.md)** | **Serverless Threat Detection & CloudTrail Forensics** | Custom EventBridge rule (`Detect-Security-Policy-Tampering`), Amazon SNS real-time alerting, AWS CloudShell attack simulation (`T1580`, `T1098.001`, `T1562.008`), CloudTrail JSON event investigation |

---

## 🎯 Key Security Engineering Outcomes

* **Zero-Trust Identity & Ephemeral Access:** Eliminated static long-lived AWS IAM user credentials in favor of scoped IAM Roles (`1-hour` max session duration) and enforced strict separation of duties between read-only SOC audit identities (`SecurityAudit-Role`) and administrative actions.
* **Defense-in-Depth Telemetry & Detection:** Built detection coverage spanning both **host/container syscalls** (Falco eBPF monitoring `execve` and file access inside K3s pods) and **cloud control-plane API activity** (EventBridge + CloudTrail alerting on IAM policy tampering and S3 `DeleteBucketPublicAccessBlock`).
* **MITRE ATT&CK Alignment:** Validated detections against real-world adversary techniques including Discovery (`T1580`), Account Manipulation (`T1098.001`), Container Administration Command (`T1609`), and Impair Defenses (`T1562.008`).
* **Cloud FinOps & Operational Discipline:** Maintained **`$0.00` actual spend** across the entire cloud phase through automated AWS Budgets alerts, Free Tier architectural scoping, and immediate post-simulation resource cleanup.

---

## 🛠️ Core Stack
* **Container & Orchestration:** K3s (Lightweight Kubernetes), containerd (`ctr`), Helm, kubectl
* **Container Security:** Aqua Security Trivy, CNCF Falco (`modern_ebpf`), Kubernetes RBAC & NetworkPolicies
* **Cloud & Detection Engineering:** AWS IAM, AWS CloudTrail, Amazon EventBridge, Amazon SNS, AWS CloudShell, AWS Budgets
* **Operating Systems & Automation:** Ubuntu Server 24.04 LTS, Bash, YAML, JSON

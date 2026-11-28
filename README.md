# ☁️ Cloud & Kubernetes Security Lab (In Progress)

A hands-on container, Kubernetes, and AWS cloud security detection engineering lab designed to build practical skills in cluster hardening, runtime threat detection, and cloud audit logging.

---

## 🗺 Planned Lab Roadmap

### Phase 1: Local Kubernetes & Container Security (`K3s` / `Minikube` — $0 Local)
- [ ] **Guide 01:** Local Kubernetes Cluster Deployment (`K3s` / `Minikube`) & `kubectl` Fundamentals
- [ ] **Guide 02:** Container Image Vulnerability Scanning (`Trivy`) & Dockerfile Hardening
- [ ] **Guide 03:** Kubernetes RBAC, Network Policies & Pod Security Standards
- [ ] **Guide 04:** Runtime Container Threat Detection with **Falco** (Shell spawns & sensitive file access)

### Phase 2: AWS Cloud Security & Detection Engineering (AWS Free Tier)
- [ ] **Guide 05:** AWS Account Hardening, Billing Alerts, IAM Least Privilege & **CloudTrail** Telemetry
- [ ] **Guide 06:** Cloud Attack Simulation (`Stratus Red Team` / `Pacu`) & Automated SIEM/GuardDuty Detections

---

## 📝 Scratchpad & Notes
* **Host Constraints:** 16 GB RAM workstation (allocate ~4 GB RAM / 2 vCPUs for lightweight Ubuntu K3s VM).
* **AWS Safety Guardrail:** Configure a $5 AWS Budgets zero-spend/threshold alert before deploying any cloud resources.

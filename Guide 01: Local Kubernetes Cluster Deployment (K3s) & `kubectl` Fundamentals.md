# Guide 01: Local Kubernetes Cluster Deployment (K3s) & `kubectl` Fundamentals

## Objective
Deploy a lightweight, single-node Kubernetes cluster using **K3s** on an Ubuntu VM tailored for a 16 GB RAM host workstation, verify control plane health, and establish baseline `kubectl` inspection workflows for security auditing.

---

## Lab Architecture & Resource Allocation
* **Guest OS:** Ubuntu Server 24.04 LTS (minimal install, OpenSSH enabled)
* **vCPUs:** 2
* **RAM:** 4,096 MB (4 GB)
* **Disk:** 30 GB (dynamically allocated)
* **Network Adapter:** NAT (with SSH port forwarding `Host 2222 -> Guest 22` or Bridged)

> **Why K3s over Minikube?** K3s runs as a single ~70 MB binary using `containerd` directly on the host OS without nested VM overhead, leaving ~2.5+ GB of free RAM for Falco eBPF probes and test workloads.

---

## Step 1: Prepare the Ubuntu Host

Update system packages, install prerequisite utilities, and ensure kernel headers are present (required later for Falco runtime monitoring in Guide 04):

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git jq apt-transport-https ca-certificates linux-headers-$(uname -r)
```

Disable swap (standard Kubernetes best practice):

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```

Take a hypervisor snapshot now named **`01-Ubuntu-Clean-Base`**.

---

## Step 2: Install K3s (Configured for Security Labs)

Install K3s using the official `get.k3s.io` script with `--write-kubeconfig-mode=644` and `--disable=traefik` to conserve RAM and reduce the cluster's attack surface:

```bash
curl -sfL https://k3s.io | INSTALL_K3S_EXEC="--disable=traefik --write-kubeconfig-mode=644" sh -
```

Configure your non-root user environment so `kubectl` works without `sudo`:

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
chmod 600 ~/.kube/config
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
source ~/.bashrc
```

---

## Step 3: Verify Cluster Health & Control Plane Components

Confirm the K3s systemd service is active and the single node reports `Ready`:

```bash
sudo systemctl status k3s --no-pager
kubectl get nodes -o wide
```

Inspect all default system pods running in the `kube-system` namespace:

```bash
kubectl get pods -n kube-system -o wide
```

Expected output includes:
* `coredns` (Cluster DNS)
* `local-path-provisioner` (Storage)
* `metrics-server` (Resource telemetry)

---

<img width="1639" height="403" alt="image" src="https://github.com/user-attachments/assets/0f77ae58-bb5c-45c6-9f46-2559a2fab59a" />


## Step 4: Security Baseline & `kubectl` Audit Fundamentals

Before deploying workloads, run essential `kubectl` inspection commands used during cluster security assessments.

### 1. Check Cluster Info & Kubernetes Version
```bash
kubectl cluster-info
kubectl version --short 2>/dev/null || kubectl version
```

### 2. Inspect Default Namespaces & Service Accounts
```bash
kubectl get namespaces
kubectl get serviceaccounts --all-namespaces
```

<img width="1640" height="1276" alt="image" src="https://github.com/user-attachments/assets/7599b558-8afb-46af-9c30-16ff7272bd54" />

### 3. Deploy a Smoke-Test Pod & Inspect Security Context
Deploy a temporary `nginx` pod to verify container runtime (`containerd`) scheduling and networking:

```bash
kubectl run smoke-test --image=nginx:alpine --restart=Never
kubectl get pod smoke-test -o wide
```

Inspect the live pod manifest to review default security attributes (`serviceAccountName`, `automountServiceAccountToken`, and `securityContext`):

```bash
kubectl get pod smoke-test -o yaml | grep -A 15 "spec:"

Execute an interactive command inside the container (we will build Falco alerts to detect this exact behavior in Guide 04):

```bash
kubectl exec -it smoke-test -- /bin/sh -c "id && uname -a"
```
<img width="1644" height="734" alt="image" src="https://github.com/user-attachments/assets/f71696bb-68f2-4d4f-98d4-75fff7c20148" />

Clean up the test pod:

```bash
kubectl delete pod smoke-test
```

---

## Step 5: Snapshot Checkpoint

Verify the cluster is clean (`kubectl get pods -A` shows only `kube-system` pods) and capture a hypervisor snapshot named **`02-K3s-Baseline-Ready`**:

```bash
kubectl get pods -A
```

<img width="1639" height="342" alt="image" src="https://github.com/user-attachments/assets/b877a810-59d6-4d72-86b7-496993d8767f" />


---

## Verification Checklist
- [x] Ubuntu VM running with 2 vCPUs / 4 GB RAM and updated kernel headers
- [x] `kubectl get nodes` shows `STATUS: Ready`
- [x] `kubectl` works without `sudo` via `~/.kube/config`
- [x] Test pod deployed, inspected, and cleanly removed
- [x] Snapshot `02-K3s-Baseline-Ready` captured

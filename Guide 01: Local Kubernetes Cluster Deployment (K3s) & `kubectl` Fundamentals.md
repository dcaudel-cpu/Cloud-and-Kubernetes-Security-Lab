# Guide 01: Local Kubernetes Cluster Deployment (K3s) & `kubectl` Fundamentals

## Objective
Deploy a lightweight, single-node Kubernetes cluster using **K3s** on an Ubuntu VM tailored for a 16 GB RAM host workstation, verify network policy enforcement, and establish baseline `kubectl` inspection workflows for security auditing.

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

Update the system packages, install prerequisite utilities, and ensure kernel headers are present (required later for Falco runtime monitoring in Guide 04).

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git jq apt-transport-https ca-certificates linux-headers-\$(uname -r)
```

Verify that swap is disabled or minimal (K3s handles swap gracefully, though standard Kubernetes best practice is to disable it):

```bash
sudo swapoff -a
sudo sed -i '/ swap / s/^.*\$/#\1/g' /etc/fstab
```

Take a hypervisor snapshot now named **`01-Ubuntu-Clean-Base`**.

---

## Step 2: Install K3s (Configured for Security Labs)

Install K3s with `--write-kubeconfig-mode 644` so your standard non-root user can run `kubectl` without `sudo`. We also disable `traefik` (optional ingress controller) to conserve RAM and reduce attack surface.

```bash
curl -sfL https://k3s.io | INSTALL_K3S_EXEC="--disable=traefik --write-kubeconfig-mode=644" sh -
```

Configure your user environment so `kubectl` automatically finds the K3s configuration file:

```bash
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(id -u):$(id -g) ~/.kube/config
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
source ~/.bashrc
```

---

## Step 3: Verify Cluster Health & Control Plane Components

Confirm the K3s systemd service is active and the single node reports `Ready`:

```bash
sudo systemctl status k3s --no-pager
sudo chown vboxuser:vboxuser /home/vboxuser/.kube/config
chmod 600 /home/vboxuser/.kube/config
kubectl get nodes -o wide

<img width="1658" height="563" alt="image" src="https://github.com/user-attachments/assets/b9acc450-75b6-4266-98a9-5d9f8960432e" />

```

Inspect all default system pods running in the `kube-system` namespace:

```bash
sudo kubectl get pods -n kube-system -o wide
---

Expected output includes:
* `coredns` (Cluster DNS)
* `local-path-provisioner` (Storage)
* `metrics-server` (Resource telemetry)

<img width="1651" height="1284" alt="image" src="https://github.com/user-attachments/assets/1f3f42b2-8928-4b2c-afbe-b4c26a69941a" />

---

## Step 4: Security Baseline & `kubectl` Audit Fundamentals

Before deploying workloads, practice essential `kubectl` inspection commands used during cluster security assessments.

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

### 3. Deploy a Smoke-Test Pod & Inspect Security Context
Deploy a temporary `nginx` pod to verify container runtime (`containerd`) scheduling and networking:

```bash
kubectl run smoke-test --image=nginx:alpine --restart=Never
kubectl get pod smoke-test -o wide
```

Inspect the live pod manifest to see default security attributes (such as `serviceAccountName`, `automountServiceAccountToken`, and `securityContext`):

```bash
kubectl get pod smoke-test -o yaml | grep -A 15 "spec:"
```

Execute an interactive command inside the container (we will build Falco alerts to detect this exact behavior in Guide 04):

```bash
kubectl exec -it smoke-test -- /bin/sh -c "id && uname -a"
```

Clean up the test pod:

```bash
kubectl delete pod smoke-test
```

---

## Step 5: Snapshot Checkpoint

Verify the cluster is clean (`kubectl get pods -A` shows only `kube-system` pods) and take a hypervisor snapshot named **`02-K3s-Baseline-Ready`**.

---

## Verification Checklist
- [ ] Ubuntu VM running with 2 vCPUs / 4 GB RAM and updated kernel headers
- [ ] `kubectl get nodes` shows `STATUS: Ready`
- [ ] `kubectl` works without `sudo` via `~/.kube/config`
- [ ] Test pod deployed, inspected, and cleanly removed
- [ ] Snapshot `02-K3s-Baseline-Ready` captured

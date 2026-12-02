# Guide 03: Kubernetes RBAC, Pod Security Standards & Network Policies

## Objective
Enforce least-privilege **Role-Based Access Control (RBAC)** using custom `Role` and `RoleBinding` manifests, block insecure workloads at admission using **Pod Security Standards (PSS)** namespace labels, and micro-segment pod traffic with **Network Policies**.

---

## Lab Architecture & Prerequisites
* **Starting Snapshot:** `03-K3s-Trivy-Ready`
* **Host Environment:** Ubuntu Server 24.04 LTS (2 vCPUs, 4 GB RAM, single-node K3s cluster active)
* **Built-in Controllers:** K3s native Pod Security Admission & `kube-router` NetworkPolicy controller

---

## Step 1: Enforce Least-Privilege RBAC (`Role` & `RoleBinding`)

Create a dedicated `rbac-lab` namespace and save a least-privilege RBAC manifest (`rbac-lab.yaml`) that creates a `pod-auditor` ServiceAccount restricted to read-only (`get`, `list`) access on pods within `rbac-lab`:

```bash
kubectl create namespace rbac-lab
nano rbac-lab.yaml
```

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: pod-auditor
  namespace: rbac-lab
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: rbac-lab
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: rbac-lab
subjects:
- kind: ServiceAccount
  name: pod-auditor
  namespace: rbac-lab
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

Apply the RBAC configuration and test permission boundaries using `kubectl auth can-i` impersonation:

```bash
kubectl apply -f rbac-lab.yaml

# Allowed action (should return: yes)
kubectl auth can-i get pods -n rbac-lab --as=system:serviceaccount:rbac-lab:pod-auditor

# Denied privilege escalation / destructive actions (should return: no)
kubectl auth can-i delete pods -n rbac-lab --as=system:serviceaccount:rbac-lab:pod-auditor
kubectl auth can-i get secrets -n rbac-lab --as=system:serviceaccount:rbac-lab:pod-auditor
kubectl auth can-i get pods -n kube-system --as=system:serviceaccount:rbac-lab:pod-auditor
```

<img width="1612" height="390" alt="image" src="https://github.com/user-attachments/assets/10093fa6-e5ca-4be4-9607-8018c793d6a9" />


---

## Step 2: Block Privileged Pods via Pod Security Standards (PSS)

Apply Kubernetes's built-in **Pod Security Admission (`restricted`)** labels to the `rbac-lab` namespace so the API server automatically rejects non-compliant pods before scheduling:

```bash
kubectl label namespace rbac-lab \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/warn=restricted
```

Attempt to deploy a standard root `nginx:alpine` pod (which lacks `runAsNonRoot` and `seccompProfile`) to verify admission blocking:

```bash
kubectl run blocked-pod -n rbac-lab --image=nginx:alpine --restart=Never
```

<img width="1627" height="307" alt="image" src="https://github.com/user-attachments/assets/4b434747-c035-4dd3-a127-cbe0c2ae625a" />


---

## Step 3: Micro-Segment Traffic with Kubernetes Network Policies

Create a `netpol-lab` namespace and deploy three pods:
1. **`backend`** (`app=backend`): Target `nginx:alpine` web server
2. **`client-allowed`** (`access=true`): Authorized client pod
3. **`client-blocked`** (`access=false`): Unauthorized client pod

```bash
kubectl create namespace netpol-lab

kubectl run backend -n netpol-lab --image=nginx:alpine --labels="app=backend"
kubectl run client-allowed -n netpol-lab --image=busybox:1.36 --labels="access=true" -- sleep 3600
kubectl run client-blocked -n netpol-lab --image=busybox:1.36 --labels="access=false" -- sleep 3600

kubectl get pods -n netpol-lab -o wide
```

Note the **IP address** of the `backend` pod from the output above, then create a `NetworkPolicy` (`backend-netpol.yaml`) that blocks all ingress traffic to `app=backend` except from pods labeled `access=true`:

```bash
nano backend-netpol.yaml
```

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-authorized-client
  namespace: netpol-lab
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          access: "true"
    ports:
    - protocol: TCP
      port: 80
```

Apply the policy and test HTTP connectivity from both client pods (replace `<BACKEND_IP>` with your `backend` pod's IP):

```bash
kubectl apply -f backend-netpol.yaml

# Should succeed (HTTP 200 / index.html downloaded)
kubectl exec -n netpol-lab client-allowed -- wget -qO- --timeout=3 http://<BACKEND_IP> | head -n 4

# Should time out (blocked by NetworkPolicy)
kubectl exec -n netpol-lab client-blocked -- wget -qO- --timeout=3 http://<BACKEND_IP>
```

<img width="1368" height="1017" alt="image" src="https://github.com/user-attachments/assets/a0c5ad96-bc46-4c76-8f25-38566cbc169d" />


---

## Step 4: Clean Up & Snapshot Checkpoint

Delete both lab namespaces and verify the cluster returns to its clean baseline:

```bash
kubectl delete namespace rbac-lab netpol-lab
kubectl get pods -A
```


<img width="1336" height="361" alt="image" src="https://github.com/user-attachments/assets/ee24bc3d-d2ac-470f-8668-d938c6f15516" />

Capture a hypervisor snapshot named **`04-K3s-RBAC-NetPol-Ready`**.

---

## Verification Checklist
- [x] Least-privilege `Role` and `RoleBinding` created and verified with `kubectl auth can-i`
- [x] Namespace `restricted` Pod Security Standard enforced and verified against an insecure pod
- [x] `NetworkPolicy` deployed and verified with allowed vs. blocked client pods
- [x] Lab namespaces cleaned up and snapshot `04-K3s-RBAC-NetPol-Ready` captured

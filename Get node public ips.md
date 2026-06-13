# Get Public IP of All Kubernetes Nodes

## Problem

When running `kubectl get nodes -o wide`, the `EXTERNAL-IP` column shows `<none>` because the cluster uses a **WireGuard VPN** (`10.200.0.x` subnet) for internal communication. The real public IPs are on the underlying VMs and are not exposed to Kubernetes.

```
NAME    STATUS   ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP
node1   Ready    <none>          13d   v1.34.3   10.200.0.1    <none>
node2   Ready    <none>          13d   v1.34.3   10.200.0.2    <none>
...
```

## Solution

Deploy a temporary pod on each node with `hostNetwork: true` to curl the public IP from inside the node's network namespace.

---

## Step 1: Deploy a Pod on Each Node

Run this from **Windows PowerShell**:

```powershell
foreach ($node in @("node1","node2","node3","node7","node8","node9")) {
    $manifest = @"
apiVersion: v1
kind: Pod
metadata:
  name: getip-$node
spec:
  nodeName: $node
  hostNetwork: true
  restartPolicy: Never
  containers:
  - name: getip
    image: alpine
    command: ["sh", "-c", "apk add -q curl && curl -s ifconfig.me"]
"@
    $manifest | Out-File -FilePath "$env:TEMP\getip-$node.yaml" -Encoding utf8
    kubectl apply -f "$env:TEMP\getip-$node.yaml"
}
```

---

## Step 2: Wait for Pods to Complete

```powershell
Start-Sleep -Seconds 15
```

---

## Step 3: Get the Public IPs

```powershell
foreach ($node in @("node1","node2","node3","node7","node8","node9")) {
    Write-Host "$node : " -NoNewline
    kubectl logs getip-$node
}
```

**Example output:**

| Node  | Role          | Public IP        |
|-------|---------------|------------------|
| node1 | worker        | 104.248.152.244  |
| node2 | worker        | 167.172.88.124   |
| node3 | worker        | 167.172.71.125   |
| node7 | control-plane | 134.199.158.97   |
| node8 | control-plane | 170.64.153.98    |
| node9 | control-plane | 134.199.163.141  |

---

## Step 4: Cleanup

Delete all pods after you have the IPs:

```powershell
foreach ($node in @("node1","node2","node3","node7","node8","node9")) {
    kubectl delete pod getip-$node
}
```

---

## How It Works

- `hostNetwork: true` — the pod shares the node's network namespace instead of using a pod overlay network, so `curl ifconfig.me` returns the node's actual public IP
- `restartPolicy: Never` — pod runs once and stops, it is not restarted after the command completes
- `nodeName` — forces the pod to be scheduled on a specific node instead of letting the scheduler decide

---

## Notes

- This method works on any self-managed Kubernetes cluster where you do not have direct cloud provider access (e.g. no `gcloud`, no AWS CLI)
- `hostNetwork: true` requires the pod to be schedulable — if a node is tainted or unschedulable, the pod will remain in `Pending` state
- Always clean up debug pods after use
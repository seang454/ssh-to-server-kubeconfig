# SSH to Kubernetes Node via Kubeconfig

## Prerequisites

- `kubectl` configured with a working kubeconfig
- A Windows machine with an SSH keypair

---

## Step 1: Generate SSH Keypair on Windows

If you don't have one already:

```powershell
ssh-keygen -t ed25519 -C "your@email.com"
# Press Enter for default location (~/.ssh/id_ed25519)
# Set a passphrase or leave empty
```

Get your public key:

```powershell
cat ~\.ssh\id_ed25519.pub
```

Copy the output — you will need it in Step 5.

---

## Step 2: Deploy a Privileged Debug Pod on the Target Node

```powershell
# Save manifest (change nodeName to your target node)
@"
apiVersion: v1
kind: Pod
metadata:
  name: ssh-debug
spec:
  nodeName: node1
  hostNetwork: true
  hostPID: true
  containers:
  - name: ssh-debug
    image: alpine
    command: ["sleep", "9999"]
    securityContext:
      privileged: true
"@ | Out-File -FilePath "$env:TEMP\ssh-debug.yaml" -Encoding utf8

kubectl apply -f "$env:TEMP\ssh-debug.yaml"
```

Wait for the pod to be ready:

```powershell
kubectl wait --for=condition=Ready pod/ssh-debug --timeout=60s
```

---

## Step 3: Exec into the Pod

```powershell
kubectl exec -it ssh-debug -- sh
```

---

## Step 4: Break Out into the Host Node

```sh
nsenter -t 1 -m -u -i -n -p -- bash
```

Verify you are on the right node:

```bash
hostname
```

---

## Step 5: Create a User and Add Your Public Key

```bash
# Create user
useradd -m -s /bin/bash pengseang
usermod -aG sudo pengseang

# Setup SSH directory
mkdir -p /home/pengseang/.ssh
chmod 700 /home/pengseang/.ssh

# Add your public key (paste your key from Step 1)
echo "ssh-ed25519 YOUR_PUBLIC_KEY_HERE" \
  >> /home/pengseang/.ssh/authorized_keys

# Fix permissions
chown -R pengseang:pengseang /home/pengseang/.ssh
chmod 600 /home/pengseang/.ssh/authorized_keys
```

---

## Step 6: Get the Node's Public IP

```bash
curl ifconfig.me
```

---

## Step 7: Test SSH from Windows

Open a **new PowerShell window**:

```powershell
cd ~\.ssh
ssh -i id_ed25519 pengseang@<node-public-ip>
```

---

## Step 8: (Optional but Recommended) Disable Root SSH Login

After confirming Step 7 works:

```bash
sed -i 's/^PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config
systemctl restart sshd
```

> ⚠️ Make sure your new user SSH works **before** disabling root login, otherwise you will lock yourself out.

---

## Step 9: Cleanup the Debug Pod

Once you are done, delete the pod:

```powershell
kubectl delete pod ssh-debug
```

---

## Summary

| Step | What it does |
|------|--------------|
| 1 | Generate SSH keypair on Windows |
| 2 | Deploy privileged pod on target node |
| 3 | Exec into the pod |
| 4 | `nsenter` to break into host |
| 5 | Create user + add public key |
| 6 | Get node public IP |
| 7 | SSH from Windows |
| 8 | Disable root SSH (security hardening) |
| 9 | Cleanup debug pod |

---

## Notes

- This method works on **any Kubernetes node** as long as you have `kubectl` access with sufficient RBAC permissions to create privileged pods.
- Change `nodeName: node1` in Step 2 to target a different node (e.g. `node7`, `node8`, `node9`).
- The debug pod uses `hostNetwork: true` and `hostPID: true` which are required for `nsenter` to access the host.
- Always delete the debug pod after use — leaving privileged pods running is a security risk.
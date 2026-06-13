# Jenkins Full Migration Guide

Migrate everything from a source Jenkins to a new Jenkins server using only UI access (Script Console) on the source and SSH access on the destination.

---

## Prerequisites

- Access to source Jenkins UI (admin account)
- SSH access to the destination server
- The destination server has Jenkins installed

---

## Part 1: Backup from Source Jenkins (UI Only)

### Step 1: Find Jenkins Home Directory

Go to **Manage Jenkins** → **Script Console** (`/script`) and run:

```groovy
println Jenkins.instance.rootDir
```

Expected output:
```
/var/lib/jenkins
```

---

### Step 2: Create the Backup Archive

In the **Script Console**, run:

```groovy
["bash", "-c", "tar -czf /tmp/jenkins-export.tar.gz -C /var/lib jenkins --exclude=jenkins/workspace && cp /tmp/jenkins-export.tar.gz /var/lib/jenkins/userContent/jenkins-export.tar.gz"].execute().waitFor()
println "Done"
```

Wait until the result shows `Done`.

---

### Step 3: Verify the Backup

In the **Script Console**, run:

```groovy
println new File("/tmp/jenkins-export.tar.gz").exists()
println new File("/tmp/jenkins-export.tar.gz").length()
```

Expected output:
```
true
354426229   ← size in bytes (will vary)
```

---

### Step 4: Download the Backup

Open this URL in your browser to download the backup:

```
http://<source-jenkins-url>/userContent/jenkins-export.tar.gz
```

---

## Part 2: Install Jenkins on Destination Server

### Step 5: Install Java and Jenkins

```bash
# Install Java
sudo apt update
sudo apt install -y fontconfig openjdk-17-jre

# Add Jenkins repository
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

# Install Jenkins
sudo apt update
sudo apt install -y jenkins
```

---

### Step 6: Stop Jenkins on Destination

```bash
sudo systemctl stop jenkins
```

---

## Part 3: Restore Backup on Destination Server

### Step 7: Upload Backup to Destination Server

From **Windows PowerShell**:

```powershell
scp -i ~\.ssh\id_ed25519 C:\Users\<username>\Downloads\jenkins-export.tar.gz pengseang@<destination-ip>:/tmp/
```

---

### Step 8: Verify the Tar Archive

```bash
sudo tar -tzf /tmp/jenkins-export.tar.gz | head -20
```

You should see files listed starting with `jenkins/`.

---

### Step 9: Clear Default Jenkins Home and Extract Backup

```bash
# Clear default Jenkins home
sudo rm -rf /var/lib/jenkins/*

# Extract with --strip-components=1 to remove the jenkins/ prefix
sudo tar -xzf /tmp/jenkins-export.tar.gz -C /var/lib/jenkins/ --strip-components=1

# Fix permissions
sudo chown -R jenkins:jenkins /var/lib/jenkins

# Verify structure
ls /var/lib/jenkins/
# Should show: config.xml  jobs  plugins  secrets  users  etc
```

---

## Part 4: Login to Restored Jenkins

### Step 10: Check Existing Users

```bash
sudo ls /var/lib/jenkins/users/
```

This shows all users from the backup. Use the username you know from the source Jenkins.

---

### Step 11: Reset Admin Password (if needed)

If you cannot login with the original credentials:

```bash
# Create init script directory
sudo mkdir -p /var/lib/jenkins/init.groovy.d
sudo chown jenkins:jenkins /var/lib/jenkins/init.groovy.d

# Create password reset script
sudo bash -c 'cat > /var/lib/jenkins/init.groovy.d/reset-password.groovy << EOF
import jenkins.model.*
import hudson.security.*

def instance = Jenkins.getInstance()
def realm = instance.getSecurityRealm()
def user = realm.getUser("admin")
user.addProperty(HudsonPrivateSecurityRealm.Details.fromPlainPassword("admin123"))
user.save()
println "Password reset done"
EOF'

sudo chown jenkins:jenkins /var/lib/jenkins/init.groovy.d/reset-password.groovy
```

---

### Step 12: Start Jenkins

```bash
sudo systemctl start jenkins
sudo systemctl status jenkins
```

Open browser:
```
http://<destination-ip>:8080
```

Login with:
- **Username:** `admin`
- **Password:** `admin123` (or your original password if not reset)

---

### Step 13: Cleanup Password Reset Script

After successfully logging in, delete the reset script:

```bash
sudo rm /var/lib/jenkins/init.groovy.d/reset-password.groovy
sudo systemctl restart jenkins
```

---

## Step 14: Verify Migration

Check that everything is intact:

- [ ] All jobs and pipelines are present
- [ ] Credentials (Manage Jenkins → Credentials)
- [ ] Plugins installed (Manage Jenkins → Plugins)
- [ ] Users and permissions (Manage Jenkins → Security)
- [ ] Build history visible on each job

---

## Summary

| Step | Action | Where |
|------|--------|--------|
| 1 | Find Jenkins home | Source - Script Console |
| 2 | Create backup archive | Source - Script Console |
| 3 | Verify backup | Source - Script Console |
| 4 | Download backup | Browser |
| 5 | Install Java + Jenkins | Destination server |
| 6 | Stop Jenkins | Destination server |
| 7 | Upload backup | Windows PowerShell |
| 8 | Verify tar archive | Destination server |
| 9 | Extract backup | Destination server |
| 10 | Check existing users | Destination server |
| 11 | Reset admin password | Destination server |
| 12 | Start Jenkins | Destination server |
| 13 | Cleanup reset script | Destination server |
| 14 | Verify everything | Browser |

---

## Notes

- The backup excludes the `workspace` folder to reduce size — workspaces are rebuilt automatically on next build run
- Always use `--strip-components=1` when extracting to avoid a nested `jenkins/jenkins/` folder structure
- Jenkins version on destination should match or be newer than source version
- Source Jenkins version in this guide: **2.555.2**
- All credentials, secrets, and plugin configurations are included in the backup
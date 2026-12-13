# Practical 6: GitHub Actions + Self-Hosted Runner Deployment on AWS EC2 (Ubuntu)

## Objective
Set up an AWS EC2 instance running Ubuntu as a GitHub Actions Self-Hosted Runner, dynamic download instructions, persistent service registration, and understanding self-hosted runner security boundaries.

## Prerequisites
- GitHub repository with administrative rights (access to **Settings** -> **Actions**).
- Dedicated AWS EC2 Ubuntu instance (do not use production infrastructure for untrusted workflow execution).
- Security Group allowing SSH (Port 22) from your IP.

---

> [!CAUTION]
> **Self-Hosted Runner Security Policy**:
> Never use self-hosted runners on **public repositories** without fork PR protections. Anyone opening a pull request could execute arbitrary code with the runner host's credentials and filesystem access. Use self-hosted runners only on **private repositories** or with trusted contributors.

---

## What We Need To Do
1. Retrieve dynamic Runner download commands and token directly from GitHub Settings.
2. Download, extract, and configure the Runner binary on the EC2 instance.
3. Install and manage the Runner as a persistent `systemd` daemon (`svc.sh`).
4. Write a GitHub Actions workflow with `runs-on: self-hosted`.
5. Trigger and verify workflow execution on the EC2 host.

---

## How To Do It (Step-by-Step Instructions)

### Step 1: Connect to AWS EC2 Instance
```bash
ssh -i "my-key.pem" ubuntu@<EC2-PUBLIC-IP>
```

### Step 2: Get Runner Setup Commands from GitHub
1. In your GitHub repository, navigate to **Settings** -> **Actions** -> **Runners**.
2. Click **New self-hosted runner**.
3. Select **Runner image**: `Linux` and **Architecture**: `x64`.
4. GitHub dynamically shows the exact download URL and runner token valid for your repository.

### Step 3: Install and Configure Runner on EC2
Execute the commands provided by your GitHub repository page:
```bash
# Create working directory
mkdir -p actions-runner && cd actions-runner

# Download the latest runner using GitHub's provided URL (example using GitHub releases API)
LATEST_VERSION=$(curl -s https://api.github.com/repos/actions/runner/releases/latest | grep '"tag_name":' | sed -E 's/.*"v([^"]+)".*/\1/')
curl -o actions-runner-linux-x64-${LATEST_VERSION}.tar.gz -L https://github.com/actions/runner/releases/download/v${LATEST_VERSION}/actions-runner-linux-x64-${LATEST_VERSION}.tar.gz

# Extract installer
tar xzf ./actions-runner-linux-x64-${LATEST_VERSION}.tar.gz

# Configure with your repository URL and Token from GitHub page
./config.sh --url https://github.com/<GITHUB_USERNAME>/<REPO_NAME> --token <RUNNER_REGISTRATION_TOKEN>
```
Press `Enter` to accept default runner name and labels.

### Step 4: Install and Start Runner as a Systemd Service
Do not run `./run.sh` interactively in a transient terminal. Install it as a persistent service:
```bash
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
```
*In GitHub under Settings -> Actions -> Runners, the runner status will now display a green **Idle** badge.*

### Step 5: Create Test Workflow File
In your repository, create `.github/workflows/self-hosted-test.yml`:
```yaml
name: Self-Hosted Runner Test

on:
  push:
    branches: [ main ]

jobs:
  run-on-ec2:
    runs-on: self-hosted
    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Display Host Diagnostics
        run: |
          echo "Job running on Self-Hosted EC2 Runner"
          hostname
          whoami
          uptime
```

### Step 6: Verify Execution
1. Commit and push the workflow to the `main` branch.
2. In GitHub, go to the **Actions** tab.
3. Open the workflow run and expand the steps to verify execution on your EC2 host.



## Beginner-friendly setup guide

### A. Prepare the EC2 machine
Launch Ubuntu EC2. In its security group allow SSH TCP 22 from **My IP**. A self-hosted runner makes an outbound connection to GitHub; you normally do not need to open an inbound port for the runner itself. Connect from PowerShell:
```powershell
ssh -i ".\my-key.pem" ubuntu@<EC2-PUBLIC-IP>
```
On EC2:
```bash
sudo apt update
sudo apt install -y curl tar git
sudo apt upgrade -y
```

### B. Create a dedicated runner account (recommended)
```bash
sudo adduser --disabled-password --gecos "" actions
sudo mkdir -p /opt/actions-runner
sudo chown actions:actions /opt/actions-runner
```
Do not run untrusted pull-request workflows on a runner that has access to production credentials or sensitive networks. A self-hosted runner executes repository workflow code on your EC2 host.

### C. Register the runner from GitHub
1. Open your GitHub repository.
2. Select **Settings → Actions → Runners → New self-hosted runner**.
3. Choose **Linux** and the architecture matching the EC2 instance (usually x64).
4. GitHub displays commands containing a temporary registration token. Use the exact current commands shown on that page; the token expires and must not be committed or shared.
5. Switch to the runner account and directory:
```bash
sudo -iu actions
cd /opt/actions-runner
```
6. Download and extract using the download URL and checksum displayed by GitHub. The general pattern is:
```bash
# Paste the current download command displayed by GitHub here.
# Then verify the checksum using the exact checksum shown by GitHub.
tar xzf actions-runner-linux-x64-*.tar.gz
```
7. Configure using the exact command displayed by GitHub, which resembles:
```bash
./config.sh --url https://github.com/<OWNER>/<REPOSITORY> --token <TEMPORARY_TOKEN>
```
Use your real repository URL and freshly generated token. Do not paste the token into this guide or commit it.

### D. Install as a service
Exit the runner account shell, then:
```bash
exit
cd /opt/actions-runner
sudo ./svc.sh install actions
sudo ./svc.sh start
sudo ./svc.sh status
```
If the GitHub page still shows **Offline**, inspect `sudo journalctl -u actions.runner* -n 100 --no-pager` and confirm outbound internet/DNS access.

### E. Test with a workflow
Create `.github/workflows/runner-test.yml` in the repository:
```yaml
name: Self-hosted runner test
on:
  workflow_dispatch:
jobs:
  test:
    runs-on: self-hosted
    steps:
      - name: Show runner details
        run: |
          echo "Runner job started"
          whoami
          hostname
          uname -a
          git --version
```
Commit and push the file, then open **Actions → Self-hosted runner test → Run workflow**. Expected: job completes with a green check.

### Troubleshooting
- **Runner is offline:** check service status, EC2 internet/DNS, and `journalctl`.
- **Runner command rejected:** generate a new short-lived token in Settings → Actions → Runners and re-run configuration.
- **Permission denied:** confirm `actions` owns `/opt/actions-runner`.
- **Job waits forever:** ensure the runner is online and `runs-on: self-hosted` matches its labels.
- **Security:** do not use a self-hosted runner for untrusted public pull requests; isolate disposable runners and remove credentials after lab work.

### Cleanup
```bash
cd /opt/actions-runner
sudo ./svc.sh stop
sudo ./svc.sh uninstall
```
Then remove the runner from GitHub **Settings → Actions → Runners**. If the EC2 instance was created only for this practical, terminate it from EC2 after confirming it is not used by another lab.

# Practical 7: Hosting a Static Website on AWS EC2 using GitHub Actions (CI/CD) using Ubuntu Server + Nginx

## Objective
Build an automated CI/CD pipeline using GitHub Actions to continuously deploy static website updates from a dedicated source folder in the repository to a dedicated site root on an AWS EC2 Ubuntu instance running Nginx.

## Prerequisites
- AWS EC2 instance running Ubuntu.
- Security Group open on:
  - SSH (Port 22) allowed from GitHub Actions runner IPs or specific bastion IP.
  - HTTP (Port 80) allowed from anywhere (`0.0.0.0/0`).
- GitHub repository with website source files located in `src/`.

## Repository Project Structure
```text
my-static-site/
├── src/
│   ├── index.html
│   ├── style.css
│   └── script.js
└── .github/
    └── workflows/
        └── deploy-nginx.yml
```

## What We Need To Do
1. Configure Nginx on EC2 with a dedicated web root (`/var/www/my-site`) with proper ownership for user `ubuntu`.
2. Add SSH secrets (`EC2_HOST`, `EC2_USER`, `EC2_SSH_KEY`) to GitHub Secrets.
3. Author a GitHub Actions workflow that transfers only the contents of `src/` to the destination directory, avoiding missing-path errors.
4. Test Nginx syntax and reload Nginx service.
5. Push a code change to verify automatic deployment.

---

## How To Do It (Step-by-Step Instructions)

### Step 1: Prepare EC2 Server & Dedicated Directory
Connect to your EC2 instance via SSH:
```bash
ssh -i "my-key.pem" ubuntu@<EC2-PUBLIC-IP>
```
Install Nginx and create dedicated web directory:
```bash
sudo apt update -y && sudo apt install nginx -y

# Create dedicated directory with ownership for deployment user
sudo mkdir -p /var/www/my-site
sudo chown -R ubuntu:ubuntu /var/www/my-site
sudo chmod -R 755 /var/www/my-site
```

Configure Nginx server block for `/var/www/my-site`:
```bash
sudo tee /etc/nginx/sites-available/my-site << 'EOF'
server {
    listen 80;
    listen [::]:80;
    server_name _;

    root /var/www/my-site;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -sf /etc/nginx/sites-available/my-site /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

### Step 2: Configure GitHub Secrets
In your GitHub repository, navigate to **Settings** -> **Secrets and variables** -> **Actions** -> **New repository secret**:
- `EC2_HOST`: `<EC2-PUBLIC-IP>`
- `EC2_USER`: `ubuntu`
- `EC2_SSH_KEY`: Entire contents of your private `.pem` key file (including `-----BEGIN RSA PRIVATE KEY-----` and `-----END RSA PRIVATE KEY-----`).

### Step 3: Create GitHub Actions Workflow
In your repository, create `.github/workflows/deploy-nginx.yml`:
```yaml
name: Deploy Static Website to EC2 Nginx

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository code
        uses: actions/checkout@v4

      - name: Transfer static assets to EC2 via SCP
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: "src/*"
          target: "/var/www/my-site"
          strip_components: 1

      - name: Validate and Reload Nginx
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            sudo nginx -t
            sudo systemctl reload nginx
```

### Step 4: Verify Deployment
1. Commit changes to `src/index.html` and push to `main`.
2. Open the **Actions** tab on GitHub to monitor the pipeline.
3. Open `http://<EC2-PUBLIC-IP>` to view the updated site.



## Beginner-friendly GitHub Actions deployment guide

### A. Prepare the EC2 server
1. Launch Ubuntu EC2 and create a security group with SSH 22 restricted to **My IP** and HTTP 80 open for the public website.
2. Connect from Windows PowerShell:
```powershell
ssh -i ".\my-key.pem" ubuntu@<EC2-PUBLIC-IP>
```
3. Install Nginx and prepare the target directory:
```bash
sudo apt update
sudo apt install -y nginx
sudo mkdir -p /var/www/actions-nginx
sudo chown -R ubuntu:ubuntu /var/www/actions-nginx
sudo systemctl enable --now nginx
```
4. Configure a dedicated Nginx server block:
```bash
sudo tee /etc/nginx/sites-available/actions-nginx >/dev/null <<'EOF'
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    root /var/www/actions-nginx;
    index index.html;
    location / { try_files $uri $uri/ =404; }
}
EOF
sudo ln -sfn /etc/nginx/sites-available/actions-nginx /etc/nginx/sites-enabled/actions-nginx
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```

### B. Create the GitHub project files
On your computer, create a repository with this structure:
```text
your-repository/
├── src/
│   └── index.html
└── .github/
    └── workflows/
        └── deploy.yml
```
Example `src/index.html`:
```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>GitHub Actions Nginx</title></head>
<body><h1>Automatic deployment succeeded!</h1><p>Delivered by GitHub Actions to EC2 Nginx.</p></body>
</html>
```

### C. Add repository secrets
GitHub repository → **Settings → Secrets and variables → Actions → New repository secret**. Add:
- `EC2_HOST`: EC2 public IPv4 address or DNS name.
- `EC2_USER`: `ubuntu`.
- `EC2_SSH_KEY`: complete contents of the private PEM key, including BEGIN/END lines.

Never put the PEM key in a normal repository file. Do not print it in workflow logs.

### D. Add workflow
Create `.github/workflows/deploy.yml`:
```yaml
name: Deploy static site to EC2 Nginx
on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
      - name: Validate website file
        run: test -s src/index.html
      - name: Copy website to EC2
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: "src/*"
          target: "/var/www/actions-nginx"
          strip_components: 1
      - name: Reload and verify Nginx
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            set -e
            sudo nginx -t
            sudo systemctl reload nginx
            curl -fsS http://127.0.0.1/ >/dev/null
            echo "Deployment verified"
```
The `ubuntu` user must be able to write to the target directory. The preparation step above sets ownership accordingly.

### E. Test automatic deployment
Commit and push:
```bash
git add .
git commit -m "Add Nginx website deployment workflow"
git push origin main
```
GitHub → **Actions** → open the latest run. Wait for green success, then open `http://<EC2-PUBLIC-IP>`. Change the heading in `src/index.html`, commit and push again; confirm the live page changes.

### Important network note
GitHub-hosted runner IP addresses change. Do not permanently open SSH (22) to `0.0.0.0/0`. For a classroom lab, restrict access carefully and consider a self-hosted runner, VPN/bastion, or a secure deployment service. A static allowlist of all GitHub runner ranges can be broad and changes over time.

### Troubleshooting
- **SSH timeout:** check instance state, public IP, route and security-group SSH source.
- **Permission denied (publickey):** confirm secret has the full PEM content and username is `ubuntu`.
- **Permission denied writing directory:** on EC2 run `sudo chown -R ubuntu:ubuntu /var/www/actions-nginx`.
- **Workflow cannot find source:** confirm the exact path `src/index.html` and workflow file location.
- **HTTP 403/404:** check Nginx root, file permissions and `sudo nginx -t`.

### Cleanup
Delete the workflow and secrets from GitHub if no longer needed. On EC2:
```bash
sudo rm -f /etc/nginx/sites-enabled/actions-nginx /etc/nginx/sites-available/actions-nginx
sudo rm -rf /var/www/actions-nginx
sudo nginx -t && sudo systemctl reload nginx
```
Terminate the dedicated EC2 instance when finished; check for leftover EBS volumes and Elastic IPs.

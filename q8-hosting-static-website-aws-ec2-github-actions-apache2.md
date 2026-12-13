# Practical 8: Hosting a Static Website on AWS EC2 using GitHub Actions (CI/CD) using Ubuntu Server + Apache2

## Objective
Build an automated CI/CD pipeline using GitHub Actions to continuously deploy static website updates from a dedicated source folder in the repository to an AWS EC2 Ubuntu instance hosting Apache2.

## Prerequisites
- AWS EC2 instance running Ubuntu.
- Security Group open on Port 22 (SSH) and Port 80 (HTTP).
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
        └── deploy-apache.yml
```

## What We Need To Do
1. Install Apache2 on EC2 and configure a dedicated VirtualHost pointing to `/var/www/apache-site`.
2. Grant ownership of `/var/www/apache-site` to user `ubuntu`.
3. Configure GitHub Secrets (`EC2_HOST`, `EC2_USER`, `EC2_SSH_KEY`).
4. Write GitHub Actions workflow utilizing `appleboy/scp-action` targeting `src/*` with `strip_components: 1`.
5. Test configuration and reload Apache2 via `appleboy/ssh-action`.

---

## How To Do It (Step-by-Step Instructions)

### Step 1: Install and Configure Apache2 on EC2
Connect to EC2 via SSH:
```bash
ssh -i "my-key.pem" ubuntu@<EC2-PUBLIC-IP>
```
Install Apache2 and set up dedicated directory:
```bash
sudo apt update -y && sudo apt install apache2 -y

sudo mkdir -p /var/www/apache-site
sudo chown -R ubuntu:ubuntu /var/www/apache-site
sudo chmod -R 755 /var/www/apache-site
```

Configure Apache VirtualHost:
```bash
sudo tee /etc/apache2/sites-available/apache-site.conf << 'EOF'
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/apache-site

    <Directory /var/www/apache-site>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
EOF

sudo a2dissite 000-default.conf
sudo a2ensite apache-site.conf
sudo apache2ctl configtest
sudo systemctl restart apache2
```

### Step 2: Configure GitHub Secrets
In your GitHub repository, navigate to **Settings** -> **Secrets and variables** -> **Actions** -> **New repository secret**:
- `EC2_HOST`: `<EC2-PUBLIC-IP>`
- `EC2_USER`: `ubuntu`
- `EC2_SSH_KEY`: Content of your `.pem` private key.

### Step 3: Create GitHub Actions Workflow
In your repository, create `.github/workflows/deploy-apache.yml`:
```yaml
name: Deploy Static Website to EC2 Apache2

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
          target: "/var/www/apache-site"
          strip_components: 1

      - name: Validate and Reload Apache2
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            sudo apache2ctl configtest
            sudo systemctl reload apache2
```

### Step 4: Verify Deployment
Push a change in `src/index.html` to branch `main`, inspect the Actions log, and check `http://<EC2-PUBLIC-IP>`.



## Beginner-friendly GitHub Actions + Apache2 guide

### A. Prepare Ubuntu EC2
Launch an Ubuntu EC2 instance. Security group: SSH TCP 22 from **My IP**; HTTP TCP 80 from Anywhere IPv4 for the public site. Connect:
```powershell
ssh -i ".\my-key.pem" ubuntu@<EC2-PUBLIC-IP>
```
On EC2:
```bash
sudo apt update
sudo apt install -y apache2 curl
sudo systemctl enable --now apache2
sudo mkdir -p /var/www/apache-site
sudo chown -R ubuntu:ubuntu /var/www/apache-site
```

### B. Configure a dedicated Apache virtual host
```bash
sudo tee /etc/apache2/sites-available/apache-site.conf >/dev/null <<'EOF'
<VirtualHost *:80>
    ServerName _
    DocumentRoot /var/www/apache-site
    <Directory /var/www/apache-site>
        Options -Indexes +FollowSymLinks
        AllowOverride None
        Require all granted
    </Directory>
    ErrorLog ${APACHE_LOG_DIR}/apache-site-error.log
    CustomLog ${APACHE_LOG_DIR}/apache-site-access.log combined
</VirtualHost>
EOF
sudo a2dissite 000-default.conf
sudo a2ensite apache-site.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```
Expected: `Syntax OK`.

### C. Create website files locally
Repository structure:
```text
repository/
├── src/index.html
└── .github/workflows/deploy.yml
```
Create `src/index.html`:
```html
<!doctype html>
<html lang="en"><head><meta charset="utf-8"><title>Apache CI/CD</title></head>
<body><h1>Apache2 automatic deployment successful!</h1></body></html>
```

### D. Add GitHub secrets
Repository → **Settings → Secrets and variables → Actions**:
- `EC2_HOST`: public IPv4/DNS of EC2.
- `EC2_USER`: `ubuntu`.
- `EC2_SSH_KEY`: complete PEM private key text (keep it secret).

### E. Create workflow
Create `.github/workflows/deploy.yml`:
```yaml
name: Deploy static site to EC2 Apache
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
      - uses: actions/checkout@v4
      - name: Check site file
        run: test -s src/index.html
      - name: Copy site files
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: "src/*"
          target: "/var/www/apache-site"
          strip_components: 1
      - name: Validate and reload Apache
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            set -e
            sudo apache2ctl configtest
            sudo systemctl reload apache2
            curl -fsS http://127.0.0.1/ >/dev/null
            echo "Apache deployment verified"
```

### F. Push and test
```bash
git add .
git commit -m "Add Apache deployment workflow"
git push origin main
```
In GitHub → **Actions**, open the latest run and check every step. Visit `http://<EC2-PUBLIC-IP>`. Edit the page and push another commit to test automatic deployment.

### Troubleshooting
- **Syntax error:** `sudo apache2ctl configtest`; inspect `/etc/apache2/sites-available/apache-site.conf`.
- **403 Forbidden:** `sudo namei -l /var/www/apache-site/index.html`; ensure parent directories are traversable and page readable.
- **Workflow SSH error:** check the 3 secrets, key pair, username and SSH network access.
- **Old default Apache page:** confirm `apache-site.conf` is enabled and `000-default.conf` disabled.

### Cleanup
```bash
sudo a2dissite apache-site.conf
sudo rm -f /etc/apache2/sites-available/apache-site.conf
sudo rm -rf /var/www/apache-site
sudo apache2ctl configtest && sudo systemctl reload apache2
```
Remove the workflow and GitHub secrets when no longer needed. Terminate the dedicated EC2 lab instance and check leftover billable resources.

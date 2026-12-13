# Practical 2: Deploy Static Website Autoscript on VM Ubuntu OS

## Objective
Automate the installation of Nginx, configuration of a dedicated website directory, syntax validation, and deployment verification on an Ubuntu VM using an automated Bash script.

## Prerequisites
- Ubuntu 22.04 / 24.04 LTS VM with bash shell.
- User with sudo permissions.
- Network access configured (Bridged or NAT with port forwarding).

## What We Need To Do
1. Write a defensive Bash script (`deploy_static.sh`) that installs dependencies.
2. Deploy website files into a dedicated non-destructive directory (`/var/www/autoscript-site`).
3. Configure and validate Nginx configuration syntax (`nginx -t`).
4. Perform automated health check validation using `curl` inside the script before announcing success.
5. Grant execution permissions and run the script.

---

## How To Do It (Step-by-Step Instructions)

### Step 1: Create the Automated Deployment Script
Create the file:
```bash
nano deploy_static.sh
```

### Step 2: Add Script Content
```bash
#!/usr/bin/env bash
set -euo pipefail

SITE_DIR="/var/www/autoscript-site"
NGINX_CONF="/etc/nginx/sites-available/autoscript-site"

echo "=== [1/5] Updating Apt Packages and Installing Nginx ==="
sudo apt update -y
sudo apt install -y nginx curl

echo "=== [2/5] Creating Dedicated Site Directory ==="
sudo mkdir -p "${SITE_DIR}"
cat << 'EOF' | sudo tee "${SITE_DIR}/index.html" > /dev/null
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>DevOps Practical 2 - Autoscript VM</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; margin-top: 10%; background: #f0fdf4; color: #166534; }
        .box { background: white; padding: 2rem; border-radius: 8px; display: inline-block; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
    </style>
</head>
<body>
    <div class="box">
        <h1>Static Website Deployed via Automated Script</h1>
        <p>Provisioned safely on Ubuntu VM with validated Nginx configuration</p>
    </div>
</body>
</html>
EOF

sudo chown -R www-data:www-data "${SITE_DIR}"
sudo chmod -R 755 "${SITE_DIR}"

echo "=== [3/5] Configuring Nginx Virtual Host ==="
cat << EOF | sudo tee "${NGINX_CONF}" > /dev/null
server {
    listen 80;
    listen [::]:80;
    server_name _;

    root ${SITE_DIR};
    index index.html;

    location / {
        try_files \$uri \$uri/ =404;
    }
}
EOF

sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -sf "${NGINX_CONF}" /etc/nginx/sites-enabled/

echo "=== [4/5] Validating Nginx Configuration ==="
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl enable nginx

echo "=== [5/5] Performing Health Check Verification ==="
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost)
if [ "${HTTP_CODE}" -eq 200 ]; then
    PRIMARY_IP=$(hostname -I | awk '{print $1}')
    echo "=========================================================="
    echo " SUCCESS: Website is active and returned HTTP 200!"
    echo " Access from host browser at: http://${PRIMARY_IP}"
    echo "=========================================================="
else
    echo " ERROR: Health check failed with HTTP status code ${HTTP_CODE}" >&2
    exit 1
fi
```

### Step 3: Grant Execution Permissions and Run
```bash
chmod +x deploy_static.sh
./deploy_static.sh
```

### Step 4: Verify Deployment
Open your host browser and browse to the IP reported by the script output:
```text
http://<VM-IP-ADDRESS>
```



## Beginner-friendly completion guide

### Where to run commands
Run all commands in the Ubuntu VM terminal. Do not run the Linux script in Windows PowerShell. The script uses `sudo`, so your Linux account must have sudo access.

### A. Create the script
```bash
mkdir -p ~/practical-2
cd ~/practical-2
nano deploy_static.sh
```
Paste this complete script, save with **Ctrl+O**, press **Enter**, then exit with **Ctrl+X**.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

SITE_DIR="/var/www/autoscript-site"
SITE_CONF="/etc/nginx/sites-available/autoscript-site"
BACKUP_CONF=""

if [[ "$EUID" -eq 0 ]]; then
  SUDO=""
else
  SUDO="sudo"
fi

echo "[1/5] Installing Nginx and curl"
$SUDO apt-get update
$SUDO apt-get install -y nginx curl

echo "[2/5] Creating website files"
$SUDO install -d -o www-data -g www-data -m 755 "$SITE_DIR"
cat <<'HTML' | $SUDO tee "$SITE_DIR/index.html" >/dev/null
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Automated Ubuntu VM Site</title></head>
<body><h1>Practical 2 successful</h1><p>This page was deployed by Bash automation.</p></body>
</html>
HTML
$SUDO chmod 644 "$SITE_DIR/index.html"

echo "[3/5] Writing Nginx site configuration"
$SUDO tee "$SITE_CONF" >/dev/null <<'NGINX'
server {
    listen 80;
    listen [::]:80;
    server_name _;
    root /var/www/autoscript-site;
    index index.html;
    location / { try_files $uri $uri/ =404; }
}
NGINX
$SUDO ln -sfn "$SITE_CONF" /etc/nginx/sites-enabled/autoscript-site
$SUDO rm -f /etc/nginx/sites-enabled/default

echo "[4/5] Testing configuration and enabling Nginx"
$SUDO nginx -t
$SUDO systemctl enable --now nginx
$SUDO systemctl reload nginx

echo "[5/5] Checking HTTP response"
CODE="$(curl -sS -o /dev/null -w '%{http_code}' http://127.0.0.1)"
if [[ "$CODE" != "200" ]]; then
  echo "Deployment failed: HTTP $CODE" >&2
  exit 1
fi
echo "SUCCESS: HTTP $CODE"
echo "VM IP address(es):"
hostname -I
```

### B. Run the script
```bash
chmod +x deploy_static.sh
bash -n deploy_static.sh
./deploy_static.sh
```
Expected final output includes `SUCCESS: HTTP 200`. `bash -n` checks script syntax without executing it.

### C. Test from your browser
Find the VM IP using `hostname -I`. Open `http://<VM-IP>` from the host. With NAT port forwarding (host 8080 → guest 80), use `http://localhost:8080`.

### Troubleshooting
- **Permission denied:** run `chmod +x deploy_static.sh`, then `./deploy_static.sh`; ensure your user has sudo access.
- **Script syntax error:** run `bash -n deploy_static.sh` and inspect the indicated line.
- **Nginx test failed:** run `sudo nginx -t`; fix the exact file/line shown before retrying.
- **HTTP 403/404:** check `ls -la /var/www/autoscript-site` and `sudo nginx -T`.
- **Port 80 already in use:** run `sudo ss -ltnp | grep ':80'` to identify the service before changing anything.

### Cleanup
```bash
sudo rm -f /etc/nginx/sites-enabled/autoscript-site
sudo rm -f /etc/nginx/sites-available/autoscript-site
sudo rm -rf /var/www/autoscript-site
sudo nginx -t && sudo systemctl reload nginx
rm -rf ~/practical-2
```
Only run the cleanup after you have finished testing. It removes this practical's page and script, not the Nginx package.

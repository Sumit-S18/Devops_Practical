# Practical 3: Deploy Static Website Manual on AWS EC2 using Ubuntu

## Objective
Provision an Ubuntu EC2 instance on AWS with security best practices, connect via SSH restricted to your IP, and manually install and configure Nginx with a dedicated site root.

## Prerequisites
- Active AWS Account.
- EC2 Key Pair (`.pem` file downloaded locally).
- Security Group inbound rules configured safely:
  - **SSH (Port 22)**: Restricted to **My IP** (e.g., `203.0.113.25/32`) instead of `0.0.0.0/0`.
  - **HTTP (Port 80)**: Allowed from Anywhere (`0.0.0.0/0`) for web browsing.

## What We Need To Do
1. Launch an Ubuntu EC2 instance (`t2.micro` or `t3.micro`).
2. Secure local key permissions and connect via SSH.
3. Update OS packages and install Nginx.
4. Deploy static web files to a dedicated site directory (`/var/www/ec2-site`).
5. Configure Nginx virtual host and test syntax.
6. Verify access using the EC2 Public IPv4 address.

---

## How To Do It (Step-by-Step Instructions)

### Step 1: Secure Key and Connect to EC2
In your local command terminal (navigate to where `my-key.pem` is saved):
```bash
chmod 400 my-key.pem
ssh -i "my-key.pem" ubuntu@<EC2-PUBLIC-IP>
```

### Step 2: Update System Packages and Install Nginx
```bash
sudo apt update -y && sudo apt upgrade -y
sudo apt install -y nginx curl
```

### Step 3: Create Dedicated Website Directory
```bash
sudo mkdir -p /var/www/ec2-site
sudo tee /var/www/ec2-site/index.html << 'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>DevOps Practical 3 - AWS EC2 Manual</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; margin-top: 10%; background: #eff6ff; color: #1e3a8a; }
        .card { background: white; padding: 2rem; border-radius: 8px; display: inline-block; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
    </style>
</head>
<body>
    <div class="card">
        <h1>Static Website on AWS EC2</h1>
        <p>Manually installed and configured with dedicated Nginx Virtual Host</p>
    </div>
</body>
</html>
EOF

sudo chown -R www-data:www-data /var/www/ec2-site
sudo chmod -R 755 /var/www/ec2-site
```

### Step 4: Configure Nginx Virtual Host
```bash
sudo tee /etc/nginx/sites-available/ec2-site << 'EOF'
server {
    listen 80;
    listen [::]:80;
    server_name _;

    root /var/www/ec2-site;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -sf /etc/nginx/sites-available/ec2-site /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
sudo systemctl enable nginx
```

### Step 5: Verify Deployment
Run internal validation check:
```bash
curl -I http://localhost
```
Open a browser and navigate to the public IP:
```text
http://<EC2-PUBLIC-IP>
```



## Beginner-friendly AWS Console walkthrough

### A. Launch the EC2 instance
1. Sign in to AWS Console and select the region you will use.
2. Open **EC2 → Instances → Launch instances**.
3. Name: `Practical-3-Static-Site`.
4. Application and OS image: choose **Ubuntu Server 22.04 LTS** or **24.04 LTS** (64-bit).
5. Instance type: choose an eligible low-cost lab size such as `t2.micro` or `t3.micro` if available in your account/region.
6. Key pair: select an existing key pair or create one and download the `.pem` file. Keep it private; never upload it to GitHub.
7. Network settings → create/select a security group:
   - SSH TCP 22: **My IP** only.
   - HTTP TCP 80: Anywhere IPv4 (`0.0.0.0/0`) for a public demo website.
8. Review storage and estimated charges, then launch.
9. Wait for **Instance state: Running** and both status checks to pass. Copy the **Public IPv4 address**.

### B. Connect from Windows
Open PowerShell in the folder containing your key:
```powershell
ssh -i ".\my-key.pem" ubuntu@<EC2-PUBLIC-IP>
```
Replace the key filename and IP. If Windows says the key permissions are too open, use the key's Properties → Security to restrict access to your Windows user, or use WSL/Git Bash with `chmod 400`. On macOS/Linux:
```bash
chmod 400 my-key.pem
ssh -i my-key.pem ubuntu@<EC2-PUBLIC-IP>
```
First connection: type `yes` to trust the host fingerprint only if the address is your instance.

### C. Install Nginx and publish the page
Run these commands **after SSH login, on EC2**:
```bash
sudo apt update
sudo apt install -y nginx curl
sudo systemctl enable --now nginx
sudo mkdir -p /var/www/ec2-site
sudo tee /var/www/ec2-site/index.html >/dev/null <<'EOF'
<!doctype html>
<html lang="en"><head><meta charset="utf-8"><title>EC2 Practical 3</title></head>
<body><h1>Practical 3: Website running on AWS EC2</h1><p>Ubuntu + Nginx deployment succeeded.</p></body></html>
EOF
sudo chown -R www-data:www-data /var/www/ec2-site
sudo chmod 755 /var/www /var/www/ec2-site
sudo chmod 644 /var/www/ec2-site/index.html
```

### D. Configure Nginx
```bash
sudo tee /etc/nginx/sites-available/ec2-site >/dev/null <<'EOF'
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    root /var/www/ec2-site;
    index index.html;
    location / { try_files $uri $uri/ =404; }
}
EOF
sudo ln -sfn /etc/nginx/sites-available/ec2-site /etc/nginx/sites-enabled/ec2-site
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

### E. Verify
On EC2: `curl -i http://localhost`. On your PC browser: `http://<EC2-PUBLIC-IP>`. If the local curl succeeds but the browser times out, recheck the EC2 security group's HTTP 80 inbound rule and the instance public IPv4 address.

### Troubleshooting
- **SSH timeout:** verify instance is running, public IPv4 exists, route/subnet is public, and SSH 22 source is your current IP.
- **Permission denied (publickey):** confirm the correct key pair, username `ubuntu`, and key file.
- **Browser timeout:** check HTTP 80 inbound rule and Nginx status: `sudo systemctl status nginx --no-pager`.
- **Nginx config error:** `sudo nginx -t`; correct the file/line printed.

### Cleanup and cost control
When finished, in **EC2 → Instances**, select this lab instance → **Instance state → Terminate instance**. Termination is irreversible. Check **Volumes** and **Elastic IPs** for unattached billable resources created for the lab. Do not terminate any instance you still need.

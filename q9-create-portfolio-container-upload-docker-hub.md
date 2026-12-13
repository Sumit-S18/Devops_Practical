# Practical 9: Create a Portfolio Container and Upload into Docker Hub

## Objective
Package a static personal portfolio website into a Docker container image using Nginx, test it locally with health verification, and securely push it to Docker Hub using Access Tokens without committing credentials.

## Prerequisites
- Docker installed and running locally or on a Linux VM.
- Docker Hub account with a Personal Access Token (PAT) created from **Account Settings** -> **Security** -> **New Access Token**.

---

> [!SECURITY]
> Never hardcode passwords or personal access tokens in Dockerfiles or shell scripts. Always use `docker login` with environment variables or standard interactive prompts.

---

## What We Need To Do
1. Create a portfolio website structure (`index.html`, `style.css`).
2. Write a minimal, production-grade `Dockerfile` based on `nginx:alpine`.
3. Build and tag the container image locally with both version tag (`v1.0.0`) and `latest`.
4. Test the running container and verify using `curl http://localhost:8080`.
5. Authenticate securely to Docker Hub and push both image tags.

---

## How To Do It (Step-by-Step Instructions)

### Step 1: Create Project Structure
```bash
mkdir -p portfolio && cd portfolio
```

Create `index.html`:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DevOps Portfolio</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>John Doe | DevOps Engineer</h1>
        <p>CI/CD, Docker, Kubernetes, AWS & Infrastructure as Code</p>
    </header>
    <main>
        <div class="card">
            <h2>About Me</h2>
            <p>Passionate about cloud automation, container orchestration, and continuous delivery pipelines.</p>
        </div>
    </main>
</body>
</html>
```

Create `style.css`:
```css
body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; background: #0f172a; color: #f8fafc; text-align: center; margin: 0; padding: 2rem; }
header { margin-bottom: 2rem; }
.card { background: #1e293b; padding: 1.5rem; border-radius: 8px; max-width: 500px; margin: 0 auto; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.3); }
h1 { color: #38bdf8; }
```

### Step 2: Create Dockerfile
```dockerfile
FROM nginx:alpine
# Copy static web assets into standard Nginx web root
COPY . /usr/share/nginx/html
EXPOSE 80
STOPSIGNAL SIGQUIT
CMD ["nginx", "-g", "daemon off;"]
```

### Step 3: Build the Docker Image
Replace `<DOCKERHUB_USERNAME>` with your actual Docker Hub username:
```bash
docker build -t <DOCKERHUB_USERNAME>/portfolio:v1.0.0 -t <DOCKERHUB_USERNAME>/portfolio:latest .
```

### Step 4: Run and Test Locally
Launch test container on port `8080`:
```bash
docker run -d --name test-portfolio -p 8080:80 <DOCKERHUB_USERNAME>/portfolio:v1.0.0
```

Verify HTTP response:
```bash
curl -I http://localhost:8080
```
Open `http://localhost:8080` in your browser. Clean up the test container:
```bash
docker stop test-portfolio && docker rm test-portfolio
```

### Step 5: Authenticate and Push to Docker Hub
Authenticate using your Docker Hub username and Personal Access Token:
```bash
echo "<DOCKERHUB_PERSONAL_ACCESS_TOKEN>" | docker login -u <DOCKERHUB_USERNAME> --password-stdin
```

Push both tags:
```bash
docker push <DOCKERHUB_USERNAME>/portfolio:v1.0.0
docker push <DOCKERHUB_USERNAME>/portfolio:latest
```

### Step 6: Verify on Docker Hub
Log into [hub.docker.com](https://hub.docker.com), navigate to your repositories, and confirm both `v1.0.0` and `latest` tags are visible.



## Beginner-friendly Docker Hub walkthrough

### A. Install and verify Docker
Install Docker Desktop on Windows and start it. Open PowerShell:
```powershell
docker version
docker info
```
Both client and server details should appear. If the server is unavailable, start Docker Desktop and wait until its engine is running.

### B. Create a portfolio project
```powershell
mkdir portfolio-container
cd portfolio-container
mkdir site
notepad .\site\index.html
```
Paste and save:
```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>My Portfolio</title></head>
<body>
  <h1>My DevOps Portfolio</h1>
  <p>This website is running inside an Nginx Docker container.</p>
</body>
</html>
```
Create a file named `Dockerfile` (no extension) in the project root:
```dockerfile
FROM nginx:alpine
COPY site/ /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### C. Build and test locally
```powershell
docker build -t portfolio-site:v1.0.0 .
docker images
docker run -d --name portfolio-test -p 8080:80 portfolio-site:v1.0.0
docker ps
curl.exe -I http://localhost:8080
```
Open `http://localhost:8080`. Expected: your portfolio heading and HTTP 200. If port 8080 is occupied, use `-p 8081:80` and open port 8081.

### D. Create Docker Hub repository and access token
1. Sign in at Docker Hub.
2. Create a repository named `portfolio-site` (choose public if the assignment requires public access).
3. In account settings, create a Personal Access Token with only the permissions required to push images. Copy it once and keep it private.

### E. Sign in and push image
Replace `<DOCKERHUB_USERNAME>` with your Docker Hub username:
```powershell
docker login -u <DOCKERHUB_USERNAME>
docker tag portfolio-site:v1.0.0 <DOCKERHUB_USERNAME>/portfolio-site:v1.0.0
docker tag portfolio-site:v1.0.0 <DOCKERHUB_USERNAME>/portfolio-site:latest
docker push <DOCKERHUB_USERNAME>/portfolio-site:v1.0.0
docker push <DOCKERHUB_USERNAME>/portfolio-site:latest
```
When prompted, use your Docker Hub username and access token (not your account password if token authentication is enabled). Verify the tags on the Docker Hub repository page.

### F. Test by pulling the published image
```powershell
docker logout
docker pull <DOCKERHUB_USERNAME>/portfolio-site:v1.0.0
docker rm -f portfolio-test
docker run -d --name portfolio-pulled -p 8080:80 <DOCKERHUB_USERNAME>/portfolio-site:v1.0.0
curl.exe -I http://localhost:8080
```
Open the browser again to confirm the pulled image works.

### Troubleshooting
- **Cannot connect to Docker daemon:** start Docker Desktop; check `docker info`.
- **Dockerfile not found:** run `dir` and confirm file is named exactly `Dockerfile`, not `Dockerfile.txt`.
- **Build context error:** run `docker build` from the folder containing Dockerfile.
- **Tag/push denied:** check username, repository spelling, and token permissions.
- **Port already allocated:** use another host port, e.g. `-p 8081:80`.

### Cleanup
```powershell
docker rm -f portfolio-pulled
docker rm -f portfolio-test
docker image rm portfolio-site:v1.0.0
```
Keep the Docker Hub image if you need to submit the assignment. Delete it from Docker Hub only if you are sure it is no longer required.

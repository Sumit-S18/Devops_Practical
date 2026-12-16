# Practical 14: Jenkins Deployment on AWS EC2 with Jenkins CI/CD Pipeline (GitHub → Jenkins → Docker → Nginx)

## 1. Objective

Install Jenkins and Docker on an Ubuntu EC2 instance. Configure a Jenkins Pipeline job that checks out a website from GitHub, builds a Docker image, pushes it to Docker Hub, and deploys the latest Nginx container.

**Automation flow**

```text
Developer edits website
        |
     git push
        v
   GitHub repository
        |
   Webhook or SCM polling
        v
       Jenkins
        |
    Git checkout
        |
   Docker image build
        |
   Docker Hub push
        |
 Stop/remove old container
        |
 Pull latest image
        |
 Run new Nginx container
        |
   Website updated
```

## 2. Prerequisites

- AWS account.
- GitHub account.
- Docker Hub account.
- Windows PC with Git and VS Code.
- Ubuntu 24.04 LTS EC2 instance.
- PEM key file for EC2 access.

### Recommended EC2 configuration

| Setting | Recommendation |
|---|---|
| AMI | Ubuntu 24.04 LTS |
| Instance type | t2.medium or a size with sufficient RAM |
| Storage | 20 GB or more |
| Key pair | Create and download PEM file |

A small instance may run out of memory when Jenkins and Docker build jobs run together. Choose an instance size appropriate for your lab and budget.

### Security group inbound rules

| Type | Port | Source | Purpose |
|---|---:|---|---|
| SSH | 22 | My IP | EC2 terminal access |
| Custom TCP | 8080 | My IP | Jenkins web interface |
| HTTP | 80 | 0.0.0.0/0 | Public website |

A GitHub webhook needs to reach Jenkins on port 8080. If you use a webhook, you must make Jenkins reachable from GitHub's webhook service. Do not expose an unsecured Jenkins dashboard to the entire internet. For a student lab, use **Poll SCM** instead if you cannot safely configure webhook access.

## 3. Connect to EC2

Open Windows PowerShell in the folder containing your PEM key:

```powershell
ssh -i ".\mykey.pem" ubuntu@<EC2-PUBLIC-IP>
```

Replace `mykey.pem` and `<EC2-PUBLIC-IP>` with your actual key filename and EC2 public IP.

All commands in Steps 4–8 are run in the EC2 Ubuntu terminal unless stated otherwise.

## 4. Update Ubuntu and install Java 21

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y fontconfig openjdk-21-jdk curl wget git
java -version
```

Jenkins requires a supported Java runtime. This guide uses Java 21.

## 5. Install Docker

```bash
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu
docker --version
```

Log out and reconnect so the Ubuntu user's new Docker group membership takes effect:

```bash
exit
```

Reconnect using the SSH command from Step 3, then test:

```bash
docker run hello-world
```

If this reports a permission error, reconnect or use `sudo docker run hello-world` for the test.

## 6. Install Jenkins LTS

Add the current Jenkins LTS repository signing key and repository:

```bash
sudo mkdir -p /etc/apt/keyrings

sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian-stable binary/ | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

sudo apt update
sudo apt install -y jenkins
```

Enable and start Jenkins:

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins --no-pager
```

Expected status: `active (running)`.

## 7. Unlock Jenkins in your browser

Get the initial admin password on EC2:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

On your PC, open:

```text
http://<EC2-PUBLIC-IP>:8080
```

1. Paste the initial admin password.
2. Select **Install suggested plugins**.
3. Create your Jenkins administrator account.
4. Complete the setup wizard.

## 8. Install required Jenkins plugins

From Jenkins Dashboard:

**Manage Jenkins → Plugins → Available plugins**

Install:

- Git
- GitHub
- Pipeline
- Docker Pipeline (optional for this guide, because the Jenkinsfile uses the Docker CLI directly)

Restart Jenkins if the plugin installer asks you to.

## 9. Give Jenkins permission to use Docker

The Jenkins service runs as the `jenkins` Linux user. Add it to the Docker group:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart docker
sudo systemctl restart jenkins
```

Verify:

```bash
groups jenkins
sudo -u jenkins docker version
```

The Docker version command should show client and server information without a permission error.

> **Security warning:** Membership in the Docker group grants root-equivalent control of the EC2 host. Use this approach only on a dedicated disposable lab instance. Do not use it on a shared or production server without an appropriately isolated build agent or a safer container-build design.

## 10. Create your GitHub project

On your PC, create a folder named `jenkins_CICD` with these files:

```text
jenkins_CICD/
├── index.html
├── Dockerfile
└── Jenkinsfile
```

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jenkins CI/CD Website</title>
</head>
<body>
    <h1>Welcome to Jenkins CI/CD Deployment!</h1>
    <p>Website deployed on AWS EC2 using Docker and Nginx.</p>
</body>
</html>
```

### `Dockerfile`

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Create a GitHub repository named `jenkins_CICD` and push these files to the `main` branch.

PowerShell commands from inside the local `jenkins_CICD` folder:

```powershell
git init
git add .
git commit -m "Initial Jenkins CI-CD project"
git branch -M main
git remote add origin https://github.com/<YOUR-GITHUB-USERNAME>/jenkins_CICD.git
git push -u origin main
```

If the remote is already configured, do not add it again. Check it with `git remote -v`, then use `git add .`, `git commit` and `git push`.

## 11. Create Docker Hub repository

1. Sign in to Docker Hub.
2. Create a repository named `student-app`.
3. Create a Docker Hub access token.
4. Keep the username and token ready for Jenkins credentials.

The final image name will be:

```text
<YOUR-DOCKERHUB-USERNAME>/student-app
```

## 12. Add Docker Hub credentials in Jenkins

In Jenkins:

**Manage Jenkins → Credentials → System → Global credentials → Add Credentials**

Choose **Username with password**.

| Field | Value |
|---|---|
| Kind | Username with password |
| Username | Docker Hub username |
| Password | Docker Hub access token |
| ID | `dockerhub` |
| Description | Docker Hub credentials |

Save. The credential ID must be exactly `dockerhub` because the Jenkinsfile uses that ID.

If your GitHub repository is private, add a GitHub token credential too and select it in the Pipeline SCM configuration.

## 13. Create the Jenkinsfile

Create a file named exactly `Jenkinsfile` (capital J, no file extension) in the root of the GitHub repository.

Replace the username and repository URL placeholders before committing:

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = "YOUR_DOCKERHUB_USERNAME/student-app"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
                sh 'docker tag $IMAGE_NAME:$IMAGE_TAG $IMAGE_NAME:latest'
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push "$IMAGE_NAME:$IMAGE_TAG"
                        docker push "$IMAGE_NAME:latest"
                        docker logout
                    '''
                }
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker rm -f student-app || true
                    docker pull "$IMAGE_NAME:latest"
                    docker run -d                       --name student-app                       -p 80:80                       --restart unless-stopped                       "$IMAGE_NAME:latest"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    sleep 3
                    docker ps --filter name=student-app
                    curl -fsS http://127.0.0.1/
                '''
            }
        }
    }

    post {
        success {
            echo 'Jenkins CI/CD deployment completed successfully.'
        }
        failure {
            echo 'Pipeline failed. Check the Console Output.'
        }
    }
}
```

**Important:** Replace `YOUR_DOCKERHUB_USERNAME` with your actual Docker Hub username. The Jenkins credential ID remains `dockerhub`.

## 14. Configure a Jenkins Pipeline job

1. Open Jenkins Dashboard.
2. Click **New Item**.
3. Enter job name: `Student-CICD`.
4. Select **Pipeline** and click **OK**.
5. Scroll to the **Pipeline** section.
6. Set **Definition** to `Pipeline script from SCM`.
7. Set **SCM** to `Git`.
8. Repository URL:

   `https://github.com/<YOUR-GITHUB-USERNAME>/jenkins_CICD.git`

9. Branch Specifier: `*/main`
10. Script Path: `Jenkinsfile`
11. If the repository is private, select the GitHub credential.
12. Click **Save**.

## 15. Configure automatic triggering

You can use either a webhook or polling.

### Option A: GitHub webhook

Use this when GitHub can reach your Jenkins server.

In GitHub repository:

**Settings → Webhooks → Add webhook**

| Field | Value |
|---|---|
| Payload URL | `http://<EC2-PUBLIC-IP>:8080/github-webhook/` |
| Content type | `application/json` |
| Events | Just the push event |

Save the webhook.

In Jenkins job configuration → **Build Triggers**, enable:

**GitHub hook trigger for GITScm polling**

A webhook needs inbound connectivity from GitHub to Jenkins. Restrict access appropriately and do not expose the Jenkins UI without proper security controls.

### Option B: Poll SCM (simpler for a student lab)

If you do not want to configure a public webhook, open the Jenkins job → **Configure** → **Build Triggers** → enable **Poll SCM**.

Enter:

```text
H/5 * * * *
```

This checks the repository approximately every five minutes. It is not an instant trigger.

Use one trigger method for your lab unless you have a reason to enable both.

## 16. First deployment

1. Open the Jenkins job `Student-CICD`.
2. Click **Build Now**.
3. Open the running build.
4. Select **Console Output**.
5. Confirm that checkout, Docker build, Docker Hub push, deployment and verification stages complete successfully.

If you are using Poll SCM, a new push may take a few minutes to be detected.

Open the website:

```text
http://<EC2-PUBLIC-IP>
```

You should see the HTML page served by Nginx.

## 17. Test automatic deployment

Edit `index.html` on your PC:

```html
<h1>Welcome to Jenkins CI/CD Version 2</h1>
```

Commit and push:

```powershell
git add .
git commit -m "Update homepage"
git push origin main
```

Wait for the webhook or next Poll SCM check. Confirm a new Jenkins build succeeds, then refresh:

```text
http://<EC2-PUBLIC-IP>
```

The updated heading should appear.

## 18. Troubleshooting

| Problem | Check / fix |
|---|---|
| Jenkins page does not open | Check EC2 security group port 8080 and `sudo systemctl status jenkins` |
| Jenkins service fails | Run `sudo journalctl -u jenkins -n 100 --no-pager`; verify Java 21 |
| Initial password not found | Run `sudo systemctl status jenkins` and check `/var/lib/jenkins/secrets/initialAdminPassword` |
| Docker permission denied in build | Check `groups jenkins`, then restart Jenkins and verify `sudo -u jenkins docker ps` |
| Git checkout fails | Check repository URL, branch name and credentials for a private repository |
| Jenkinsfile not found | Ensure the filename is exactly `Jenkinsfile` and is at repository root |
| Docker Hub login fails | Check the Jenkins credential ID and use an access token |
| Port 80 is already in use | Run `sudo ss -ltnp | grep ':80'`; stop the conflicting service or container |
| Webhook does not trigger | Check GitHub webhook delivery, public reachability and Jenkins trigger setting |
| Polling does not trigger immediately | Wait for the next polling interval and confirm the job has Poll SCM enabled |

Useful commands on EC2:

```bash
sudo systemctl status jenkins --no-pager
sudo journalctl -u jenkins -n 100 --no-pager
sudo systemctl status docker --no-pager
sudo -u jenkins docker ps
sudo ss -ltnp
docker ps -a
docker images
```

## 19. Cleanup

Remove the deployed application container:

```bash
docker rm -f student-app
```

If you no longer need the lab, stop Jenkins:

```bash
sudo systemctl stop jenkins
```

Terminate the dedicated EC2 instance when finished. Check for unused EBS volumes and Elastic IPs. Do not delete Jenkins home if you need to keep job history or credentials.

## 20. Screenshots for practical submission

Capture:

1. EC2 instance running and security group rules.
2. Jenkins dashboard after setup.
3. Jenkins plugins installed.
4. Docker permission verification for the Jenkins user.
5. GitHub repository showing `index.html`, `Dockerfile` and `Jenkinsfile`.
6. Jenkins Pipeline job configuration.
7. Successful Jenkins build / Console Output.
8. Docker Hub repository showing the pushed image.
9. EC2 website at `http://<EC2-PUBLIC-IP>`.
10. Updated website after the second Git push.

---

## Corrections and important notes

- The PDF's automated installation script used the newer Jenkins signing key, while its manual instructions used an older key. This guide uses the current 2026 key for the Jenkins LTS repository.
- Jenkins now requires Java 21 or later for current releases. This guide installs Java 21 rather than Java 17.
- The Jenkins service must be restarted after adding it to the Docker group so the service process receives the new group membership.
- The Jenkinsfile logs in to Docker Hub using Jenkins credentials and `--password-stdin`; it does not hard-code a password.
- The job uses `checkout scm`, so the repository and branch configured in the job are used consistently.
- A GitHub webhook is not the same as Poll SCM. A webhook requires GitHub to reach Jenkins; Poll SCM periodically checks the repository.
- Docker group access is powerful and should only be used on an isolated learning instance.

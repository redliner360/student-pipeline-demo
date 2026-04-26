# Student Pipeline Demo

This is a fresh Docker + Jenkins demo project.

Project name:

```text
student-pipeline-demo
```

Docker image name:

```text
redliner240/student-pipeline-demo:v1
```

If `redliner240` is not your Docker Hub username, change it in `Jenkinsfile`.

## Run Locally First

Open PowerShell inside this folder:

```powershell
cd C:\Users\ullas\Desktop\b26\student-pipeline-demo
docker build -t student-pipeline-demo:v1 .
docker run --rm student-pipeline-demo:v1
```

Expected output:

```text
Hello from student-pipeline-demo running inside Docker!
```

## Push to GitHub

Create a new empty GitHub repository, then run:

```powershell
git init
git add .
git commit -m "Initial student pipeline demo"
git branch -M main
git remote add origin https://github.com/redliner240/student-pipeline-demo.git
git push -u origin main
```

Use your own GitHub repo URL if it is different.

## Jenkins Setup

In Jenkins, create a Docker Hub credential:

```text
ID: dockerhub-creds
Kind: Username with password
Username: your Docker Hub username
Password: your Docker Hub access token
```

Then create a Jenkins Pipeline job:

```text
New Item -> Pipeline
Definition -> Pipeline script from SCM
SCM -> Git
Repository URL -> your GitHub repository URL
Branch -> */main
Script Path -> Jenkinsfile
```

Run `Build Now`.

## Important

The Jenkinsfile logs in to Docker Hub before building the image. This is necessary because Docker must pull the base image `python:3.10-slim` before it can build your app image.

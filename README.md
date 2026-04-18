# Docker Static Site Deployment on AWS EC2

A production-style Docker deployment that provisions an AWS EC2 instance, bootstraps it with cloud-init to auto-install Docker, containerizes a static website using Nginx, and serves it publicly on port 80.

---

## What This Project Does

- Provisions an Ubuntu 24.04 LTS EC2 instance on AWS
- Uses cloud-init User Data to automatically install Docker on first boot (no manual installation)
- Clones a static website repository
- Builds a Docker image using Nginx Alpine as the base
- Runs the container mapped to port 80
- Serves the site publicly at http://<EC2-PUBLIC-IP>

---

## Architecture
Internet → EC2 Security Group (port 80) → EC2 Instance → Docker Container (Nginx:Alpine) → Static Site

---

## Prerequisites

- AWS account with EC2 access
- An existing EC2 key pair (.pem file)
- Git Bash or any SSH client on your local machine

---

## Step 1: Launch EC2 with Cloud-Init

Launch an Ubuntu 24.04 LTS EC2 instance (t2.micro) with the following Security Group rules:

| Port | Protocol | Source      | Purpose          |
|------|----------|-------------|------------------|
| 22   | TCP      | Your IP     | SSH access       |
| 80   | TCP      | 0.0.0.0/0   | Public HTTP access |

Paste the following cloud-init script into the User Data box under Advanced Details:

```yaml
#cloud-config
package_update: true
package_upgrade: true
packages:
  - apt-transport-https
  - ca-certificates
  - curl
  - gnupg
  - lsb-release

runcmd:
  - apt-get update -y
  - apt-get install -y docker.io
  - systemctl enable docker
  - systemctl start docker
  - usermod -aG docker ubuntu
```

---

## Step 2: Verify Docker Was Installed by Cloud-Init

SSH into the instance:

```bash
ssh -i "your-key.pem" ubuntu@<EC2-PUBLIC-IP>
```

Check the cloud-init log:

```bash
sudo cat /var/log/cloud-init-output.log | grep -A 5 "docker.io"
```

Verify Docker is running:

```bash
docker --version
docker ps
```

---

## Step 3: Clone the Repo and Create the Dockerfile

```bash
git clone https://github.com/MustaphaCloud/docker-static-site.git
cd docker-static-site
```

The Dockerfile is already included in this repo:

```dockerfile
FROM nginx:alpine
RUN rm -rf /usr/share/nginx/html/*
COPY . /usr/share/nginx/html
EXPOSE 80
```

---

## Step 4: Build the Docker Image

```bash
docker build -t static-site:latest .
```

Verify the image was created:

```bash
docker images
```

---

## Step 5: Run the Container

```bash
docker run -d --name static-site \
  -p 80:80 \
  --restart unless-stopped \
  static-site:latest
```

Confirm it is running:

```bash
docker ps
```

You should see port mapping `0.0.0.0:80->80/tcp` in the PORTS column.

---

## Step 6: Access the Site

Open your browser and go to:
http://<EC2-PUBLIC-IP>

The static site will load served by Nginx running inside the Docker container.

---

## Key Commands Reference

| Command | Purpose |
|---------|---------|
| `docker build -t static-site:latest .` | Build image from Dockerfile |
| `docker run -d -p 80:80 static-site:latest` | Run container on port 80 |
| `docker ps` | List running containers |
| `docker images` | List available images |
| `docker stop static-site` | Stop the container |
| `docker rm static-site` | Remove the container |
| `sudo cat /var/log/cloud-init-output.log` | Check cloud-init bootstrap log |

---

## Important Notes

- AWS EC2 public IPs change on stop/start. Use an Elastic IP for a permanent address.
- The `--restart unless-stopped` flag ensures the container restarts automatically after a VM reboot.
- Docker was installed via cloud-init (bootstrapping), not manually.

---

## Author

Mustapha Nurudeen | [GitHub](https://github.com/MustaphaCloud)

Part of the DevOps Micro Internship (DMI) Cohort-2 by Pravin Mishra.

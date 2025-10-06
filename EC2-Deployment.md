# EC2 Deployment

## Overview
This page documents how the Part 2 site (Dockerized with Nginx) is deployed on AWS EC2 and how to update it later.

- **Instance:** Ubuntu 22.04 LTS (64-bit x86), **t2.micro**
- **Elastic IP (static URL):** `http://34.205.208.149`
- **Docker image (live):** `sahil0708/static-site:v2` (multi-arch: amd64 + arm64)

---

## 1) Security Group (Inbound rules)
Create (or edit) a security group with:
- **HTTP** — TCP **80** — Source: `0.0.0.0/0` (and `::/0` for IPv6)
- **SSH** — TCP **22** — Source: **your IP** (or lab default)

> In the AWS Console: EC2 → **Security Groups** → Create / Edit inbound rules.

---

## 2) Launch EC2
EC2 → **Launch instances**:
- **Name:** `static-site-ec2`
- **AMI:** Ubuntu Server **22.04 LTS** (**64-bit x86**)
- **Instance type:** `t2.micro`
- **Key pair:** Any available (or EC2 Instance Connect)
- **Network settings:** Select the security group from step 1
- **(Optional) User data:** paste the script below to auto-install Docker and run the container on first boot

### User data (optional but recommended)
```bash
#!/bin/bash
set -e
apt-get update -y
apt-get install -y ca-certificates curl gnupg
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" > /etc/apt/sources.list.d/docker.list
apt-get update -y
apt-get install -y docker-ce docker-ce-cli containerd.io
systemctl enable --now docker

docker pull sahil0708/static-site:v2
docker run -d --restart unless-stopped -p 80:80 --name static-site sahil0708/static-site:v2
```

Launch the instance. Wait for **Status checks: 2/2**.

---

## 3) Associate Elastic IP (keeps URL stable)
EC2 → **Elastic IPs** → **Allocate** → **Associate** → pick your instance.
- Elastic IP used: **34.205.208.149**
- Public URL: `http://34.205.208.149`

---

## 4) Manual install (if you didn’t use user data)
Connect to the instance (EC2 Instance Connect or SSH), then run:

```bash
# Install Docker
sudo apt-get update -y
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null
sudo apt-get update -y
sudo apt-get install -y docker-ce docker-ce-cli containerd.io
sudo systemctl enable --now docker

# Run the container
sudo docker pull sahil0708/static-site:v2
sudo docker run -d --restart unless-stopped -p 80:80 --name static-site sahil0708/static-site:v2
```

---

## 5) Verify
On the instance:
```bash
sudo docker ps
curl -I http://localhost    # expect HTTP/1.1 200 OK
```
From your browser:
```
http://34.205.208.149
```

---

## 6) Update to a new version later
Build & push a new tag from your laptop (e.g., `v3`), then on EC2:

```bash
sudo docker pull sahil0708/static-site:v3
sudo docker rm -f static-site
sudo docker run -d --restart unless-stopped -p 80:80 --name static-site sahil0708/static-site:v3
```

---

## 7) Notes (Special Issues summary)
- **Reboot:** Container auto-restarts due to `--restart unless-stopped` (we captured `docker ps` + `curl -I` after reboot).
- **Stop/Start:** Public IP would change, but **Elastic IP** keeps the same URL.  
  To preserve machine state for later, create an **AMI** (EC2 → Actions → Image and templates → Create image).

---

## 8) Troubleshooting
- **Site works on EC2 but not externally:** check Security Group rule for TCP 80 and confirm Elastic IP is attached.
- **`/signin` 404 (SPA):** ensure your image includes an `nginx.conf` with:
  ```nginx
  location / { try_files $uri $uri/ /index.html; }
  ```
- **Pull error “no matching manifest for linux/amd64”:** rebuild & push a **multi-arch** image (`--platform linux/amd64,linux/arm64`).

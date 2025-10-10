Welcome to the PAWS-PIXELS-Part2 wiki!
# Part 2 – AWS EC2 + Docker (Static Site)

**Live URL:** http://34.205.208.149  
**Docker Hub:** https://hub.docker.com/r/sahil0708/static-site  
**Repository:** https://github.com/SahilPavaskar/PAWS-PIXELS-Part2

This project packages the Part 1 static site into a Docker image (Nginx) and deploys it on an Ubuntu EC2 instance. The container is multi-arch (amd64/arm64) and runs with `--restart unless-stopped`. An **Elastic IP** keeps the public URL stable.

## What’s inside
- `site/` — production build (index.html + assets)
- `DockerContainer/Dockerfile` — Nginx serving from `/usr/share/nginx/html`
- `DockerContainer/nginx.conf` — SPA fallback (routes like `/signin`)

## Quick links
- **EC2 instance:** Ubuntu 22.04 (x86), t2.micro  
- **Security Group:** HTTP 80 open to the internet; SSH 22 (your IP)  
- **AMI & Elastic IP:** documented on dedicated pages in this wiki

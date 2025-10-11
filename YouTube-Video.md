# YouTube Demo — Docker + AWS EC2 (Part 2)

**Video link :** https://youtu.be/dFiWHgvawKA?feature=shared

---

## Summary
This video demonstrates:
- Building the Docker image (`nginx:alpine`) with `nginx.conf` (mime.types + SPA fallback).
- Running the image locally and verifying **HTTP 200 OK**.
- Pushing the image to Docker Hub (`sahil0708/static-site:v6`).
- Launching an Ubuntu 22.04 **t2.micro** EC2 instance with **user-data** to install Docker and run the container on port 80.
- Verifying on the instance with `docker ps` and `curl -I http://localhost`.
- Special issues overview: reboot resilience (`--restart unless-stopped`), Stop/Start + **Elastic IP**, and AMI snapshot.


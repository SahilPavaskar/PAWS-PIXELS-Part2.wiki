# Special Issues — Stop/Start & Reboot

This page documents the two “special issues” and how they’re handled for the Part 2 deployment.

## 1) What happens when an instance stops?
**What happens**
- When an EC2 instance is **Stopped** and then **Started**, AWS assigns a **new public IP** (unless an Elastic IP is attached).
- Running processes stop; after Start, Docker can be relaunched (ours uses `--restart unless-stopped` once Docker is running).

**Mitigations**
- **Elastic IP:** keeps the same public address. We use **34.205.208.149**, so the URL stays stable.
- **AMI (snapshot):** EC2 → Actions → Image and templates → **Create image**. AMI stores the instance disk state so you can launch a new instance with Docker + config preinstalled.

**Evidence captured**
- AMI list shows `static-site-ami` with **Available** status.
- Instance details show **Elastic IP: 34.205.208.149**.

---

## 2) Reboot
**What happens**
- A **Reboot** restarts the OS; the Elastic IP typically remains the same.
- Our container is started with `--restart unless-stopped`, so it **auto-restarts** after reboot.

**Evidence captured**
- EC2 shell after reboot:
  - `docker ps` shows container **Up**.
  - `curl -I http://localhost` returns **HTTP/1.1 200 OK**.
- Browser loads **http://34.205.208.149** after reboot.

---

## Notes
- Security Group allows **HTTP 80** from the internet and **SSH 22** (from my IP).
- Image is **multi-arch** so it runs on EC2 x86 and Apple Silicon locally.

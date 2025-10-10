# Special Issues — Stop/Start & Reboot

This page documents the two “special issues” and how they’re handled for the Part 2 deployment.

## 1) What happens when an instance stops?
**What happens**
- The instance shuts down, but the EBS root volume is persisted and data on EBS stays.
- The temporary storage on host is cleared.
- When you start the instance again, AWS may move it to a different underlying host and you'll get a new public IP address unless an elastic IP is used. Docker can be relaunched (ours uses `--restart unless-stopped` once Docker is running).

**How to "freeze" or save the instance**
- AWS calls creating an Amazon Machine Image (AMI). This captures the following information:
1. OS Configuration
2. Application code and data on EBS root
3. Installed software

- **Step-1:** In the EC2 console, select your instance -> Actions -> Image -> Create image (AMI)
- **Step-2:** AWS takes snapshot of the volumes and stores the AMI metadata in your account this is backed by S3 internally.
- **Step-3:** You can launch another instance using that AMI later or share/copy the AMI to other regions as well.
- **Result:** Your instance is frozen at that point in time.

**Cost Involved**
Creating and storing an AMI costs you for the follwing:
1. EBS Snapshot Storage: Snapshots are stored in S3. Usually pay per GB-Month for the data that is stored.
2. S3 export: If you actually export the instance to S3 as a VM image you pay for S3 storage and transfer.
3. No compute cost: when the instance is stopped.
4. Elastic IP: Free if attached to a running instance.
Cost Example:
- EBS Snapshot: Approximately $0.05 per GB-month (this varies from region to region)
- 30 GB Snapshot: Approximately $1.50 per month.
- There will be no EC2 compute charges until instance is started.

**Mitigations**
- **Elastic IP:** keeps the same public address. We use **34.205.208.149**, so the URL stays stable.
- **AMI (snapshot):** EC2 → Actions → Image and templates → **Create image**. AMI stores the instance disk state so you can launch a new instance with Docker + config preinstalled.

**Evidence captured**
- AMI list shows `static-site-ami` with **Available** status.
- Instance details show **Elastic IP: 34.205.208.149**.

---

## 2) What happens when you reboot instance?
**What happens**
- On reboot, the private IP remains the same and the public IPv4 changes every time you stop/start.
- A **Reboot** restarts the OS; the Elastic IP typically remains the same.
- Our container is started with `--restart unless-stopped`, so it **auto-restarts** after reboot.

**Solution**
- An Elastic IP is a static public IPv4 that is allocated to an AWS account.
- This elastic IP can be associated with any instance or network interface.
- When you reboot or stop your instance, you can re-associate the same elastic IP. So, your public URL stays stable.
- DNS records can safely point to this single IP.

**Costs and Limits**
- When an elastic IP is attached to a running instance it is free.
- Charged only when: the elastic IP is allocated but not attached or you have more than one elastic IP per account.

**Learner's Lab**
- Learner lab environments allows you to create EC2 instance and AMIs.
- To avoid costs it is not allowed to allocate elastic IPs in learner's lab.
- So, one can use auto-assigned public IP but this will change on stop/start.
- For persistence in learner's lab rely on AMIs or EBS instead of static IPs.

**Evidence captured**
- EC2 shell after reboot:
  - `docker ps` shows container **Up**.
  - `curl -I http://localhost` returns **HTTP/1.1 200 OK**.
- Browser loads **http://34.205.208.149** after reboot.

---

## Notes
- Security Group allows **HTTP 80** from the internet and **SSH 22** (from my IP).
- Image is **multi-arch** so it runs on EC2 x86 and Apple Silicon locally.

# Deployed Site & Screenshots

**Live URL:** http://34.205.208.149

Use this page to show evidence that the site is live and working.

## Required screenshots (check as you add them)
- [X] Browser: Home page at **http://34.205.208.149**
<img width="1706" height="1034" alt="image" src="https://github.com/user-attachments/assets/7bbc470f-1b08-465c-834a-e914419f98c7" />

- [X] Browser: A JS/Bootstrap interaction (e.g., navbar toggle, modal, form)
<img width="1710" height="1030" alt="image" src="https://github.com/user-attachments/assets/294ef56c-7ec2-4e5e-8ab1-287f8783c6bb" />

- [X] Browser: Deep route (e.g., `/signin`) loading correctly
<img width="1710" height="1028" alt="image" src="https://github.com/user-attachments/assets/7b2e6bff-8cf2-4843-ac3b-6bc95cdaf82a" />

- [X] EC2 Console: Instance details (Ubuntu 22.04, t2.micro, Elastic IP shown)
<img width="1709" height="1031" alt="image" src="https://github.com/user-attachments/assets/d2917e4f-68a0-498f-9e01-cfdae414a497" />

- [X] EC2 Console: **Security Group** inbound rules (HTTP 80 open)
<img width="1710" height="1033" alt="image" src="https://github.com/user-attachments/assets/8e26f6b0-8c79-490a-844b-5f490dc5be98" />

- [X] EC2 shell: `docker ps` showing the running container
<img width="1333" height="280" alt="image" src="https://github.com/user-attachments/assets/3348d728-74e9-4d84-9c53-590c6493166c" />

- [X] EC2 shell: `curl -I http://localhost` showing `HTTP/1.1 200 OK`
<img width="1333" height="280" alt="image" src="https://github.com/user-attachments/assets/fb9958be-64d4-44b1-a723-497787e63a17" />

- [X] EC2 Console: Elastic IP allocation & association (34.205.208.149)
<img width="1586" height="767" alt="image" src="https://github.com/user-attachments/assets/b7b407bb-7a5c-4ad2-97c1-4283488e4d0e" />

- [X] AMI: Create image dialog (filled)
<img width="1705" height="993" alt="image" src="https://github.com/user-attachments/assets/759259d0-8c98-4785-9084-0bc5588634ca" />

- [X] AMI: Image list showing status (pending/available)
<img width="1706" height="985" alt="image" src="https://github.com/user-attachments/assets/7fa306a3-354d-4e9d-95bc-789d616d45ad" />

- [X] Special Issue: Reboot — confirmation dialog
<img width="827" height="217" alt="image" src="https://github.com/user-attachments/assets/9374de96-aafe-4deb-9417-4a89ea428b08" />

- [X] Special Issue: Reboot — site reachable after reboot
<img width="1695" height="1028" alt="image" src="https://github.com/user-attachments/assets/305215e4-5290-456a-9ee1-d4cb0341410b" />


## Commands used on EC2 (for the screenshots)
```bash
docker ps
curl -I http://localhost

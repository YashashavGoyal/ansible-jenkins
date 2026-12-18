# Ansible + Jenkins Integration

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_24_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)

Automated CI/CD configuration management pipeline using **Jenkins** (Controller + SSH Agent), **Ansible**, and **GitHub Webhooks** to provision and deploy an Nginx web page across a 3-node AWS EC2 lab environment.

> 📖 **Full Walkthrough:** See [GUIDE.md](GUIDE.md) for complete VM setup, SSH key configuration, Jenkins pipeline code, and step-by-step verification screenshots.

---

## Architecture

```mermaid
flowchart TD
    A["GitHub Repository<br/>playbook.yml + inventory.ini + ansible.cfg"] --> B["Jenkins Controller (VM 1)<br/>Pipeline Orchestration"]
    B -->|SSH Agent Connection| C["Jenkins Agent + Ansible Control Node (VM 2)<br/>Syntax Check → Run Playbook"]
    C -->|SSH| D["Target Server / Managed Node (VM 3)<br/>Nginx Installed & Web Page Deployed"]
```

## Lab Overview

| Role | VM | Stack | Ports |
| :--- | :--- | :--- | :--- |
| **Jenkins Controller** | **VM 1** | Jenkins + Java 21 | `22` (SSH), `8080` (Jenkins UI) |
| **Ansible Agent Node** | **VM 2** | Java 21 + Ansible | `22` (SSH from VM 1) |
| **Target Server** | **VM 3** | Ubuntu 24 LTS + Nginx | `22` (SSH from VM 2), `80` (HTTP) |

## Repository Structure

```text
├── README.md        # Project overview & architecture
├── GUIDE.md         # Complete step-by-step setup & verification guide
├── ansible.cfg      # Ansible defaults (inventory path, host key checking)
├── inventory.ini    # Target host inventory
├── playbook.yml     # Nginx installation & custom index.html deployment
└── img/             # Verification screenshots
```

## Result Preview

| Jenkins Webhook Pipeline Run | Deployed Nginx Page |
| :---: | :---: |
| ![Jenkins pipeline webhook run](img/09c-jenkins-pipeline-webhook-run-success.png) | ![Deployed Nginx page](img/13-browser-deployed-page.png) |

👉 **[Read the Full Step-by-Step Guide →](GUIDE.md)**

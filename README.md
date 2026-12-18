# Ansible + Jenkins Integration

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_24_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)

An end-to-end **CI/CD Configuration Management** project demonstrating how **Jenkins** orchestrates **Ansible** over a distributed **3-node AWS EC2** architecture. Whenever changes are pushed to GitHub, a webhook triggers Jenkins to delegate execution to a dedicated Linux SSH Agent (Ansible Control Node), validate the playbook syntax, provision **Nginx** on a target server, and verify the live HTTP response.

> 📖 **Full Step-by-Step Walkthrough:** Looking for complete VM setup commands, SSH key configuration, Jenkins UI screenshots, and webhook setup? See **[GUIDE.md](GUIDE.md)**.

---

## Architecture

```mermaid
flowchart TD
    A["GitHub Repository<br/>playbook.yml + inventory.ini + ansible.cfg"] --> B["Jenkins Controller (VM 1)<br/>Pipeline Orchestration"]
    B -->|SSH Agent Connection| C["Jenkins Agent + Ansible Control Node (VM 2)<br/>Syntax Check → Run Playbook"]
    C -->|SSH| D["Target Server / Managed Node (VM 3)<br/>Nginx Installed & Web Page Deployed"]
```

---

## Lab Infrastructure & Networking

| Role | Node | Software Installed | Security Group Ports |
| :--- | :--- | :--- | :--- |
| **Jenkins Controller** | **VM 1** | Jenkins + Java 21 | `22` (SSH), `8080` (Jenkins UI & GitHub Webhook) |
| **Ansible Agent Node** | **VM 2** | Java 21 + Ansible (`/usr/bin`) | `22` (SSH from VM 1) |
| **Target Managed Node** | **VM 3** | Ubuntu 24 LTS + Python + Nginx | `22` (SSH from VM 2), `80` (HTTP) |

---

## Pipeline Workflow (`Ansible-CICD`)

The Jenkins Declarative Pipeline runs on the dedicated agent (`label 'agent-linux'`) and executes five stages:

1. **Check Environment** — Verifies agent hostname, user context, and `ansible --version`.
2. **Git Checkout** — Pulls `ansible.cfg`, `inventory.ini`, and `playbook.yml` from `main`.
3. **Syntax Check** — Runs `ansible-playbook -i inventory.ini playbook.yml --syntax-check` before touching target servers.
4. **Deploy with Ansible** — Executes the playbook via the Jenkins Ansible Plugin (`ansiblePlaybook` step) using the `Ansible-Agent` tool configuration:
   - Updates `apt` cache (`cache_valid_time: 3600`)
   - Installs `nginx` and enables the `nginx` systemd service
   - Deploys a dynamic `/var/www/html/index.html` using Ansible facts (`ansible_hostname`, `ansible_default_ipv4.address`)
5. **Verify Deployment** — Runs an ad-hoc `ansible` `uri` module check against `http://localhost` on the target node to confirm Nginx serves HTTP 200.

---

## Key DevOps Concepts Demonstrated

- **Controller / Agent Separation:** Offloading Ansible execution from the Jenkins Controller (VM 1) to a dedicated SSH Agent (VM 2) using Jenkins SSH Credentials (`agent-ssh-key`).
- **Passwordless SSH Automation:** Key-based SSH authentication between Jenkins → Ansible Control Node → Managed Target Node without storing private keys in the repository.
- **Idempotent Infrastructure & App Deployment:** Using `ansible.builtin.apt`, `ansible.builtin.service`, and `ansible.builtin.copy` with Jinja2 host facts.
- **Event-Driven CI/CD:** Automated pipeline execution on `git push` via GitHub Webhooks (`/github-webhook/`).
- **Pre-Deploy Validation:** Enforcing `--syntax-check` and post-deploy `uri` health verification inside the pipeline.

---

## Quick Start (High-Level)

1. Provision 3 Ubuntu 24 LTS EC2 instances and configure Security Group rules for SSH (`22`), Jenkins (`8080`), and HTTP (`80`).
2. Install Java 21 + Ansible on **VM 2** and configure passwordless SSH to **VM 3**.
3. Connect **VM 2** as a Jenkins SSH Agent (`agent-linux`), install the **Ansible** plugin, and register the `Ansible-Agent` tool path (`/usr/bin`).
4. Create the `Ansible-CICD` Pipeline job, configure the GitHub Webhook, and push a change to `main` to trigger automated deployment.

> 👉 Follow **[GUIDE.md](GUIDE.md)** for the exact commands, Groovy pipeline script, and 13 verification screenshots.

---

## Repository Structure

```text
├── README.md        # Project overview, architecture & pipeline summary
├── GUIDE.md         # Complete step-by-step lab guide with all screenshots
├── ansible.cfg      # Ansible defaults (inventory path, host_key_checking=False)
├── inventory.ini    # Target host inventory ([webservers])
├── playbook.yml     # Nginx installation, service management & web page deployment
└── img/             # Step-by-step verification screenshots
```

---

## Result Preview

| Jenkins Webhook Pipeline Run | Deployed Nginx Page |
| :---: | :---: |
| ![Jenkins pipeline webhook run](img/09c-jenkins-pipeline-webhook-run-success.png) | ![Deployed Nginx page](img/13-browser-deployed-page.png) |

---

## Author

**Yashashav Goyal** — [@YashashavGoyal](https://github.com/YashashavGoyal)

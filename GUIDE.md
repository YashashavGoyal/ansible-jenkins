# Ansible + Jenkins Integration — Step-by-Step Guide

> ← [Back to Repository Overview](README.md)

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu_24_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)

> End-to-end CI/CD configuration management lab demonstrating automated Nginx web server provisioning and deployment across a 3-node AWS EC2 architecture using **Jenkins** (Controller + SSH Agent), **Ansible**, and **GitHub Webhooks**.

### Tech Stack & Highlights
- **CI/CD Orchestration:** Jenkins Declarative Pipeline + GitHub Webhook auto-triggers
- **Configuration Management:** Ansible (`ansible.cfg`, `inventory.ini`, `playbook.yml`) executed via Jenkins SSH Agent
- **Target Infrastructure:** 3 × Ubuntu 24 LTS VMs on AWS EC2 (Jenkins Controller, Ansible Control Node/Agent, Nginx Target Server)
- **Key Files:** `playbook.yml`, `inventory.ini`, `ansible.cfg`, `img/` (step-by-step verification screenshots)

---

## Integration Architecture

```mermaid
flowchart TD
    A["GitHub Repository<br/>playbook.yml + inventory.ini + ansible.cfg"] --> B["Jenkins Controller (VM 1)<br/>Pipeline Orchestration"]
    B -->|SSH Agent Connection| C["Jenkins Agent + Ansible Control Node (VM 2)<br/>Syntax Check → Run Playbook"]
    C -->|SSH| D["Target Server / Managed Node (VM 3)<br/>Nginx Installed & Web Page Deployed"]
```

---

## Lab Setup (3 Ubuntu 24 LTS VMs on AWS)

| Role | VM | What's Installed | Security Group Ports |
| :--- | :--- | :--- | :--- |
| **Jenkins Controller** | **VM 1** | Jenkins + Java 21 | `22` (SSH), `8080` (Jenkins UI) |
| **Ansible Agent Node** | **VM 2** | Java 21 + Ansible | `22` (SSH from VM 1) |
| **Target Server** | **VM 3** | SSH + Python *(built into Ubuntu)* | `22` (SSH from VM 2), `80` (HTTP) |

---

## Step 1. Prepare the Ansible Agent VM (VM 2)

SSH into **VM 2** and install **Java 21** (required for Jenkins Agent) and **Ansible**:

```bash
sudo apt update
sudo apt install -y openjdk-21-jre software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible
```

Verify both installations and check the Ansible binary directory:

```bash
java -version
ansible --version
which ansible-playbook
```

> **Note:** On Ubuntu, `ansible-playbook` is typically located in `/usr/bin`. You will need this directory path in Step 4.

![VM 2 Java and Ansible verification](img/01-vm2-ansible-version.png)

---

## Step 2. Configure Passwordless SSH from Ansible Agent (VM 2) to Target Server (VM 3)

On **VM 2**, generate an SSH key pair for the user that Jenkins will use to connect (e.g., `ubuntu`):

```bash
ssh-keygen -t rsa -b 4096 -C "ansible-agent@jenkins"
```

*(Press **Enter** for all prompts to leave the passphrase empty.)*

Copy the public key from **VM 2** to **VM 3** (replace `<VM3_PRIVATE_IP>` with VM 3's private IP):

```bash
ssh-copy-id ubuntu@<VM3_PRIVATE_IP>
```

> **Tip (AWS EC2):** If `ssh-copy-id` fails because password authentication is disabled on EC2, copy the contents of `~/.ssh/id_rsa.pub` from **VM 2** and append it to `~/.ssh/authorized_keys` on **VM 3**.

Test passwordless SSH from **VM 2** to **VM 3**:

```bash
ssh ubuntu@<VM3_PRIVATE_IP> "hostname && uptime"
```

![Passwordless SSH from VM 2 to VM 3](img/02-vm2-ssh-to-vm3.png)

---

## Step 3. Connect VM 2 as a Jenkins Agent

### 3.1 Add VM 2 SSH Credentials in Jenkins

1. Open **Jenkins Dashboard** (`http://<VM1_PUBLIC_IP>:8080`).
2. Go to **Manage Jenkins** → **Credentials** → **System** → **Global credentials (unrestricted)**.
3. Click **Add Credentials**.

Configure:

| Field | Value |
| :--- | :--- |
| Kind | `SSH Username with private key` |
| ID | `ansible-agent-ssh` |
| Username | `ubuntu` |
| Private Key | Select **Enter directly** → paste the `.pem` key used to SSH into VM 2 |

4. Click **Create**.

![Jenkins SSH credentials created](img/03-jenkins-credentials.png)

### 3.2 Add VM 2 as a Jenkins Node

1. Go to **Manage Jenkins** → **Nodes**.
2. Click **New Node**.
3. Enter Node name: `agent-linux`.
4. Select **Permanent Agent** and click **Create**.

Configure:

| Field | Value |
| :--- | :--- |
| Remote root directory | `/home/ubuntu/jenkins-agent` |
| Labels | `agent-linux` |
| Usage | `Use this node as much as possible` |
| Launch method | `Launch agents via SSH` |
| Host | `<VM2_PRIVATE_IP>` |
| Credentials | `ubuntu (ansible-agent-ssh)` |
| Host Key Verification Strategy | `Non verifying Verification Strategy` |

5. Click **Save**.
6. Click on `agent-linux` in the Nodes list and verify it shows **Agent successfully connected and online**.

![Jenkins agent-linux node online](img/04-jenkins-node-online.png)

---

## Step 4. Install and Configure the Ansible Plugin in Jenkins

### 4.1 Install the Ansible Plugin

1. Open **Jenkins Dashboard**.
2. Go to **Manage Jenkins** → **Plugins** → **Available plugins**.
3. Search for **Ansible**.
4. Check **Ansible** and click **Install**.

![Jenkins Ansible plugin installed](img/05-jenkins-ansible-plugin.png)

### 4.2 Configure Ansible Tool in Jenkins

1. Go to **Manage Jenkins** → **Tools**.
2. Scroll down to **Ansible installations**.
3. Click **Add Ansible**.

Configure:

| Field | Value |
| :--- | :--- |
| Name | `Ansible-Agent` |
| Path to ansible executables directory | `/usr/bin` |

4. Click **Save**.

> **Note:** On Ubuntu, verify the directory using `dirname $(readlink -f $(which ansible-playbook))`. Use the directory (`/usr/bin`), not the executable file path.

---

## Step 5. Create an Ansible Project

On your local machine (or VM 2), create a new project directory:

```bash
mkdir ansible-jenkins-demo
cd ansible-jenkins-demo
```

### 5.1 Create `ansible.cfg`

```ini
[defaults]
inventory = inventory.ini
host_key_checking = False
retry_files_enabled = False
```

### 5.2 Create `inventory.ini`

Replace `<VM3_PRIVATE_IP>` with **VM 3**'s private IP:

```ini
[webservers]
target1 ansible_host=<VM3_PRIVATE_IP> ansible_user=ubuntu
```

### 5.3 Create `playbook.yml`

This playbook updates `apt`, installs **Nginx**, ensures it is running, and deploys a custom web page:

```yaml
---
- name: Deploy Web Server via Jenkins and Ansible
  hosts: webservers
  become: true

  tasks:
    - name: Update apt cache
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600

    - name: Install Nginx
      ansible.builtin.apt:
        name: nginx
        state: present

    - name: Ensure Nginx service is started and enabled
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

    - name: Deploy custom index.html
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        mode: "0644"
        content: |
          <!DOCTYPE html>
          <html>
            <head><title>Jenkins + Ansible</title></head>
            <body style="font-family: sans-serif; text-align: center; margin-top: 60px;">
              <h1>Deployed by Jenkins + Ansible!</h1>
              <p>Server: {{ ansible_hostname }} ({{ ansible_default_ipv4.address | default('localhost') }})</p>
            </body>
          </html>
```

### 5.4 Test Connectivity from VM 2 (Sanity Check)

```bash
ansible all -i inventory.ini -m ping
```

![Ansible ping pong sanity check](img/07-ansible-ping-pong.png)

---

## Step 6. Push Project to GitHub

Push `ansible.cfg`, `inventory.ini`, and `playbook.yml` to your GitHub repository:

```bash
git init
git add .
git commit -m "Initial Ansible playbook and inventory"
git branch -M main
git remote add origin https://github.com/<USERNAME>/ansible-jenkins-demo.git
git push -u origin main
```

Replace `<USERNAME>` with your actual GitHub username.

> **Security Note:** It is safe to push `inventory.ini` when it only contains a private IP and username (`ubuntu`). **Never** commit SSH private keys (`.pem` / `id_rsa`) or passwords to GitHub.

---

## Step 7. Create Jenkins Pipeline & Configure GitHub Webhook

### 7.1 Create the Pipeline Job

1. Open **Jenkins Dashboard**.
2. Click **New Item**.
3. Enter name: `Ansible-CICD`.
4. Select **Pipeline** and click **OK**.
5. In the left sidebar (or by scrolling down), click **Triggers** and check **GitHub hook trigger for GITScm polling**.
6. Click **Pipeline** in the left sidebar (or scroll down to the **Pipeline** section).
7. Under **Definition**, ensure **Pipeline script** is selected.
8. Paste this pipeline into the **Script** box (replace `<USERNAME>` with your GitHub username):

```groovy
pipeline {
    agent {
        label 'agent-linux'
    }

    stages {
        stage('Check Environment') {
            steps {
                sh '''
                    hostname
                    whoami
                    ansible --version
                '''
            }
        }

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/<USERNAME>/ansible-jenkins-demo.git'
            }
        }

        stage('Syntax Check') {
            steps {
                sh 'ansible-playbook -i inventory.ini playbook.yml --syntax-check'
            }
        }

        stage('Deploy with Ansible') {
            steps {
                ansiblePlaybook(
                    installation: 'Ansible-Agent',
                    inventory: 'inventory.ini',
                    playbook: 'playbook.yml',
                    colorized: true
                )
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    ansible webservers -i inventory.ini -m uri -a "url=http://localhost return_content=yes"
                '''
            }
        }
    }
}
```

9. Click **Save**.

![Jenkins pipeline configuration](img/09-jenkins-pipeline-config.png)

### 7.2 Add Webhook in GitHub

1. Open your `ansible-jenkins-demo` repository on **GitHub**.
2. Go to **Settings** → **Webhooks** → **Add webhook**.

Configure:

| Field | Value |
| :--- | :--- |
| Payload URL | `http://<VM1_PUBLIC_IP>:8080/github-webhook/` |
| Content type | `application/json` |
| Secret | *(Leave blank for lab/demo, or set a shared secret — see note below)* |
| Which events would you like to trigger this webhook? | `Just the push event` |
| Active | Checked |

3. Click **Add webhook**.

> **Note on Webhook Secret (Optional):** Leaving **Secret** blank works out of the box. If you want to secure the webhook in production, enter a secret in GitHub, add it in Jenkins under **Manage Jenkins → Credentials** as **Secret text**, and select it under **Manage Jenkins → System → GitHub → Advanced → Shared secret**.

> **Important:** Make sure **VM 1's Security Group** allows inbound traffic on port `8080` from `0.0.0.0/0` (or GitHub webhook IPs) so GitHub can reach `http://<VM1_PUBLIC_IP>:8080/github-webhook/`. Also, run the pipeline once manually (**Build Now**) first so Jenkins registers the GitHub repository URL for future webhook triggers.

![GitHub webhook delivery successful](img/10-github-webhook-ok.png)

---

## Step 8. Run the Pipeline and Verify

1. Run **Build Now** once on `Ansible-CICD` so Jenkins executes the pipeline and registers the GitHub repository URL.

![First manual pipeline run](img/09a-jenkins-pipeline-first-run.png)

2. Test the webhook by making a small edit to `playbook.yml` and running `git push` — Jenkins will automatically trigger the next build.

![Webhook-triggered pipeline run succeeded](img/09c-jenkins-pipeline-webhook-run-success.png)

3. Open `http://<VM3_PUBLIC_IP>` in your browser to see the deployed web page.

![Browser showing deployed Nginx page](img/13-browser-deployed-page.png)

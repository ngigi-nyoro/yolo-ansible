# YOLO E-Commerce Application — Automated Deployment with Ansible & Vagrant

## Overview

This project demonstrates **automated deployment of a containerized three-tier e-commerce application** using **Ansible** and **Vagrant**.  
It showcases the **Infrastructure-as-Code (IaC)** approach to provision and configure a consistent, reproducible environment.

### Objectives
- Automate setup of a three-tier architecture (Frontend, Backend, Database)
- Implement **Ansible roles** for modular configuration
- Use **Vagrant** to manage a virtualized environment
- Demonstrate **idempotent deployments**
- Apply **DevOps best practices** for containerized systems

---

## Architecture

### System Components
| Tier | Technology | Purpose |
|------|-------------|----------|
| Frontend | React (Dockerized) | User interface |
| Backend | Node.js + Express | Business logic & API |
| Database | MongoDB | Persistent data store |

### Network Topology

```
Host Machine (Vagrant)
└── Ubuntu 20.04 VM (yolo-server)
    ├── MongoDB  (172.30.0.10:27017)
    ├── Backend  (172.30.0.20:5000)
    └── Frontend (172.30.0.30:3000)
```

- **Network:** `yolo-network` (`172.30.0.0/16`)
- **Persistent data:** `/opt/yolo-data/mongodb`
- **Port forwarding:**  
  - `localhost:3001 → frontend`  
  - `localhost:5001 → backend`  
  - `localhost:27018 → mongodb`

---

## Technologies Used

- **Ansible** — Configuration management and deployment
- **Vagrant** — Virtual machine orchestration
- **Docker & Docker Compose** — Container runtime
- **Ubuntu 20.04** — Guest OS
- **GitHub** — Version control and CI/CD integration

---

## Project Structure

```
yolo/
├── playbook.yml               # Main Ansible playbook
├── Vagrantfile                # Vagrant configuration
├── group_vars/
│   └── all.yml                # Global variables
├── roles/
│   ├── docker/                # Docker installation & setup
│   ├── mongodb/               # Database deployment
│   ├── backend/               # Node.js API server deployment
│   └── frontend/              # React app deployment
├── images/                    # Screenshots for documentation
├── explanation.md             # Detailed technical report
└── README.md                  # Project overview
```

---

## Setup Instructions

### 1. Prerequisites
Ensure the following tools are installed on your host machine:
- [Vagrant](https://developer.hashicorp.com/vagrant/downloads)
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- [Ansible](https://docs.ansible.com/ansible/latest/installation_guide/)

### 2. Clone the Project
```bash
git clone https://github.com/ngigi-nyoro/yolo-ansible.git
cd yolo-ansible
```

### 3. Start the Virtual Machine
```bash
vagrant up
```
> This creates an Ubuntu VM (`yolo-server`) and sets up SSH access for Ansible.

### 4. Verify SSH Connectivity
```bash
vagrant ssh
```
If successful, exit the VM (`exit`) and continue.

### 5. Run the Ansible Playbook
```bash
ansible-playbook playbook.yml
```

Use tags to run specific roles:
```bash
ansible-playbook playbook.yml --tags "docker"
ansible-playbook playbook.yml --tags "database"
ansible-playbook playbook.yml --tags "api,web"
```

---

## Testing & Verification

### Accessing the Services

| Service | URL | Expected Output |
|----------|-----|----------------|
| Frontend | http://localhost:3001 | React app home page |
| Backend API | http://localhost:5001/api/products | JSON response |
| MongoDB | localhost:27018 | Active database connection |

### Screenshots
| Test | Screenshot |
|------|-------------|
| Containers Running | ![Containers](images/1.png) |
| Backend API Test | ![Backend API Test](images/2.png) |
| Frontend Test | ![Frontend Test](images/3.png) |

---

## Ansible Role Execution Order

| Order | Role | Purpose |
|--------|------|----------|
| 1 | `docker` | Installs Docker & Compose |
| 2 | `mongodb` | Sets up database container |
| 3 | `backend` | Deploys API service |
| 4 | `frontend` | Deploys user interface |

---

## Key Learnings

- Infrastructure automation ensures repeatability and reliability  
- Role-based Ansible structure simplifies maintenance  
- Containerization decouples dependencies  
- Vagrant provides a safe, reproducible test environment

---

## License

This project is for educational purposes under the [MIT License](LICENSE).

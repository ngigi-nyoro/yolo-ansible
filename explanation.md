
# YOLO E-Commerce Application — Project Explanation

## Introduction

This document explains my **YOLO E-Commerce Application** project. The project focuses on **automating the deployment** of a **three-tier e-commerce system** using **Ansible** and **Vagrant**.

The goal was to apply **Infrastructure-as-Code (IaC)** principles - meaning the entire environment setup, from the database to the web interface, is automated and repeatable.

---

## Project Overview

### What the Project Does

The system deploys:
1. **MongoDB** - the database.
2. **Node.js/Express Backend** - handles the API and business logic.
3. **React Frontend** - what the user interacts with.

All of these run inside **Docker containers**, and I'm using **Ansible** to automate their setup and deployment inside a **Vagrant-managed Ubuntu VM**.

---

## System Architecture

Here’s a simple diagram showing how everything fits together:

```
┌──────────────────────────────────────────────┐
│        Host Machine (via Vagrant)            │
│  ┌────────────────────────────────────────┐  │
│  │ Ubuntu 20.04 VM (yolo-server)          │  │
│  │                                        │  │
│  │ ┌────────────────────────────────────┐ │  │
│  │ │ Docker Network (yolo-network)      │ │  │
│  │ │ Subnet: 172.30.0.0/16              │ │  │
│  │ │                                    │ │  │
│  │ │ MongoDB   → 172.30.0.10:27017      │ │  │
│  │ │ Backend   → 172.30.0.20:5000       │ │  │
│  │ │ Frontend  → 172.30.0.30:3000       │ │  │
│  │ └────────────────────────────────────┘ │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
Ports Forwarded to Host: **3001, 5001, 27018**
```

In short:
- The **frontend** talks to the **backend**,  
- The **backend** talks to **MongoDB**,  
- Everything runs inside one clean VM environment.

---

## laybook Execution Order (and Why)

I used **Ansible roles** to organize deployment steps.  
Each role is like a stage in a pipeline - one depends on the other.

| Order | Role | Description |
|:--:|:--|:--|
| 1 | **Docker** | Installs Docker and prepares the environment. |
| 2 | **MongoDB** | Sets up the database with persistent storage. |
| 3 | **Backend** | Deploys the Node.js API that talks to MongoDB. |
| 4 | **Frontend** | Deploys the React app that interacts with the API. |

---

## Detailed Breakdown of Each Role

### 1. Docker Role

**Purpose:**  
Sets up the Docker environment which everything else relies on.

**Why it comes first:**  
Without Docker, no containers can run - so this is the foundation.

**Key Ansible Modules:**
- `apt`, `apt_key`, `apt_repository` - Installs Docker packages
- `get_url` - Downloads Docker Compose
- `user` – Adds the `vagrant` user to the docker group
- `systemd` – Enables and starts Docker service

**Variables:**
```yaml
docker_packages: [docker-ce, docker-ce-cli, containerd.io]
docker_compose_version: v2.20.0
docker_users: [vagrant]
```

**Tags:** `docker`, `setup`

---

### 2. MongoDB Role

**Purpose:**  
Launches a MongoDB container for storing e-commerce data.

**Why it’s second:**  
The backend needs the database connection ready before it can start.

**Key Tasks:**
- Create persistent data folders
- Create a Docker network (`yolo-network`)
- Run a MongoDB container with a **static IP**

**Variables:**
```yaml
mongodb_container_name: mongo
mongodb_network_ip: 172.30.0.10
mongodb_data_path: /opt/yolo-data/mongodb
mongodb_port: 27017
```

**Persistence Strategy:**  
Data is stored on the host (`/opt/yolo-data/mongodb`) so it remains even after the container restarts.

**Tags:** `mongodb`, `database`, `persistence`

---

### 3. Backend Role

**Purpose:**  
Deploys the **Node.js/Express API**, which connects to MongoDB.

**Why it’s third:**  
The backend relies on a running MongoDB instance.

**Key Modules:**
- `community.docker.docker_image`
- `community.docker.docker_container`
- `uri` – For API health checks

**Variables:**
```yaml
backend_container_name: backend
backend_network_ip: 172.30.0.20
backend_image: nyorojnr/yolo-backend:v1.0.0
backend_port: 5000
backend_mongodb_uri: mongodb://172.30.0.10:27017/yolomy
```

**Environment Variables:**
- `MONGODB_URI` connects to MongoDB  
- `NODE_ENV` set to `production` for optimization

**Tags:** `backend`, `api`

---

### 4. Frontend Role

**Purpose:**  
Deploys the React app that users interact with.

**Why last:**  
It depends on the backend being up and running.

**Key Modules:**
- `community.docker.docker_image`
- `community.docker.docker_container`
- `uri` – Verify frontend accessibility

**Variables:**
```yaml
frontend_container_name: client
frontend_network_ip: 172.30.0.30
frontend_image: nyorojnr/yolo-client:v1.0.0
frontend_port: 3000
frontend_api_url: http://172.30.0.20:5000
```

**Environment Variables:**
- `REACT_APP_API_URL` points to the backend API

**Tags:** `frontend`, `web`, `client`

---

## Ansible Best Practices I Followed

### 1. Variables Management

I used **global variables** (shared) and **role-specific variables** (local) to keep configuration clean.

**Global (`group_vars/all.yml`):**
```yaml
app_name: yolo-ecommerce
docker_network_name: yolo-network
mongodb_image: mongo:6.0
backend_image: nyorojnr/yolo-backend:v1.0.0
frontend_image: nyorojnr/yolo-client:v1.0.0
```

**Benefits:**
- Easier to update configurations  
- Avoids hardcoding values in tasks  
- Makes switching environments (dev/staging/prod) easy

---

### 2. Modular Roles

**Folder Structure:**
```
roles/
├── docker/
├── mongodb/
├── backend/
└── frontend/
```

**Why this matters:**
- Each role is reusable and self-contained  
- Makes troubleshooting easier  
- Encourages parallel development

---

### 3. Tags for Selective Execution

Tags help control which part of the system to deploy.

**Examples:**
```bash
# Run only Docker setup
ansible-playbook playbook.yml --tags "docker"

# Deploy only the backend API
ansible-playbook playbook.yml --tags "api"

# Deploy both backend and frontend
ansible-playbook playbook.yml --tags "api,web"
```

---

## Demo and Testing

After deploying the system, I tested it to ensure everything worked correctly:

### Steps I Followed

1. **Start Vagrant and Provision:**
   ```bash
   vagrant up
   ansible-playbook playbook.yml
   ```

2. **Verify Running Containers:**
   ```bash
   docker ps
   ```
   I confirmed that all three containers (`mongo`, `backend`, and `client`) were running.

3. **Check API Health:**
   ```bash
   curl http://localhost:5001/api/products
   ```
   The API returned a `200 OK` response confirming MongoDB connection success.

4. **Open Frontend in Browser:**
   - URL: `http://localhost:3001`
   - The React app loaded successfully and connected to the backend API.


Here are screenshots showing successful deployment and API tests:

### Containers Running
![Containers Running](images/1.png)

### Backend Test both on the virtual machine and my local machine
![Backend Test](images/2.png)

### Frontend Test both on the virtual machine and my local machine
![Frontend Test](images/3.png)

### Results

- The app deployed automatically and consistently.  
- Database data persisted after container restarts.  
- Frontend and backend communication worked seamlessly.

---

## Conclusion

In this project, I demonstrated how to:
- Automate multi-container deployment using Ansible and Vagrant  
- Implement clean IaC practices with modular roles and variables  
- Ensure reusability and maintainability for future projects  

---
---
---

# 🐳 Docker ITI Labs

> **Containerization | Networking | Automation** > A comprehensive collection of hands-on Docker labs completed during the ITI System Administration training, moving from fundamentals to production-ready deployments.

---

## 📌 Overview
This repository documents my journey through Docker, covering everything from core engine mechanics to complex multi-container orchestration. Each lab focuses on real-world scenarios like resource management, custom image building, and persistent storage.

---

## 📁 Repository Structure
```bash
Docker_ITI_labs/
├── Day 1/  # Docker Basics, Resource Limits & Cgroups
├── Day 2/  # Image Building, Networking & Volumes
└── Day 3/  # Private Registry & Docker Compose
```

---

## 🚀 Labs Breakdown

### [Day 1 — Docker Fundamentals](./Day%201)
Focuses on the Docker engine setup and how the Linux kernel manages container resources.
* **Installation:** Setting up Docker Engine on Ubuntu.
* **Resource Constraints:** Limiting containers to **70MB RAM** and **1 CPU core**.
* **Deep Dive:** Exploring `cgroups` and testing the **OOM (Out Of Memory) Killer** behavior using a "memory-eater" container.



### [Day 2 — Images & Networking](./Day%202)
Shifting focus to application packaging and container communication.
* **Custom Images:** Writing Dockerfiles for Python Flask applications.
* **Registry:** Pushing images to **Docker Hub**.
* **Networking:** Creating custom bridge networks with specific subnets (`10.0.0.0/8`).
* **Persistence:** Using Docker Volumes to persist data for Nginx web servers.



### [Day 3 — Advanced Deployment](./Day%203)
Moving toward orchestration and private infrastructure.
* **Private Registry:** Deploying and using a local insecure registry.
* **Orchestration:** Using **Docker Compose** to manage multi-container apps.
* **Stack Deployment:** Deploying a **WordPress + MySQL** stack with environment variables and persistent volumes.
* **Reverse Proxy:** (Bonus) Implementing Nginx as a proxy for Flask applications.



---

## 🛠 Tech Stack
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white)

---

## 📸 Proof of Work
Each lab directory includes an `/images` folder containing screenshots of:
* Terminal commands and container logs.
* Web interface confirmations (WordPress/Flask).
* Cgroup filesystem verification.

---

## ✅ Key Learning Outcomes
* Mastered **Dockerfile** optimization using Alpine-based images.
* Understood container isolation via **Namespaces and Cgroups**.
* Implemented **Data Persistence** strategies to prevent data loss on container restart.
* Simplified complex deployments using **Docker Compose**.

---

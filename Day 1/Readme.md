# Docker Lab #1

## 📌 Overview

This lab demonstrates the basic usage of **Docker containers**, including installing Docker, pulling images, running containers, applying resource limits, and exploring container control groups (cgroups).

The lab also includes a bonus task to simulate a container that consumes memory beyond its limit and observe the **Out Of Memory (OOM) Killer** behavior.

---

# 🧾 Lab Tasks

## Question #1 (10 Points)

* Create a GitHub account with your name
* Install Docker on your machine
* Pull **nginx:alpine** image
* Run nginx container in the background and specify container name
* Run **Apache container** with:

  * Memory limit **70 MB**
  * CPU limit **1 core**
* Check the **cgroup path** and memory limit value

---

## Question #2 (Bonus)

* Run an alpine container called **memory-eater**
* Limit memory to **50 MB**
* Disable swap memory
* Force container to consume more than **50 MB**
* Observe container killed by **OOM Killer**

---

# 🛠 Environment

* Ubuntu Linux
* Docker Engine
* Apache HTTP Server
* Nginx
* Alpine Linux

---

# ⚙️ Implementation Steps

---

# 1️⃣ Remove Conflicting Packages

Before installing Docker, remove any existing packages that may conflict with Docker installation.

![Remove conflicting packages](images/1%20-%20uninstall%20all%20conflicting%20packages.png)

### Command

```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done
```

---

# 2️⃣ Set Up Docker Repository

Add Docker's official repository and required dependencies.

![Docker repository setup](images/2%20-%20%20set%20up%20the%20Docker%20apt%20repository.png)

### Commands

```bash
sudo apt-get update
sudo apt-get install ca-certificates curl

sudo install -m 0755 -d /etc/apt/keyrings

sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc

sudo chmod a+r /etc/apt/keyrings/docker.asc
```

---

# 3️⃣ Install Docker Engine

Install the latest Docker version.

![Install docker](images/3%20-%20install%20the%20latest%20version.png)

### Command

```bash
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

# 4️⃣ Pull nginx:alpine Image

Download the nginx alpine image from Docker Hub.

![Pull nginx image](images/4%20-%20Pull%20nginx-alpine%20image%20on%20your%20machine.png)

### Command

```bash
docker pull nginx:alpine
```

---

### Image Layers Download

The image consists of multiple layers that Docker downloads.

![Nginx layers](images/4%20-%20Pull%20nginx-alpine%20image%20on%20your%20machine%201.png)

---

### Verify Image Locally

After pulling the image we can verify it using:

```bash
docker images
```

![Docker images](images/4%20-%20Pull%20nginx-alpine%20image%20on%20your%20machine%202.png)

---

# 5️⃣ Run Containers

## Run Apache Container with Resource Limits

Run a container using Apache HTTP server while limiting CPU and memory usage.

![Run container](images/5%20-%20%20run%20container.png)

### Command

```bash
docker run --cpus=1 --memory=70m httpd
```

This command limits the container to:

* **1 CPU core**
* **70 MB memory**

---

## Check Running Containers

Use the following command to list running containers.

```bash
docker ps
```

![Running containers](images/5%20-%20%20run%20container%201.png)

---

## Inspect cgroups Memory Limits

After running the container we check the cgroup path to verify the memory limit.

Example path:

```
/sys/fs/cgroup/system.slice/docker-<container-id>.scope/
```

Inside the directory we can check files like:

* `memory.max`
* `memory.current`

These files confirm the memory limit applied to the container.

![cgroups memory](images/5%20-%20%20run%20container%202.png)

---

# ⭐ Bonus Task — Memory Eater Container

Run an Alpine container that consumes more memory than the allowed limit.

![Memory eater container](images/6%20-%20memory-eater.png)

### Command

```bash
docker run --name memory-eater --memory=50m --memory-swap=50m -it alpine sh
```

Then inside the container run:

```bash
dd if=/dev/zero of=/dev/shm/test bs=5M count=100
```

This command continuously allocates memory until the container exceeds its limit.

---

# ⚠️ OOM Killer Result

When the container exceeds **50 MB memory**, the Linux kernel automatically terminates the process.

Output:

```
Killed
```

This confirms that the **Out Of Memory (OOM) Killer** stopped the container.

---

# ✅ Conclusion

In this lab we successfully:

* Installed Docker on Linux
* Pulled images from Docker Hub
* Ran containers with resource limits
* Explored container **cgroups**
* Simulated memory exhaustion
* Observed Docker behavior with **OOM Killer**

These concepts are essential when managing container resources in real production environments.

---

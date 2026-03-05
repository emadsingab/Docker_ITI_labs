# Docker Lab #2

## 📌 Overview

In this lab we practice building Docker images for a **Python Flask application**, running containers with memory limits, pushing images to **Docker Hub**, and working with **Docker Networking and Volumes**.

The lab is divided into two parts:

* **Part 1:** Build and publish a Flask Docker image.
* **Part 2:** Work with Docker networking and volumes using an Nginx container.

---

# 🧾 Lab Requirements

## Part 1

* Build a **Python Flask Docker image** called:

```
ITI-flask-lab2
```

From repository:

```
https://github.com/meldafrawi/basic-flask-app.git
```

Requirements:

* Base image should be **Ubuntu or Alpine**
* Run the container with **100MB memory limit**
* Publish port:

```
127.0.0.1:5000 → 80
```

* Create **Docker Hub account**
* Push the image to Docker Hub
* Provide the **Dockerfile**

---

# ⚙️ Part 1 — Implementation

---

# 1️⃣ Create the Dockerfile

The Dockerfile builds the Flask application image.

![Dockerfile](images/1%20-%20Dockerfile.png)

### Dockerfile Content

```dockerfile
FROM ubuntu:18.04

RUN apt update && apt install -y python3 python3-pip

WORKDIR /app

COPY . .

RUN pip3 install -r requirements.txt

EXPOSE 5000

CMD ["python3", "routes.py"]
```

This Dockerfile:

* Uses **Ubuntu 18.04** as base image
* Installs **Python3 and pip**
* Copies the application files
* Installs dependencies
* Runs the Flask application

---

# 2️⃣ Build the Docker Image

Build the image with the following command:

```bash
docker build -t emadsingab/iti-flask-lab2:v1.0 .
```

![Build Docker Image](images/2%20-%20build%20emadsingab%20iti-f1ask-1ab2.png)

This creates the image locally with the specified tag.

---

# 3️⃣ Run the Flask Container

Run the container with a **100MB memory limit**.

```bash
docker run -d -m 100m -p 80:5000 --name myflaskapp emadsingab/iti-flask-lab2:v1.0
```

This command:

* Runs container in **detached mode**
* Limits memory to **100MB**
* Maps **host port 80 → container port 5000**

---

# 4️⃣ Validate the Application

After running the container we verify that the Flask application works correctly from the browser.

![Flask validation](images/3%20-%20validation.png)

The application page confirms that the Flask container is running successfully.

---

# 5️⃣ Push Image to Docker Hub

Login and push the image to Docker Hub.

```bash
docker login
docker push emadsingab/iti-flask-lab2:v1.0
```

![Push Docker Image](images/4%20-%20Push%20the%20image.png)

Now the image is publicly available in Docker Hub.

---

# 🌐 Part 2 — Docker Networking

---

# 6️⃣ Create a Custom Network

Create a bridge network called:

```
iti-network
```

With subnet:

```
10.0.0.0/8
```

### Command

```bash
docker network create --driver bridge --subnet 10.0.0.0/8 iti-network
```

![Create Network](images/5%20-%20new%20network.png)

This network allows containers to communicate inside a custom Docker network.

---

# 📦 Create Docker Volume

Create a volume that will store the **index.html** file.

```bash
docker volume create webvol
```

![Create Volume](images/6%20-%20new%20volume.png)

This volume will persist data outside the container.

---

# 🚀 Run Nginx Container

Run an Nginx container connected to the custom network and using the created volume.

```bash
docker container run \
--name webserver-iti \
-d \
-v webvol:/usr/share/nginx/html \
--network iti-network \
-p 8080:80 \
nginx:alpine
```

![Run nginx container](images/7%20-%20Run%20the%20image%20nginx%20alpine.png)

This container:

* Uses **nginx:alpine**
* Connected to **iti-network**
* Uses volume **webvol**
* Publishes port **8080**

---

# ✏️ Modify the Index Page

Inside the volume we create a custom index page:

```
<h1>Lab 2 ITI - Emad Singab</h1>
```

![Modify index page](images/7%20-%20Run%20the%20image%20nginx%20alpine%201.png)

This ensures the container serves our custom HTML page.

---

# 🌍 Validate Web Server

Open the browser:

```
http://localhost:8080
```

The page should display:

```
Lab 2 ITI - Emad Singab
```

![Final result](images/8%20-%20Run%20the%20image%20nginx%20alpine.png)

---

# ✅ Conclusion

In this lab we learned how to:

* Build Docker images from **Dockerfile**
* Run containers with **memory limits**
* Push images to **Docker Hub**
* Create **Docker networks**
* Use **Docker volumes**
* Deploy a simple **Nginx web server**

These concepts are fundamental for deploying applications using Docker in real production environments.

---

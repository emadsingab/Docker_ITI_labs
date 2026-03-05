# Docker Lab #3

## 📌 Overview

In this lab we explore more advanced Docker concepts including:

* Running a **private Docker registry**
* Building and pushing custom images
* Using **Docker Compose** to deploy multi-container applications
* Running **WordPress with MySQL**
* Persisting database data using **Docker volumes**

The lab consists of **two main parts and a bonus task**.

---

# 🧾 Lab Tasks

## Part 1

1. Run an **insecure Docker registry** on the server.
2. Create a Docker image that installs **nginx based on alpine:latest**.
3. Push the created image to the **private registry**.

---

## Part 2

1. Create a **Docker Compose file** that runs:

   * WordPress container
   * MySQL database container
2. Mount MySQL data directory to the host.
3. Expose WordPress on **port 8080**.

---

## Bonus

1. Use the **Flask image created in Lab 2**.
2. Push it to the **private registry**.
3. Deploy it using **Docker Compose**.
4. Run **Nginx as a reverse proxy** in front of the Flask app.

---

# ⚙️ Implementation Steps

---

# 1️⃣ Run Private Docker Registry

Start a private Docker registry container.

```bash
docker run -d -p 5000:5000 --name registry registry:2
```

This container acts as a **local Docker image repository**.

![Private Registry Running](images/step1_registry_running.png)

We verify the container using:

```bash
docker ps
```

---

# 2️⃣ Create Nginx Alpine Image

Create a custom Docker image based on **Alpine Linux** and install **Nginx**.

![Build nginx image](images/step2_image_created.png)

### Example Dockerfile

```dockerfile
FROM alpine:latest

RUN apk update && apk add nginx

EXPOSE 80

ENTRYPOINT ["nginx", "-g", "daemon off;"]
```

Then build the image:

```bash
docker build -t localhost:5000/nginx-alpine:v1.0 .
```

This image will be stored in the **local registry**.

---

# 3️⃣ Push Image to Private Registry

Push the created image to the registry.

```bash
docker push localhost:5000/nginx-alpine:v1.0
```

![Push image](images/step3_push_image.png)

To verify available images in the registry:

```
http://<server-ip>:5000/v2/_catalog
```

---

# 4️⃣ Verify Docker Compose Installation

Check that Docker Compose is installed.

```bash
docker-compose --version
```

![Docker Compose version](images/step4_docker_compose_version.png)

Docker Compose allows running **multiple containers with one configuration file**.

---

# 5️⃣ Deploy WordPress using Docker Compose

Run the multi-container setup.

```bash
docker-compose up -d
```

![Docker compose up](images/step5_compose_up.png)

This command automatically pulls required images and starts the containers.

---

# 6️⃣ Verify Running Containers

Check running containers.

```bash
docker ps
```

![Containers running](images/step6_containers_running.png)

Two containers should be running:

* **mysql_db**
* **wordpress_app**

---

# 7️⃣ Access WordPress

Open the browser:

```
http://<server-ip>:8080
```

WordPress installation page should appear.

![WordPress running](images/step7_wordpress_running.png)

---

# 8️⃣ Persist MySQL Data Using Volume

The MySQL database uses a mounted volume:

```
./mysql-data:/var/lib/mysql
```

This ensures database files remain on the host machine even if containers are removed.

![MySQL volume](images/step8_mysql_volume.png)

---

# 📦 Example docker-compose.yml

```yaml
version: '3'

services:

  db:
    image: mysql:5.7
    container_name: mysql_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppass
    volumes:
      - ./mysql-data:/var/lib/mysql

  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    restart: always
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppass
      WORDPRESS_DB_NAME: wordpress
    depends_on:
      - db
```

---

# ✅ Conclusion

In this lab we learned how to:

* Deploy a **private Docker registry**
* Build and push custom Docker images
* Use **Docker Compose** for multi-container applications
* Deploy **WordPress + MySQL**
* Persist database data using **Docker volumes**
* Manage container orchestration using Compose

These skills are essential when building **production container environments**.

---

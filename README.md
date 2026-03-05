# Docker Labs Portfolio

This repository contains practical Docker labs demonstrating key concepts such as containerization, resource management, networking, image creation, private registries, and multi-container orchestration.

## Lab 1 – Docker Basics & Resource Management
- Installed and configured Docker Engine on a Linux environment.
- Deployed containers using official images such as `nginx:alpine` and `httpd`.
- Ran containers in the background and managed them using Docker CLI commands.
- Applied container resource limits including:
  - Memory limits
  - CPU core restrictions
- Explored how Docker uses **Linux cgroups** to enforce resource constraints.
- Verified memory and CPU limits by inspecting system files inside `/sys/fs/cgroup`.
- Performed a stress test by running a container with very limited memory.
- Triggered the **Linux Out Of Memory (OOM) Killer** to observe how the system terminates containers that exceed their memory allocation.

## Lab 2 – Custom Images & Docker Networking
- Built a custom Docker image for a **Python Flask web application**.
- Used `python:3.6-slim` as the base image in the Dockerfile.
- Deployed the application container with memory limits and port mapping to the host.
- Pushed the custom image to **Docker Hub** for public access and reuse.
- Created a custom Docker **bridge network** with a defined subnet.
- Connected multiple containers to the custom network to enable container communication.
- Deployed an **Nginx container** to serve web content.
- Used **Docker volumes** to mount a custom `index.html` file from the host machine.
- Verified network connectivity and container communication within the custom network.

## Lab 3 – Private Registry & Docker Compose
- Deployed a **local private Docker registry** running on `localhost:5000`.
- Built and tagged custom images locally.
- Pushed the images to the private registry for local storage and distribution.
- Learned how to manage container images in a controlled internal environment.
- Created a `docker-compose.yml` file to orchestrate multiple containers together.
- Deployed a **WordPress application connected to a MySQL 5.7 database**.
- Configured **persistent storage** using Docker volumes to store MySQL database data.
- Ensured data persistence even when containers are restarted or recreated.

## Bonus – Reverse Proxy Architecture
- Pushed the previously created Flask application image to the private registry.
- Created a Docker Compose setup including:
  - Flask application container
  - Nginx reverse proxy container
- Configured Nginx to forward incoming traffic from **port 80** to the Flask application.
- Demonstrated how reverse proxies are used in containerized architectures to manage and route traffic between services.

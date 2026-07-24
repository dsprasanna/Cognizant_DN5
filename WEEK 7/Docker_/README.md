# Docker Fundamentals

## Overview

This module introduced the fundamentals of **Docker** and containerization. It focused on understanding how Docker packages applications and their dependencies into lightweight, portable containers, enabling consistent execution across different environments.

The module also covered Docker architecture, core components, Docker commands, images, containers, volumes, networks, and the advantages of using containers in modern software development and deployment.

---

## Learning Objectives

By completing this module, I learned to:

- Understand the concept of containerization.
- Learn the architecture of Docker.
- Differentiate between Virtual Machines and Containers.
- Understand Docker Images and Containers.
- Create and manage Docker containers.
- Build custom Docker images using Dockerfiles.
- Work with Docker volumes and networks.
- Understand Docker Hub and image repositories.
- Learn Docker's role in DevOps and CI/CD pipelines.

---

## What is Docker?

Docker is an open-source containerization platform that allows developers to package applications along with their dependencies into lightweight, portable containers.

Unlike virtual machines, Docker containers share the host operating system kernel, making them faster, smaller, and more resource-efficient.

---

## Why Docker?

Docker solves several common software deployment challenges:

- Eliminates the "Works on My Machine" problem.
- Ensures consistency across development, testing, and production environments.
- Simplifies application deployment.
- Reduces resource consumption.
- Supports microservices architecture.
- Enables rapid application scaling.

---

## Virtual Machines vs Docker Containers

| Virtual Machines            | Docker Containers               |
| --------------------------- | ------------------------------- |
| Require a complete Guest OS | Share the host operating system |
| Larger in size              | Lightweight                     |
| Slower startup time         | Starts within seconds           |
| Higher resource consumption | Lower resource consumption      |
| Strong hardware isolation   | Process-level isolation         |

---

## Docker Architecture

Docker follows a client-server architecture.

```text
+---------------------+
|    Docker Client    |
+---------------------+
           |
           ▼
+---------------------+
|    Docker Engine    |
|---------------------|
| Images              |
| Containers          |
| Networks            |
| Volumes             |
+---------------------+
           |
           ▼
      Host Operating System
```

The Docker Client communicates with the Docker Engine, which manages images, containers, volumes, and networks.

---

## Docker Components

### Docker Engine

The core service responsible for creating and managing containers.

### Docker Images

Images are read-only templates that contain the application, runtime, libraries, dependencies, and configuration required to run a container.

### Docker Containers

Containers are running instances of Docker images.

### Docker Hub

Docker Hub is a cloud-based repository used to store and share Docker images.

### Dockerfile

A Dockerfile is a text file containing instructions for automatically building Docker images.

---

## Docker Workflow

```text
Dockerfile
      │
      ▼
Docker Image
      │
docker run
      ▼
Docker Container
```

---

## Common Docker Commands

### Download an Image

```bash
docker pull <image-name>
```

Example:

```bash
docker pull nginx
```

---

### List Images

```bash
docker images
```

---

### Run a Container

```bash
docker run <image-name>
```

Example:

```bash
docker run nginx
```

---

### List Running Containers

```bash
docker ps
```

---

### List All Containers

```bash
docker ps -a
```

---

### Stop a Container

```bash
docker stop <container-id>
```

---

### Remove a Container

```bash
docker rm <container-id>
```

---

### Remove an Image

```bash
docker rmi <image-name>
```

---

## Dockerfile Example

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0

WORKDIR /app

COPY . .

EXPOSE 80

ENTRYPOINT ["dotnet", "SampleApp.dll"]
```

---

## Docker Volumes

Docker volumes provide persistent storage for containers.

Benefits include:

- Data persistence
- Easy backup and restore
- Shared storage between containers
- Improved data management

---

## Docker Networks

Docker networks enable communication between containers.

Common network types include:

- Bridge Network
- Host Network
- None Network
- Overlay Network

---

## Docker Hub

Docker Hub is the default public registry for Docker images.

Features:

- Image storage
- Image versioning
- Public repositories
- Private repositories
- Easy image sharing

---

## Docker in DevOps

Docker plays an important role in modern DevOps practices by:

- Standardizing development environments
- Simplifying deployments
- Supporting CI/CD pipelines
- Enabling microservices
- Improving scalability
- Facilitating cloud-native application development

---

## Advantages of Docker

- Lightweight containers
- Faster application deployment
- Platform independence
- Easy scalability
- Better resource utilization
- Simplified dependency management
- Improved developer productivity
- Seamless integration with CI/CD pipelines

---

## Applications of Docker

Docker is widely used in:

- Web Application Development
- Cloud Computing
- Microservices Architecture
- DevOps Automation
- Continuous Integration & Deployment
- AI and Machine Learning Deployment
- Enterprise Software Development

---

## Key Concepts Learned

- Containerization
- Docker Architecture
- Docker Engine
- Docker Images
- Docker Containers
- Dockerfile
- Docker Hub
- Docker Volumes
- Docker Networks
- Docker CLI
- Container Lifecycle
- Docker and DevOps Integration

---

## Learning Outcome

After completing this module, I gained a solid understanding of Docker and containerization. I learned how Docker packages applications with their dependencies, simplifies deployment, improves consistency across environments, and supports modern DevOps workflows. I also became familiar with Docker images, containers, Dockerfiles, volumes, networks, and commonly used Docker commands.

---

## Conclusion

The Docker module provided a strong foundation in containerization technology and its role in modern software development. Understanding Docker has enhanced my knowledge of application deployment, environment consistency, and scalable software delivery, making it an essential skill for DevOps and cloud-native application development.

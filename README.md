# 🐳 Docker Projects

A collection of Dockerized applications built and deployed on AWS EC2. Each project demonstrates containerization using Docker and Docker Compose across different tech stacks.

---

## 📁 Projects

### 1. 💰 [Expenses-Tracker-WebApp](./Expenses-Tracker-WebApp)
A full-stack expense tracking web application built with **Spring Boot MVC** and **MySQL**, containerized with Docker Compose.

- **Tech Stack:** Java, Spring Boot, Spring Security, MySQL, Thymeleaf
- **Features:** User authentication, expense CRUD, category filtering
- **Run:**
  ```bash
  cd Expenses-Tracker-WebApp
  docker-compose up
  ```

---

### 2. 📝 [Django Notes App](./django-notes-app)
A full-stack notes application with a **Django REST API** backend and **React** frontend, served via **Nginx** reverse proxy.

- **Tech Stack:** Python, Django, Django REST Framework, React, Nginx, MySQL
- **Features:** Create, update, delete notes via REST API
- **Run:**
  ```bash
  cd django-notes-app
  docker-compose up
  ```

---

### 3. ☕ [Simple Java Docker](./simple-java-docker)
A minimal Java application containerized with Docker — great for learning the basics of writing a Dockerfile for Java apps.

- **Tech Stack:** Java
- **Run:**
  ```bash
  cd simple-java-docker
  docker build -t simple-java-app .
  docker run simple-java-app
  ```

---

### 4. 🐍 [Two-Tier Flask App](./two-tier-flask-app)
A two-tier architecture Flask web application with a **MySQL** database backend, with Kubernetes manifests included for EKS deployment.

- **Tech Stack:** Python, Flask, MySQL, Docker Compose, Kubernetes (EKS)
- **Features:** Two-tier architecture, K8s manifests, Jenkins CI/CD pipeline
- **Run:**
  ```bash
  cd two-tier-flask-app
  docker-compose up
  ```

---

## 🛠️ Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/ARPITPRAJAPATI/docker-projects.git
cd docker-projects

# Navigate to any project and run
cd <project-name>
docker-compose up
```

---

## 📌 Tech Stack Overview

| Project | Language | Database | Deployment |
|---|---|---|---|
| Expenses Tracker | Java / Spring Boot | MySQL | Docker Compose |
| Django Notes App | Python / Django | MySQL | Docker Compose + Nginx |
| Simple Java App | Java | - | Docker |
| Two-Tier Flask App | Python / Flask | MySQL | Docker Compose / K8s |

---

## 👤 Author

**Arpit Prajapati**  
GitHub: [@ARPITPRAJAPATI](https://github.com/ARPITPRAJAPATI)

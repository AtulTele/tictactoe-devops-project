# 🎮 Tic-Tac-Toe DevOps Project

A simple **Tic-Tac-Toe web game** containerized with Docker and deployed using Kubernetes, Helm, Ingress, and CI/CD automation.

This repository demonstrates how a basic frontend application can be transformed into a **production-style DevOps deployment pipeline**.

---

## Preview
![preview.png](./assets/preview.png?raw=true)

# 📌 Project Goal

The main goal of this project is to demonstrate practical DevOps skills including:

* Application containerization
* Kubernetes orchestration
* Helm packaging
* CI/CD automation
* Ingress-based application exposure

Although the application is simple, the **DevOps infrastructure reflects real-world production practices**.

---

# 🧰 Technology Stack

## Application

* HTML
* CSS
* JavaScript

## DevOps Tools

* Docker
* Kubernetes
* Helm
* NGINX Ingress Controller
* GitHub Actions
* Linux

---

# 🏗️ DevOps Architecture

Developer pushes code to GitHub

↓

GitHub Actions CI/CD Pipeline

↓

Docker Image Build

↓

Push Image to DockerHub

↓

Helm Deployment

↓

Kubernetes Cluster

↓

NGINX Ingress Controller

↓

Application accessible from Browser

---

# 📂 Project Structure

Tic-Tac-Toe/

│

├── index.html
├── script.js
├── style.css
├── Dockerfile

│

├── k8s/
│   ├── namespace.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml

│

├── tictactoe-chart/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/

│

└── .github/workflows/
└── cicd.yml

---

# 🐳 Docker Setup

## Build Docker Image

docker build -t tictactoe-app .

## Run Container

docker run -d -p 8080:80 tictactoe-app

## Access Application

http://localhost:8080

---

# ☸️ Kubernetes Deployment

## Create Namespace

kubectl create namespace tictactoe

## Deploy Resources

kubectl apply -f k8s/

## Verify Deployment

kubectl get all -n tictactoe

---

# 🌐 Access Application Locally

kubectl port-forward service/tictactoe-service 8080:80 -n tictactoe

Open Browser

http://localhost:8080

---

# 📦 Helm Deployment

## Install Helm Chart

helm install tictactoe ./tictactoe-chart -n tictactoe

## Check Helm Release

helm list -n tictactoe

---

# 🔄 CI/CD Pipeline

The project includes a CI/CD pipeline using GitHub Actions.

Pipeline Workflow:

1. Developer pushes code to GitHub
2. GitHub Actions builds Docker image
3. Docker image pushed to DockerHub
4. Helm deploys application to Kubernetes

This ensures automated build and deployment.

---

# 🧠 DevOps Concepts Demonstrated

This project demonstrates:

* Docker containerization
* Kubernetes deployments and services
* Ingress-based traffic routing
* Helm chart packaging
* CI/CD automation using GitHub Actions
* Application deployment automation

---

# 🙏 Credits

The original Tic-Tac-Toe frontend application was created by:

Rohit Yadav
https://github.com/rohityadav-sas/Tic-Tac-Toe

This repository extends the original project by implementing a **complete DevOps workflow and Kubernetes deployment**.

---

# 👨‍💻 Author

Atul Tele

DevOps Engineer | Cloud & Kubernetes Enthusiast

GitHub
https://github.com/AtulTele

LinkedIn
https://www.linkedin.com/in/atul-tele-421674196/

---

# ⭐ Support

If you found this project helpful, please give it a ⭐ on GitHub.

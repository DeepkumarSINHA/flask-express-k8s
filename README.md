# Flask Frontend & Express Backend on Kubernetes (Minikube)

## 📌 Project Overview
This project demonstrates deploying a Flask frontend and an Express backend
inside a local Kubernetes cluster using Minikube.

- Flask frontend is exposed using NodePort
- Express backend is exposed internally using ClusterIP
- Docker is used for containerization
- Kubernetes Deployments and Services manage the apps

---

## 🛠 Tech Stack
- Python (Flask)
- Node.js (Express)
- Docker
- Kubernetes
- Minikube

---

## 🚀 Steps to Run the Project

### 1. Start Minikube
```bash
minikube start --driver=docker

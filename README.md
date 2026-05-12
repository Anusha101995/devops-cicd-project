# DevOps CI/CD Project for Python Application

## Project Overview

This project demonstrates a complete DevOps CI/CD workflow for a Python application using:

- Git & GitHub
- Terraform
- Ansible
- Docker
- Kubernetes
- Jenkins

---

## Project Structure

```text
devops-cicd-project/
│
├── ansible/
│   ├── inventory
│   └── playbook.yml
│
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── output.tf
│
├── Dockerfile
├── deployment.yaml
├── service.yaml
├── requirements.txt
└── README.md
## Deployment Commands

### Build Docker Image

docker build -t python-app .

### Run Container

docker run -d -p 5000:5000 python-app

### Kubernetes Deployment

kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

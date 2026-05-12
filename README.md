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



---

# Kubernetes Deployment

This project uses Kubernetes to deploy the Python application.

## Kubernetes Files

### deployment.yaml

This file is used to:
- Create Pods
- Manage replicas
- Deploy the Python application container

### service.yaml

This file is used to:
- Expose the application
- Provide network access to the application
- Allow external traffic

---

# Kubernetes Architecture

GitHub → Jenkins → Docker → Kubernetes Cluster → Python Application

---

# Kubernetes Deployment Steps

## Step 1: Create Deployment

kubectl apply -f deployment.yaml

## Step 2: Create Service

kubectl apply -f service.yaml

---

# Verify Deployment

## Check Pods

kubectl get pods

## Check Services

kubectl get svc

## Check Deployments

kubectl get deployments

---

# Delete Kubernetes Resources

## Delete Deployment

kubectl delete -f deployment.yaml

## Delete Service

kubectl delete -f service.yaml

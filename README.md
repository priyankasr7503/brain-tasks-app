# Brain Tasks App - DevOps Project

## Project Overview
This project demonstrates end-to-end DevOps implementation for a React application using Docker, Jenkins, Kubernetes, GitHub, and AWS basics.

## Technologies Used
- React
- Docker
- Jenkins
- Kubernetes
- Minikube
- GitHub
- AWS EKS Basics

## Features
- Dockerized React application
- CI/CD pipeline using Jenkins
- Kubernetes Deployment and Service YAML files
- Local Kubernetes deployment using Minikube
- GitHub integration

## Project Workflow
1. Source code pushed to GitHub
2. Jenkins pipeline triggered
3. Docker image built
4. Docker image pushed to DockerHub
5. Kubernetes deployment created
6. Application exposed using Kubernetes service

## Docker Commands
## Docker Commands

### Build Docker Image
```bash
docker build -t brain-tasks-app .
```

### Run Docker Container
```bash
docker run -p 3000:80 brain-tasks-app
```

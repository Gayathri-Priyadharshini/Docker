# End-to-End CI/CD Pipeline for a Django Application

## Project Overview

This project demonstrates an end-to-end CI/CD pipeline using Jenkins for a containerized Django application deployed on AWS EC2.

The pipeline automatically builds Docker images, publishes them to Docker Hub, and deploys the latest application version to a separate EC2 server using Docker Compose.

## Technologies Used

- Linux (Ubuntu)
- Git & GitHub
- Docker
- Docker Compose
- Jenkins
- Nginx
- AWS EC2
- Docker Hub
- Python Django

## Architecture

Developer
→ GitHub
→ Jenkins
→ Docker Build
→ Docker Hub
→ Application EC2
→ Docker Compose
→ Nginx
→ Django Application

## CI/CD Workflow

1. Developer pushes code to GitHub
2. Jenkins Pipeline is triggered
3. Docker image is built automatically
4. Docker image is pushed to Docker Hub
5. Jenkins connects to Application EC2 through SSH
6. Docker Compose pulls the latest image
7. Application is automatically redeployed

## Key Features

- Automated CI/CD Pipeline
- Dockerized Application
- Separate Jenkins and Application Servers
- Nginx Reverse Proxy
- Automated Docker Hub Publishing
- Automated Deployment to AWS EC2


<img width="520" height="378" alt="image" src="https://github.com/user-attachments/assets/06c221fd-7d01-4af7-bf1a-e693856628c9" />

<img width="728" height="356" alt="image" src="https://github.com/user-attachments/assets/a03fc474-7736-415c-92f1-1d2b567c1fb6" />

<img width="959" height="304" alt="image" src="https://github.com/user-attachments/assets/2979c03e-a390-466d-8fc5-7fa7243a8a92" />

<img width="854" height="230" alt="image" src="https://github.com/user-attachments/assets/6ea7283e-e4cd-4816-9aee-f83b4f8dc488" />


<img width="793" height="358" alt="image" src="https://github.com/user-attachments/assets/5742863a-f4ee-4891-852b-aa91eb139493" />

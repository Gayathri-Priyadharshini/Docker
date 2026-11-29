# Django Docker Project

## Overview
A simple Django application containerized using Docker.

## Technologies Used
- Python
- Django
- Docker
- Git
- Linux

## Commands

Build image:

docker build -t django-todo:v1 .

Run container:

docker run -d -p 8000:8000 --name django-container django-todo:v1

## Learning Outcomes
- Created a Django project
- Built a Docker image
- Ran a Docker container
- Configured networking and ALLOWED_HOSTS
- Used Git for version control

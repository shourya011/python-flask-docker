# Python Flask Application Using Docker

## About
A simple Python Flask web application containerized using Docker.

## Features
- Home page
- About page
- Health check endpoint
- Runs inside a Docker container

## Technologies Used
- Python
- Flask
- Docker

## Docker Commands

Build image:
```bash
docker build -t python-flask-app .
```

Run container:
```bash
docker run -d -p 5001:5000 --name flask-container python-flask-app
```

Check containers:
```bash
docker ps
```

View logs:
```bash
docker logs flask-container
```

## Access Application
http://localhost:5001

## Docker Concepts Learned
- Dockerfile
- Docker Images
- Docker Containers
- Port Mapping
- Container Management

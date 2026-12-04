# Dockerized Web Application Deployment on AWS EC2

A beginner-friendly sample project demonstrating a small Flask web app packaged with Docker and deployed to an AWS EC2 instance.

## Technologies
- Python Flask
- Docker
- AWS EC2
- Nginx (optional reverse proxy)
- GitHub Actions

## Project structure
```text
01-dockerized-web-app/
├── app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── nginx/
│   └── default.conf
└── .github/workflows/
    └── docker-build.yml
```

## Run locally
1. Install Docker.
2. From this folder, build the image:
   `docker build -t devops-demo-web .`
3. Run the container:
   `docker run --rm -p 5000:5000 devops-demo-web`
4. Open `http://localhost:5000`.

## Deploying to EC2 (overview)
1. Launch an EC2 Linux instance and allow SSH (22) and HTTP (80) in its security group.
2. Install Docker on the instance using the instructions for your EC2 operating system.
3. Copy this project to the instance or clone your GitHub repository.
4. Build and run the container, mapping a host port to container port 5000.
5. For a production-style setup, configure Nginx as a reverse proxy and use HTTPS.

## GitHub Actions
The included workflow validates that the Docker image builds on pushes and pull requests. It does not push to a registry or deploy automatically.

## Important
This is a learning/demo project. Do not commit AWS access keys, passwords, `.pem` files, or other secrets. Add real deployment automation only after configuring GitHub Actions secrets and an appropriately scoped IAM role.

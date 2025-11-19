# Hello Service — AWS EC2 + Docker + FastAPI Deployment
This project demonstrates how to deploy a fully containerized microservice on AWS EC2 using Docker, following a clean and scalable architecture. The service exposes a simple /hello API endpoint, proving the end-to-end functionality of cloud deployment, containerization, networking, and stateless service design.

## Features
- Deployed a Dockerized FastAPI application on AWS EC2
- Public endpoint accessible over HTTP (port 80)
- Stateless microservice that can be horizontally scaled
- Production-like setup using containers + cloud VM
- Easy to replicate, extend, and use as a base for other microservices

## Tech Stack
- AWS EC2 (Amazon Linux 2023)
- Docker
- FastAPI (Python)
- Uvicorn
- Linux / SSH
- Git

  ## Public EndPoint
  ```bash
  GET /hello
  ```
  # Sample Response
  ```bash
  "message": "Hello from EC2 Docker container"
  ```

  ##  Repository Structure  

```bash                   
Hello_service/
│── app.py
│── Dockerfile
│── requirements.txt
└── README.md


```

## Docker Commands
```bash
docker build -t hello-aws .
```

## Run Container
```bash
docker run -d -p 80:8080 hello-aws
```
## Aws Deployment Steps
1. Launch EC2 (Amazon Linux 2023, t2.micro, ap-south-1)
2. Enable these inbound ports: 22, 80, 8080
3. SSH into EC2
4. Install Docker
5. Clone Repo
6. Build + Run the container
7. Access service through Public IP

## Scalability
This microservice is stateless, meaning it can run on multiple EC2 instances behind a load balancer for horizontal scaling.

## Usage
```bash
curl http://<YOUR_PUBLIC_IP>/hello
```

  

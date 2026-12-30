# Docker Portfolio Deployment on AWS EC2

## Project Overview
A personal portfolio website containerized using Docker and deployed on AWS EC2 with Nginx and Docker Compose.

## Technologies Used
- AWS EC2 (Ubuntu 24.04 LTS)
- Docker 29.1.3
- Docker Compose 2.40.3
- Nginx Alpine
- HTML
- Git and GitHub

## Project Structure
- index.html - Portfolio website
- Dockerfile - Docker image configuration
- docker-compose.yml - Container orchestration
- screenshots/ - Build and deployment screenshots

## Docker Configuration
The Dockerfile uses nginx:alpine and copies index.html into /usr/share/nginx/html/index.html.

Container name: arun-portfolio

Port mapping: 8080:80

## Deployment Commands

Build image:
docker compose build

Start container:
docker compose up -d

Check containers:
docker ps

Verify website:
curl -I http://localhost:8080

## AWS EC2 Deployment
The portfolio was deployed on an Ubuntu EC2 instance.

Application URL:
http://13.60.229.241:8080

Inbound security group rule: TCP port 8080.

## Screenshots

1. Portfolio Homepage
![Homepage](screenshots/1_Portfolio_Homepage.png)

2. About Me and Skills
![About and Skills](screenshots/2_About_and_Skills.png)

3. Projects and Education
![Projects and Education](screenshots/3_Projects_and_Education.png)

4. Full Portfolio
![Full Portfolio](screenshots/4_Portfolio_Full_Page.png)

5. Docker Container Status
![Container Status](screenshots/5_Docker_Container_Status.png)

6. Docker Compose Build
![Compose Build](screenshots/6_Docker_Compose_Build.png)

7. AWS EC2 Portfolio
![EC2 Portfolio](screenshots/7_AWS_EC2_Portfolio.png)

8. AWS EC2 Deployment
![EC2 Deployment](screenshots/8_AWS_EC2_Deployment.png)

## Conclusion
Successfully built and deployed a personal portfolio website using Docker, Docker Compose, Nginx and AWS EC2.

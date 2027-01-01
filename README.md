# DevOps Automated Deployment Project

## Overview
A simple website deployed automatically using Jenkins,
GitHub, Docker, Nginx and AWS EC2.

## Architecture
Developer -> GitHub -> Jenkins -> AWS EC2 -> Docker -> Nginx

## Technologies
- Linux
- Git and GitHub
- Jenkins
- Docker
- AWS EC2
- Nginx

## How it works
1. Developer updates the source code.
2. Changes are pushed to GitHub.
3. GitHub webhook triggers Jenkins.
4. Jenkins connects to AWS EC2 using SSH.
5. EC2 pulls the latest repository changes.
6. Docker builds a new image.
7. Jenkins replaces the old application container.
8. The updated website becomes available.

## Application URL
http://YOUR_EC2_PUBLIC_IP

## Deployment
The Jenkins pipeline is defined in Jenkinsfile.

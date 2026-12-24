# Company Landing Page

## Project Overview

This project is a responsive company landing page developed using HTML5 and CSS3.

The website provides information about the company, its services, advantages, and contact details.

## Technologies Used

- HTML5
- CSS3
- Docker
- Nginx
- Jenkins
- GitHub
- Docker Hub
- AWS EC2

## Project Structure

company-website/

- index.html
- style.css
- Dockerfile
- Jenkinsfile
- README.md

## Application Features

- Responsive navigation bar
- Home section
- About Us section
- Three service cards
- Why Choose Us section
- Contact section
- Professional footer
- Mobile-friendly design

## Docker Usage

Docker is used to package the website into a container.

The Dockerfile uses the official Nginx Alpine image.

The website files are copied into the Nginx web directory.

Container port 80 is exposed.

## Jenkins CI/CD Pipeline

Jenkins automates the build and deployment process.

### Build Server

1. Fetches source code from GitHub.
2. Builds the Docker image.
3. Logs in to Docker Hub using Jenkins credentials.
4. Pushes the Docker image to Docker Hub.

### Deployment Server

1. Pulls the latest Docker image from Docker Hub.
2. Stops and removes the previous container.
3. Runs the new container.
4. Verifies the deployment.

## Server Architecture

GitHub → Jenkins Controller → Build Server → Docker Hub → Deployment Server

The Jenkins controller manages the pipeline.

The build server builds and pushes the Docker image.

The deployment server pulls and runs the application container.

## Application Access

The website is available at:

http://DEPLOYMENT-PUBLIC-IP:9090

Replace DEPLOYMENT-PUBLIC-IP with the public IP address of the deployment server.

## Conclusion

This project demonstrates an automated CI/CD pipeline using Jenkins with separate build and deployment servers.

It helps automate Docker image creation, image publishing, and application deployment.

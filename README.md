# AWS EC2 Nginx Website Hosting

## Project Overview

This project demonstrates how to host a static portfolio website on an AWS EC2 instance using the Nginx web server. The objective of this project was to gain hands-on experience with AWS cloud infrastructure, Linux server administration, web server configuration, and website deployment.

The website is deployed on an Ubuntu EC2 instance and is accessible through the instance's public IP address.

## Project Architecture

Internet
    │
    ▼
AWS EC2 Instance (Ubuntu)
    │
    ▼
Nginx Web Server
    │
    ▼
Portfolio Website

## Technologies Used

* Amazon Web Services (AWS)
* EC2 (Elastic Compute Cloud)
* Ubuntu Linux
* Nginx Web Server
* HTML5
* Git
* GitHub

## AWS Services Used

| Service                | Purpose                   |
| ---------------------- | ------------------------- |
| EC2                    | Virtual server hosting    |
| Security Groups        | Firewall configuration    |
| Elastic IP / Public IP | Website accessibility     |
| Key Pair               | Secure SSH authentication |

## Features

* Launch and configure an AWS EC2 instance
* Secure server access using SSH
* Install and configure Nginx
* Deploy a custom portfolio website
* Configure inbound rules using Security Groups
* Host a publicly accessible website
* Version control using Git and GitHub

## Prerequisites

Before starting this project, ensure you have:

* AWS Account
* Git Installed
* GitHub Account
* Git Bash
* Basic Linux Knowledge

## Deployment Steps

### 1. Launch EC2 Instance

* Launch Ubuntu EC2 instance
* Select t2.micro instance type
* Create or use an existing key pair
* Configure Security Groups

Inbound Rules:

| Type  | Port |
| ----- | ---- |
| SSH   | 22   |
| HTTP  | 80   |
| HTTPS | 443  |

### 2. Connect to EC2

bash
ssh -i aws_login.pem ubuntu@<PUBLIC_IP>

### 3. Update Packages

bash
sudo apt update
sudo apt upgrade -y

### 4. Install Nginx

bash
sudo apt install nginx -y

Verify:

bash
sudo systemctl status nginx

### 5. Deploy Website

Replace default Nginx page:

bash
sudo nano /var/www/html/index.html

Add custom HTML content.

### 6. Access Website

Open:
http://<PUBLIC_IP>

Example:
http://43.205.236.111

## Screenshots

### EC2 Instance Running

![EC2 Instance](screenshots/ec2-instance.png)

### Security Group Configuration

![Security Group](screenshots/security-group.png)

### Nginx Installation

![Nginx Status](screenshots/nginx-status.png)

### Website Successfully Hosted

![Website Output](screenshots/website-output.png)


## Project Structure

ec2-nginx-website-hosting/
│
├── index.html
├── README.md
└── screenshots/
    ├── ec2-instance.png
    ├── security-group.png
    ├── nginx-status.png
    └── website-output.png

## Learning Outcomes

Through this project, I learned:

* AWS EC2 fundamentals
* Linux server administration
* SSH connectivity
* Nginx installation and configuration
* Security Group management
* Website deployment on cloud infrastructure
* Git and GitHub project management

## Future Enhancements

* Register a custom domain
* Configure HTTPS using SSL/TLS
* Implement CI/CD using Jenkins
* Containerize application using Docker
* Deploy using Terraform Infrastructure as Code
* Migrate to Kubernetes

## Author

**Ekanath Anehosur**

Aspiring Cloud & DevOps Engineer

Skills:

* AWS
* Linux
* Docker
* Kubernetes
* Terraform
* Jenkins
* Git & GitHub

## License

This project is created for learning and portfolio purposes.
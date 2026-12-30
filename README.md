# DevOps Portfolio

By Shruti Kawale

## Project 1: CI Pipeline for a Python App

*Purpose:* Automatically build and check the app after every change.

*Tools:* Python, Git, GitHub, Docker, GitHub Actions

*What I did:*
- Created a simple Python web app.
- Wrote a Dockerfile to containerise it.
- Set up GitHub Actions to build the image, run the container and check that it responds.
- ![Successful pipeline runs](project1.png)

## Project 2: AWS Cloud Deployment

*Purpose:* Make the app accessible over the internet.

*Tools:* AWS EC2, Linux, Docker, Nginx

*What I did:*
- Launched an Amazon Linux EC2 instance.
- Built and ran the app in a Docker container.
- Configured Nginx to forward port 80 to port 8000.
- Fixed a wrong Nginx configuration file path.

![App running on EC2](project2.png)

## Project 3: Infrastructure as Code

*Purpose:* Create an AWS server using code instead of manual clicks.

*Tools:* Terraform, AWS

*What I did:*
- Wrote a Terraform configuration for an EC2 instance.
- Ran terraform init and apply to create it.
- Verified the server, then removed it with terraform destroy.
- ![Terraform result](project3.png)

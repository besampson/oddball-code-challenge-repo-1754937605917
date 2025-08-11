# oddball-code-challenge-repo-1754937605917

# Coding Challenge

## Problem Description
As a DevOps Engineer, you will be tasked with automating the deployment of a microservice application to an AWS environment using CI/CD pipelines. Your challenge is to create an automated workflow that builds, tests, and deploys a simple application written in Node.js. The application will run in a Docker container and will be deployed to an ECS cluster. 

You will also need to configure infrastructure using Terraform and write an Ansible playbook to manage application configuration. 

## Requirements
1. **Microservice Application**: Create a simple Node.js application that responds with a "Hello, World!" message.
2. **Docker**: Containerize the Node.js application using Docker.
3. **CI/CD Pipeline**: Set up a GitHub Actions workflow to automate the build and deployment process.
4. **Terraform**:
   - Write Terraform scripts to create an ECS cluster and necessary resources (e.g., IAM roles, security groups).
   - Use Terraform to deploy the Docker container to the ECS cluster.
5. **Ansible**: Create an Ansible playbook to set up configurations for the application (e.g., environment variables).
6. **Documentation**: Document your process, assumptions, and any decisions made during the implementation.

## Technical Specifications
- **Programming Language**: Node.js
- **Containerization**: Docker
- **Infrastructure as Code**: Terraform
- **Configuration Management**: Ansible
- **CI/CD Tool**: GitHub Actions
- **AWS Services**: ECS, IAM, VPC
- **Version Control**: Use Git for version control throughout the process.

## Evaluation Criteria
- **Functionality**: Does the application run correctly in the Docker container? Does it respond with "Hello, World!"?
- **Correctness of CI/CD Pipeline**: Is the GitHub Actions workflow set up correctly to build and deploy the application?
- **Terraform Scripts**: Are the Terraform configurations correct, and do they successfully create the necessary resources?
- **Ansible Playbook**: Is the Ansible playbook functional, and does it correctly configure the application?
- **Documentation**: Is the documentation clear, concise, and provides sufficient detail for someone to follow your process?

## Submission Instructions
1. Fork this repository to your GitHub account.
2. Implement the features as mentioned in the requirements.
3. Ensure your code is well-organized and follows best practices.
4. Push your changes to your forked repository.
5. Create a pull request to this repository for review.
6. Include a README.md file describing your implementation, any assumptions made, and instructions on how to run your code.

---

### Starter Code Files

1. **Dockerfile**
   ```dockerfile
   FROM node:14

   WORKDIR /usr/src/app

   COPY package*.json ./

   RUN npm install

   COPY . .

   EXPOSE 8080

   CMD ["node", "server.js"]
   ```

2. **server.js**
   ```javascript
   const express = require('express');
   const app = express();
   const PORT = process.env.PORT || 8080;

   app.get('/', (req, res) => {
       res.send('Hello, World!');
   });

   app.listen(PORT, () => {
       console.log(`Server is running on port ${PORT}`);
   });
   ```

3. **terraform/main.tf**
   ```hcl
   provider "aws" {
       region = "us-west-2"
   }

   resource "aws_ecs_cluster" "main" {
       name = "my-ecs-cluster"
   }

   resource "aws_ecs_task_definition" "my_task" {
       family                   = "my-task"
       network_mode            = "bridge"
       requires_compatibilities = ["EC2"]

       container_definitions = jsonencode([{
           name      = "my-app"
           image     = "my-docker-image"
           cpu       = 256
           memory    = 512
           essential = true
           portMappings = [{
               containerPort = 8080
               hostPort      = 8080
           }]
       }])
   }
   ```

4. **ansible/playbook.yml**
   ```yaml
   - hosts: localhost
     tasks:
       - name: Ensure the application is running
         command: node /usr/src/app/server.js
         args:
           chdir: /usr/src/app
   ```

5. **.github/workflows/main.yml**
   ```yaml
   name: CI/CD Pipeline

   on:
     push:
       branches:
         - main

   jobs:
     build:
       runs-on: ubuntu-latest

       steps:
       - name: Checkout code
         uses: actions/checkout@v2

       - name: Build Docker image
         run: docker build -t my-docker-image .

       - name: Push Docker image
         run: echo "Pushing Docker image..."
   ```

Good luck, and happy coding!
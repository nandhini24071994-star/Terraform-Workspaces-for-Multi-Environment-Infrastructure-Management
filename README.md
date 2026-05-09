# Terraform Workspaces for Multi-Environment Infrastructure Management

## Project Overview
This project demonstrates the use of Terraform Workspaces to manage multiple AWS environments using a single Terraform configuration.

Terraform workspaces were used to separate infrastructure environments such as development, staging, and production while maintaining reusable infrastructure code.

## Features
- Implemented Terraform Workspaces for environment isolation
- Managed multiple AWS environments using a single codebase
- Reduced infrastructure duplication
- Improved infrastructure organization and scalability
- Automated AWS infrastructure provisioning using Infrastructure as Code (IaC)
- Used Git and GitHub for version control

## AWS Services Used
- Amazon EC2
- Amazon S3
- AWS IAM
- AWS VPC

## Terraform Concepts Implemented
- Terraform Workspaces
- State Isolation
- Multi-Environment Deployment
- Infrastructure Automation
- State Management

## Project Structure
- `main.tf` – Main infrastructure configuration
- `variables.tf` – Variable declarations
- `outputs.tf` – Output values
- `README.md` – Project documentation
- `.gitignore` – Prevents Terraform generated files from being pushed

## Terraform Workflow
1. Initialize Terraform
   terraform init

2. Create Workspace
   terraform workspace new dev

3. List Workspaces
   terraform workspace list

4. Switch Workspace
   terraform workspace select dev

5. Apply Infrastructure
   terraform apply

6. Destroy Infrastructure
   terraform destroy

## Key Learning Outcomes
- Hands-on experience with Terraform workspaces
- Multi-environment infrastructure management
- Infrastructure state isolation
- Improved infrastructure scalability and organization

## Tools & Technologies
- Terraform
- AWS
- Git
- GitHub


# terraform-docker-task3

# Terraform Docker Container

## Task
Provision a Docker container using Terraform as part of the DevOps internship task.

## What it Does
- Uses Terraform to pull nginx image
- Provisions a Docker container
- Maps port 8080 (host) -> 80 (container)

## Commands Used
```bash
terraform init
terraform plan
terraform apply
terraform destroy

Output:
Container visible via docker ps

Accessible via http://localhost:8080

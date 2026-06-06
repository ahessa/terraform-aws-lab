# Terraform AWS Lab

Provisioning AWS infrastructure using Terraform.

## Technologies

- Terraform
- AWS EC2
- AWS Security Groups
- Amazon Linux 2023
- Nginx

## Architecture

Terraform
    ↓
AWS Provider
    ↓
EC2 Instance
    ↓
Nginx

## Features

- Creates an EC2 instance
- Creates a security group
- Installs Nginx automatically using user_data
- Outputs the public IP address

## Commands

```bash
terraform init
terraform plan
terraform apply
terraform destroy
```

## Verification

After deployment:

```bash
curl http://<public-ip>
```

Expected output:

```html
<h1>Hello from Terraform on AWS!</h1>
```

# AWS Infrastructure Automation with Terraform and Ansible

![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-Configuration-EE0000?logo=ansible&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-VPC%20%2B%20EC2-FF9900?logo=amazonaws&logoColor=white)

> Infrastructure as Code project: Terraform provisions a network and an EC2 server on AWS, and Ansible configures the server and deploys a web page. The whole setup is reproducible with a few commands.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Verification](#verification)
- [Screenshots](#screenshots)
- [Security Notes](#security-notes)
- [Cost and Cleanup](#cost-and-cleanup)
- [Future Improvements](#future-improvements)
- [Author](#author)

## Overview

This project automates a small web server on AWS in two stages:

1. **Provisioning (Terraform):** creates a VPC, public subnet, internet gateway, route table, security group, SSH key pair and an EC2 instance.
2. **Configuration (Ansible):** connects to the instance over SSH, installs nginx, starts it, and deploys a custom web page.

Running `terraform apply` followed by `ansible-playbook site.yml` gives a working web server reachable over HTTP. Running `terraform destroy` removes everything.

**Concepts demonstrated:** Infrastructure as Code, resource dependencies, data sources (latest AMI lookup), variables and outputs, idempotent configuration management, Ansible inventory and groups.

## Architecture

    Internet
       |
    Internet Gateway
       |
    Route Table  (0.0.0.0/0 -> Internet Gateway)
       |
    Public Subnet  10.0.1.0/24  (ap-south-1a)
       |
    Security Group  (SSH 22 from my IP, HTTP 80 from anywhere)
       |
    EC2 t3.micro, Amazon Linux 2023  <-- configured by Ansible (nginx)

    All inside VPC 10.0.0.0/16, region ap-south-1 (Mumbai)

**Workflow:**

    terraform apply  ->  EC2 + public IP  ->  ansible-playbook  ->  nginx + web page

## Tech Stack

| Tool | Purpose |
|------|---------|
| Terraform (AWS provider ~> 6.0) | Provision AWS infrastructure |
| Ansible | Configure the server (nginx, web page) |
| AWS (VPC, EC2) | Cloud platform |
| Amazon Linux 2023 | Server operating system |
| nginx | Web server |
| Git and GitHub | Version control |

## Project Structure

    .
    |-- README.md
    |-- .gitignore
    |-- terraform/
    |   |-- provider.tf               # AWS provider and region
    |   |-- main.tf                   # VPC, subnet, IGW, routes, SG, key pair, EC2
    |   |-- variables.tf              # Input variables
    |   |-- outputs.tf                # Instance IP, SSH command, IDs
    |   |-- terraform.tfvars.example  # Example variable values
    |   `-- .terraform.lock.hcl       # Provider version lock
    |-- ansible/
    |   |-- ansible.cfg               # Ansible defaults
    |   |-- inventory.ini.example     # Example inventory
    |   `-- site.yml                  # Playbook: nginx + web page
    `-- docs/
        `-- screenshots/

## Prerequisites

- An AWS account and an IAM user with programmatic access (not the root account)
- AWS CLI configured (`aws configure`)
- Terraform installed
- Ansible installed (`ansible-core`)
- A Linux machine (or WSL) as the control node
- Git

## Getting Started

**1. Clone the repository**

    git clone https://github.com/ASLI_GITHUB_NAAM/aws-infra-terraform-ansible.git
    cd aws-infra-terraform-ansible

**2. Create an SSH key pair** (the public key is uploaded to AWS by Terraform)

    ssh-keygen -t ed25519 -f ~/.ssh/aws-infra-key -N ""

**3. Provision the infrastructure**

    cd terraform
    cp terraform.tfvars.example terraform.tfvars
    # Edit terraform.tfvars and set my_ip to your public IP:
    #   curl -s https://checkip.amazonaws.com
    terraform init
    terraform plan
    terraform apply

**4. Configure the server**

    cd ../ansible
    IP=$(cd ../terraform && terraform output -raw instance_public_ip)
    sed "s/<EC2_PUBLIC_IP>/$IP/" inventory.ini.example > inventory.ini
    ansible web -m ping
    ansible-playbook site.yml

## Verification

Open the server in a browser or with curl:

    curl http://$IP

Expected output:

    <h1>Deployed with Terraform + Ansible</h1>
    <p>Server: web1</p>

Run the playbook a second time. The recap should show `changed=0`, which confirms the configuration is idempotent: Ansible only changes what differs from the desired state.

## Screenshots

![terraform apply output](docs/screenshots/terraform-apply.png)
![EC2 instance running in the AWS console](docs/screenshots/ec2-running.png)
![Website served by nginx](docs/screenshots/website.png)

## Security Notes

- SSH (port 22) is restricted to a single IP (`/32`) supplied through a variable, not hard-coded.
- State files, `terraform.tfvars`, the real inventory and SSH keys are excluded from Git through `.gitignore`.
- An IAM user with limited permissions is used instead of the root account.
- `host_key_checking` is disabled in `ansible.cfg` for lab convenience because the server is recreated often. It should be enabled in production.

## Cost and Cleanup

The `t3.micro` instance type is Free Tier eligible, but limits depend on when the AWS account was created, so check your Billing console. Always remove the resources when you are done:

    cd terraform
    terraform destroy

## Future Improvements

- Remote state in S3 with state locking
- Refactor the network into a reusable Terraform module
- Multiple servers across availability zones using `count` or `for_each`
- Generate the Ansible inventory automatically from Terraform outputs
- Split the playbook into Ansible roles
- CI pipeline (GitHub Actions) running `terraform fmt`, `validate` and `ansible-lint`
- HTTPS with a load balancer or Let's Encrypt, and a private subnet with a bastion host

## Author

**Natwar Kumar**

- Portfolio: https://natwar-portfolio.vercel.app
- GitHub: https://github.com/ASLI_GITHUB_NAAM
- LinkedIn: https://www.linkedin.com/in/ASLI_ID

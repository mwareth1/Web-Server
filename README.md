# AWS Web Server: Terraform + Ansible + Docker

Automated deployment of a web server on **AWS**. One flow takes you from nothing to a live web page, with no manual setup on the server.

## Architecture

```
Terraform ──► AWS (EC2 + Security Group)
                  │
Ansible  ─────────┴──► installs Docker ──► runs Nginx container ──► Web page 🌐
```

## Tools

- **AWS**: EC2 instance and Security Group
- **Terraform**: provisions the infrastructure
- **Ansible**: configures the server and installs Docker
- **Docker**: runs Nginx serving a custom page
- **Linux**: Ubuntu server

## Project Structure

```
.
├── terraform/
│   └── main.tf          # EC2 + Security Group
├── ansible/
│   ├── inventory        # server IP
│   └── playbook.yml     # install Docker + run Nginx
└── README.md
```

## How It Works

1. **Terraform** creates an EC2 instance and a Security Group that allows SSH (22) and HTTP (80).
2. **Ansible** connects to the instance over SSH and installs Docker.
3. **Ansible** starts an Nginx container with a custom page, published on port 80.
4. Open the server's public IP in the browser and the page is live.


## What I Learned

- Provisioning cloud infrastructure as code with Terraform
- Configuring servers automatically with Ansible
- Running containers with Docker on a cloud server
- Controlling access with AWS Security Groups

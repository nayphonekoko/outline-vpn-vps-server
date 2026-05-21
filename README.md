# Secure Outline VPN Server Deployment on Ubuntu VPS

This project documents my practical setup of an Outline VPN server on a Linux VPS environment. The aim was to deploy a secure and reliable VPN service, manage user access, monitor server resources, and apply basic server hardening practices.

> **Security note:** This repository does not contain real server IP addresses, access keys, passwords, API keys, private keys, or user credentials. All screenshots have been redacted before publishing.

## Project Overview

I deployed an Outline VPN server on an Ubuntu VPS and managed it using Outline Manager. The setup involved Linux server administration, SSH access, Docker-based service deployment, VPN access management, system monitoring, and basic security checks.

The project helped me strengthen my practical understanding of:

- Ubuntu server management
- VPS administration
- Outline VPN deployment
- Docker-based service operation
- SSH and remote server access
- Firewall and access control basics
- Server resource monitoring
- User support and VPN troubleshooting

## Architecture

```text
User Device
   |
   | Outline Client
   v
Outline VPN Server
   |
   | Docker / Outline Services
   v
Ubuntu VPS
   |
   v
Internet
```

## Technologies Used

| Area | Tools / Technologies |
|---|---|
| Operating System | Ubuntu Server |
| VPN Platform | Outline VPN |
| Server Access | SSH |
| Runtime | Docker / containerd |
| Monitoring | htop, VPS dashboard, Outline Manager metrics |
| Networking | TCP/IP, VPN tunnelling, firewall concepts |
| Security | Access key management, basic hardening, update checks |

## Key Features

- Deployed Outline VPN server on a Linux VPS
- Managed VPN access keys through Outline Manager
- Monitored bandwidth, CPU, memory, disk usage, and tunnel time
- Reviewed active server processes using terminal-based monitoring
- Supported VPN connectivity for users in Myanmar
- Applied basic security awareness by avoiding public exposure of credentials
- Prepared documentation suitable for technical review and portfolio use

## Implementation Steps

### 1. VPS Preparation

The server was prepared by updating system packages and checking basic server health.

```bash
sudo apt update
sudo apt upgrade -y
```

### 2. Docker Environment

Outline runs its server components using containerized services. Docker/container runtime support was required for deployment and operation.

```bash
docker ps
systemctl status docker
```

### 3. Outline Server Deployment

Outline Manager was used to create and manage the VPN server. The installation generated server configuration and access management options.

> Real installation keys and generated access URLs are intentionally excluded from this repository.

### 4. Access Key Management

VPN users were managed through Outline Manager access keys. Each access key can be created, removed, and shared with a user through the Outline Client application.

Security practice followed:

- Do not expose access keys publicly
- Revoke unused keys
- Avoid sharing keys in public repositories
- Monitor bandwidth usage regularly

### 5. Monitoring and Maintenance

Server performance was monitored through:

- VPS provider dashboard
- Outline Manager metrics
- Linux process monitoring tools
- CPU, memory, disk, network, and bandwidth usage

Example checks:

```bash
htop
df -h
free -m
uptime
```

### 6. Basic Security Considerations

The following practices were followed or considered:

- SSH access restricted to administrator use
- Root password not shared or published
- Sensitive details removed from screenshots
- Server metrics reviewed regularly
- Access keys managed through Outline Manager
- Basic patching and update checks performed

## Screenshots

### Server Process Monitoring

![Server Process Monitoring](docs/screenshots/01-server-process-monitoring-redacted.png)

### Outline Manager Metrics

![Outline Manager Metrics](docs/screenshots/02-outline-server-metrics-redacted.png)

### VPS Dashboard

![VPS Dashboard](docs/screenshots/03-vps-dashboard-redacted.png)

## What I Learned

This project gave me practical experience in deploying and maintaining a real VPN service on a Linux VPS. It improved my understanding of server administration, network tunnelling, Docker-based services, resource monitoring, and secure documentation.

It also helped me develop skills useful for IT support, system administration, infrastructure support, and cybersecurity roles.

## Portfolio Description

**Secure Outline VPN Server on Ubuntu VPS**  
Deployed and managed an Outline VPN server on an Ubuntu VPS to provide secure VPN access for users in Myanmar. Configured the server environment, managed access keys, monitored bandwidth and resource usage, and applied basic security practices by protecting credentials and documenting the setup safely.

## Disclaimer

This project is for educational and portfolio purposes. No private keys, credentials, real access keys, or sensitive server details are included.

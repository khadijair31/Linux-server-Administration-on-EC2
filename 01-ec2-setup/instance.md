# EC2 Instance Configuration

## 1. Overview

Amazon Elastic Compute Cloud (EC2) provides scalable virtual servers in the AWS Cloud.

For this project, an Ubuntu Linux EC2 instance was provisioned to perform Linux server administration tasks, including system monitoring, package management, web server configuration, and Bash scripting.

## 2. Instance Specifications

The following configuration was used for the EC2 instance:

| Configuration | Details |

| Cloud Provider | Amazon Web Services (AWS) |
| Service | Amazon EC2 |
| Operating System | Ubuntu Server |
| Instance Type | t3.micro |
| Architecture | 64-bit (x86) |
| Region | US East (N. Virginia) |
| Availability Zone | us-east-1a |
| Authentication | SSH Key Pair |
| Key Pair Name | LINUX-keypair2 |
| Storage | Amazon EBS |
| Web Server | Apache |

## 3. Networking Configuration

The EC2 instance was deployed within an Amazon VPC.

The following networking components were configured:

- **VPC:** Virtual Private Cloud for network isolation.
- **Subnet:** Subnet within the selected Availability Zone.
- **Internet Gateway:** Provides internet connectivity for resources in a public subnet.
- **Route Table:** Configured with a default route (`0.0.0.0/0`) pointing to the Internet Gateway.
- **Public IPv4 Address:** Used for external connectivity and SSH access.
- **Security Group:** Controls inbound and outbound network traffic.

## 4. Security Group Configuration

The following inbound rules were configured:

| Type | Protocol | Port | Source | Purpose |
|---|---|---|---|---|
| SSH | TCP | 22 | My IP | Remote Linux administration |
| HTTP | TCP | 80 | 0.0.0.0/0 | Access Apache web server |

SSH access is restricted to the administrator's public IP address.

## 5. Instance Management

The EC2 instance was used to practice the following administrative operations:

- Starting and stopping an EC2 instance.
- Rebooting the Linux server.
- Monitoring instance status.
- Accessing the server through SSH.
- Checking CPU, memory, and disk utilization.
- Installing and managing Linux packages.
- Configuring and managing Apache web services.

## 6. Verification Commands

The following Linux commands were used to inspect the server configuration:

**Check operating system:**

```bash
cat /etc/os-release
```

**Check hostname:**

```bash
hostname
```

**Check CPU information:**

```bash
lscpu
```

**Check memory utilization:**

```bash
free -h
```

**Check disk utilization:**

```bash
df -h
```

**Check system uptime:**

```bash
uptime
```

## 7. Project Outcome

Successfully provisioned an Ubuntu Linux server on Amazon EC2 and configured the required networking and security settings.

The instance served as the foundation for hands-on Linux system administration and AWS infrastructure management.

## 8. Skills Demonstrated

- AWS EC2 Instance Management
- Ubuntu Linux Administration
- AWS Networking Fundamentals
- Security Group Configuration
- SSH Authentication
- Amazon EBS
- Cloud Infrastructure Provisioning

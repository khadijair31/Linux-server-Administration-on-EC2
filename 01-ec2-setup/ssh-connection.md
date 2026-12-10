 Prerequisites

Before establishing the SSH connection, ensure the following requirements are met:

An Ubuntu EC2 instance is running on AWS.

The instance has a public IPv4 address.

An EC2 key pair private key (.pem) is available locally.

The security group allows inbound SSH traffic on TCP port 22.

The SSH inbound rule allows access from your current public IP address.

Your local machine has an SSH client installed.

3. Locate the Private Key

During EC2 instance creation, a key pair was selected to authenticate the connection.

Example private key:

LINUX-keypair2.pem

The private key was downloaded and stored securely on the local Windows machine.

Open Windows PowerShell and navigate to the directory containing the key:

cd C:\Users\DELL\Downloads

Verify that the key file exists:

dir LINUX-keypair2.pem

Security Note: Private SSH keys must never be uploaded to GitHub or shared publicly.

4. Establish an SSH Connection

Use the following command in Windows PowerShell:

ssh -i "LINUX-keypair2.pem" ubuntu@<EC2-PUBLIC-IP>

Replace <EC2-PUBLIC-IP> with the public IPv4 address of your EC2 instance.

Example:

ssh -i "LINUX-keypair2.pem" ubuntu@13.220.44.105

Explanation of the Command

Command

Description

ssh

Starts a secure remote connection

-i

Specifies the private key file

LINUX-keypair2.pem

EC2 private key

ubuntu

Default username for Ubuntu EC2

EC2-PUBLIC-IP

Public IPv4 address of the instance

On the first connection, SSH may ask you to confirm the server's host fingerprint. Verify the fingerprint when possible, then type:

yes

After successful authentication, you will get access to the Ubuntu terminal.

5. Verify the SSH Connection

After connecting successfully, execute the following Linux commands to verify remote server access.

Check Current User

whoami

Expected output:

ubuntu

Check Hostname

hostname

Check Operating System

cat /etc/os-release

Check System Uptime

uptime

Check Current Working Directory

pwd

Check Private IP Address

hostname -I

These commands help verify that the remote Linux server is accessible and responding correctly.

6. Common SSH Errors and Troubleshooting

Error

Possible Cause

Solution

Connection timed out

SSH port 22 blocked or network issue

Check security group, route table and internet connectivity

Permission denied (publickey)

Incorrect key pair or username

Verify the .pem file and Ubuntu username

Identity file not accessible

Incorrect private key location

Navigate to the correct directory

Could not resolve hostname

DNS or internet connectivity issue

Verify internet and DNS configuration

Connection refused

SSH service unavailable

Check the SSH service on the instance

7. SSH Security Best Practices

Never upload private .pem files to GitHub.

Restrict SSH access to trusted IP addresses.

Avoid allowing SSH access from 0.0.0.0/0.

Keep private keys in a secure local directory.

Use key-based authentication.

Verify server fingerprints when establishing a connection for the first time.

8. Disconnect from the EC2 Instance

To terminate the SSH session, execute:

exit

This returns you to your local Windows PowerShell terminal.

9. Project Outcome

Successfully established a secure SSH connection between a local Windows machine and an Ubuntu EC2 instance using key-based authentication.

This exercise provided practical experience with remote Linux server access, SSH authentication, EC2 security groups, and basic Linux administration.

10. Skills Demonstrated

Secure Shell (SSH)

AWS EC2 Remote Access

Public and Private Key Authentication

Windows PowerShell

Ubuntu Linux Administration

AWS Security Groups

Remote Server Troubleshooting

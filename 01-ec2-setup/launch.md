Step-by-Step EC2 Deployment

Step 1: Open Amazon EC2

Log in to the AWS Management Console.

Search for EC2 in the AWS services search bar.

Open the EC2 dashboard.

Select Launch Instance.

Step 2: Configure Instance Name

Enter the instance name:

Linux-Server-Administration

This name helps identify the instance in the EC2 dashboard.

Step 3: Select an Amazon Machine Image (AMI)

Navigate to the Application and OS Images section.

Select Ubuntu Server.

Choose the required Ubuntu Server LTS version.

Verify the architecture before proceeding.

An Amazon Machine Image (AMI) provides the operating system and initial software configuration required to launch an EC2 instance.

Step 4: Select Instance Type

Choose the instance type:

t3.micro

The instance type determines the compute, memory, and networking resources allocated to the virtual server.

Step 5: Configure Key Pair

Navigate to the Key Pair section.

Create a new key pair or select an existing one.

Select RSA or ED25519, depending on compatibility.

Choose .pem as the private key file format.

Download and securely store the private key.

Example key pair:

LINUX-keypair2.pem

Important: Never upload your private SSH key to GitHub or share it publicly.

Step 6: Configure Network Settings

Configure the networking options:

Select an existing VPC or create a new one.

Select an appropriate subnet.

Enable public IP assignment if public SSH and internet access are required.

Configure the security group.

The instance should be placed in a public subnet with an appropriate route to an Internet Gateway if direct internet access is required.

Step 7: Configure Security Group

Create or select a security group with the following inbound rules:

Type

Protocol

Port

Source

SSH

TCP

22

My IP

HTTP

TCP

80

0.0.0.0/0

SSH access is restricted to the administrator's public IP address, while HTTP access allows users to access the hosted web page.

Step 8: Configure Storage

Configure the Amazon Elastic Block Store (EBS) volume.

Select the required root volume size.

Choose an appropriate EBS volume type.

Keep the default encryption settings enabled where available.

EBS provides persistent block storage for the EC2 instance.

Step 9: Review and Launch

Review all instance configurations.

Verify the AMI, instance type, key pair, network and security settings.

Click Launch Instance.

Wait until the instance reaches the Running state.

4. Verify Successful Deployment

Navigate to:

EC2 Dashboard → Instances

Verify the following:

Instance state: Running

Status checks: 2/2 checks passed

Public IPv4 address: Assigned

Instance type: t3.micro

Once these checks are successful, the EC2 instance is ready for remote administration.

5. Next Step

After launching the instance, establish a remote connection using SSH from Windows PowerShell.

Refer to:

SSH Connection Documentation

For detailed instance specifications, refer to:

EC2 Instance Configuration

6. Learning Outcomes

Through this deployment exercise, I gained practical experience with:

Launching Ubuntu EC2 instances.

Selecting and configuring Amazon Machine Images.

Understanding EC2 instance types.

Creating and managing SSH key pairs.

Configuring AWS security groups.

Understanding VPCs, subnets and Internet Gateways.

Configuring Amazon EBS storage.

Verifying EC2 instance deployment and status checks.

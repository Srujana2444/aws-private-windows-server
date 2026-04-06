 Launch Windows Server in Private Subnet using Bastion Host

 Objective

To deploy a Windows Server in a private subnet and securely access it using a Bastion Host in AWS.

 Architecture

* VPC with CIDR 10.0.0.0/16
* Public Subnet (10.0.1.0/24) → Bastion Host (Linux)
* Private Subnet (10.0.2.0/24) → Windows Server
* Internet Gateway attached to VPC
* Route Tables configured for public and private access

---

 Steps Performed

 1. Created VPC

Configured CIDR block 10.0.0.0/16

 2. Created Subnets

Public Subnet for Bastion Host
Private Subnet for Windows Server

 3. Configured Internet Gateway

 Attached IGW to VPC

 4. Route Tables Setup

Public subnet connected to Internet Gateway
Private subnet isolated

 5. Launched Bastion Host

 Amazon Linux instance in Public Subnet
Enabled SSH access

6. Launched Windows Server

Deployed in Private Subnet
No public IP assigned
Allowed RDP from Bastion Host only

 7. Connected to Bastion Host

 Used SSH from local machine

 8. Created SSH Tunnel

 Forwarded port 3389 to Windows instance

 9. Accessed Windows Server

 Used Remote Desktop (RDP) via localhost



 Security Features

* No direct public access to Windows Server
* Access controlled through Bastion Host
* Secure SSH tunneling

 Outcome

Successfully deployed and accessed a private Windows Server securely using AWS networking.

 Tools Used

* AWS EC2
* AWS VPC
* Remote Desktop Connection
* SSH

 Conclusion

This project demonstrates secure cloud architecture using private subnets and controlled access via a bastion host.

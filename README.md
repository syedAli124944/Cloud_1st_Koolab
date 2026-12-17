Huawei Cloud Lab: Deploying an Enterprise Web
Region: AP-Singapore | Difficulty: Beginner | Duration: ~1.5 Hours


---------------------------------------------------------



1. Overview
This lab demonstrates how to deploy a scalable, highly available enterprise WordPress website on Huawei Cloud meeting
two core architectural requirements:
1. Decoupled Tier Architecture: Database nodes and web service nodes are deployed separately.
2. Elasticity: Web server instances (ECSs) are automatically added or removed as incoming traffic changes.
Products & Services Used
Elastic Cloud Server (ECS) – Web application servers
Relational Database Service (RDS) – Managed MySQL 8.0 database
Elastic Load Balance (ELB) – Traffic distribution across web servers
Elastic IP (EIP) – Public internet access
Cloud Eye (CES) – Resource monitoring and alerting
Virtual Private Cloud (VPC) & Security Groups – Network isolation and access control
Image Management Service (IMS) – Custom system disk image creation
Auto Scaling (AS) – Dynamic scaling of backend web servers


2. Prerequisites
1. Click Exercise Interface in the lab portal.
2. Click One-Click Login to access the temporary Huawei Cloud console.
Note: Do not use your personal Huawei Cloud account credentials. All lab resources are automatically released when the
timer expires or you exit the exercise.
3. Phase 1: Infrastructure Setup
3.1 Create a Virtual Private Cloud (VPC)
Navigate to Service List > Networking > Virtual Private Cloud and click Create VPC:
Region: AP-Singapore
Name: vpc-mp (customizable)
Other settings: Retain defaults



3.2 Create and Configure a Security Group
Navigate to Network Console > Access Control > Security Groups, create a security group, open Inbound Rules,
and click Fast-Add Rule:
Protocol & Port: 22, 3389, 80, 443, 8080, 3306
Source (IP Address): 0.0.0.0/0
3.3 Purchase an Elastic Cloud Server (ECS)
Navigate to Service List > Compute > Elastic Cloud Server and click Buy ECS:
Billing Mode: Pay-per-use
Region / AZ: AP-Singapore / Random
Architecture & Specs: x86, General computing ( s6.small.1 , 1 vCPU | 1 GB )
Image: Public image, CentOS 7.6 64bit (40 GB)
System Disk: High I/O, 40 GB
Network: Select vpc-mp and the security group created above
EIP: Auto assign, Dynamic BGP, Billed by Bandwidth, 2 Mbit/s
ECS Name: ecs-mp (customizable)
Login Mode: Password (e.g., Huawei@123! )
Cloud Backup and Recovery: Not required



3.4 Purchase an RDS DB Instance
Navigate to Service List > Database > Relational Database Service and click Buy DB Instance:
Billing Mode: Pay-per-use
Region: AP-Singapore
DB Engine & Type: MySQL 8.0 , Primary/Standby , Cloud SSD
Performance Specs: 2 vCPUs | 4 GB
Network & Security: Select vpc-mp and the same security group
Password: Set a root password (e.g., Huawei!@#$ )
Post-Creation: Wait 6–10 minutes until ready, then click the instance name to note its floating IP address (and
port).


4.1 Install and Configure LAMP
In the ECS console, click Remote Login on ecs-mp , log in via VNC as root , and run:
1. Install Apache, PHP, and MySQL client packages:

    **    yum install -y httpd php php-fpm php-mysql mysql

2. Configure Apache ( httpd.conf ):
vim /etc/httpd/conf/httpd.conf
Jump to the end ( Shift+G ), enter insert mode ( i ), add the line below, then save and exit ( Esc , :wq , Enter ):
    **    ServerName localhost:80

3. Download and extract WordPress 4.9.10:
   **   wget -c https://edu-res.hc-cdn.cn/sharedata/hdinnovation/sandbox/lab2024/20220731/wordpress-4.9.10.ta
   **   tar -zxvf wordpress-4.9.10.tar.gz -C /var/www/html
   **   chmod -R 777 /var/www/html


4. Start and enable web services at boot:
   
   **   systemctl start httpd.service
   **   systemctl start php-fpm.service
   **   systemctl enable httpd
   **   systemctl enable php-fpm


5. Verify service status (both should show active (running) ):

   **    systemctl status httpd
   **    systemctl status php-fpm



6. Verify via browser: Open http://<ECS_EIP> to confirm the Apache/LAMP test page loads.

4.2 Create the WordPress Database

1. In the RDS console, click Log In on your MySQL instance.
2. Log in as root with your RDS password. Enable Remember Password, Collect Metadata Periodically, and Show
Executed SQL Statements.
3. Go to SQL Operations > SQL Query, clear the SQL window, and execute:

 **  CREATE DATABASE wordpress;


4.3 Install WordPress
1. Open a browser and navigate to http://<ECS_EIP>/wordpress

   ** file:///D:/lab_doc.html/doc.html 3/5


3. Click Let's go! and enter:
   
Database Name: wordpress
Username: root
Password: Your RDS password
Database Host: <RDS_Floating_IP>:<Port>
Table Prefix: Default ( wp_ )

5. Click Submit > Run the installation.

6. Configure your Site Title, Username, Password, and Email, then click Install WordPress and log in.


5. Phase 3: Achieving High Availability

5.1 Create a Shared Load Balancer (ELB)

Navigate to Service List > Networking > Elastic Load Balance and click Buy Elastic Load Balancer:
Type: Shared load balancer
Region: AP-Singapore
Name: elb-mp (customizable)
Network Type: Public network ( vpc-mp and its subnet)
EIP: New EIP, Dynamic BGP, Bandwidth 2 Mbit/s
Once the ELB state is Running, click its name, go to Listeners > Add Listener, and configure:
Name: listener-mp
Protocol / Port: Retain defaults (HTTP / 80)
Backend Server Group: Retain defaults
Health Check: Disabled

5.2 Create a Private System Disk Image (IMS)

1. In the ECS console, stop ecs-mp (More > Stop).
2. Navigate to Service List > Compute > Image Management Service and click Create Image:
Type: System disk image
Source: ecs-mp
Name: ims-mp (customizable)

3. Submit and wait until the image status is Normal.
4. Return to the ECS console and Start ecs-mp .


5.3 Configure Auto Scaling (AS)

Navigate to Service List > Compute > Auto Scaling:
1. Create AS Configuration: Select ims-mp and your security group. Set EIP to Do not use.
2. Create AS Group: Bind the AS configuration and associate it with elb-mp (and its backend server group).


3. Add AS Policies (under View AS Policy > Add AS Policy):
Policy Action Metric Condition Scaling Action
Scale Out CPU Usage (Max.) >= 60% Add 1 instance
Scale In CPU Usage (Avg.) <= 20% Reduce 1 instance

4. Verify: Wait ~2 minutes and confirm that the AS group automatically provisions backend ECS instances and registers
them inside elb-mp 's backend server group.


6. Phase 4: Visiting the Website
Open a browser on your local machine and navigate to:
        ** http://<ELB_EIP>/wordpress/
If the WordPress site loads successfully, public traffic is properly routed through the Elastic Load Balancer to the autoscaled backend ECS pool connected to RDS.

7. Phase 5: Monitoring Resources (Optional)

Navigate to Service List > Management & Governance > Cloud Eye:
Overview: View aggregate resource health and alarm statistics.
Alarm Management > Alarm Records: Track and troubleshoot triggered service alarms.
Server Monitoring > Elastic Cloud Server: Inspect detailed CPU, memory, and network metrics for individual ECS
instances.

## Amazon EC2

### EC2== Elastic Compute Cloud == IaaS

It mainly consists of the below Capabilities:
1. Renting VMs (EC2)
2. Storing Data on Virtual Drives (EBS Volumes)
3. Distributing load Across VMs (ELB: Elastic Load Balancer)
4. Scaling the Services using Auto Scaling Group (ASG)

Knowing EC2 is fundamental to understand how Cloud Works.

## Steps to Launch EC2 Instance

**Step 1: Choose an Amazon Machine Image (AMI)**
         An` AMI is a template that contains the software configuration `(operating system, application server, and applications) required to launch your instance. You can select an AMI provided by AWS, our user community, or the AWS Marketplace; or you can select one of your own AMIs.

**Step 2: Choose an Instance Type**
         Amazon EC2 provides a wide selection of instance types optimized to fit different use cases. `Instances are virtual servers that can run applications. They have varying combinations of CPU, memory, storage, and networking capacity`, and give you the flexibility to choose the appropriate mix of resources for your applications.

**Step 3: Configure Instance Details**
          Configure the instance to suit your requirements. You can launch multiple instances from the same AMI, request Spot instances to take advantage of the lower pricing, assign an access management role to the instance, and more.

#!/bin/bash

# get admin privileges
sudo su

#install httpd
yum update -y
yum install -y httpd.x86_64
systemctl start httpd.service
systemctl enable httpd.service
echo "<h1>Hello World from $(hostname -f) </h1>" > /var/www/html/index.html

**Step 4: Add Storage**
         Your instance will be launched with the following storage device settings. You can attach additional EBS volumes and instance store volumes to your instance, or edit the settings of the root volume. You can also attach additional EBS volumes after launching an instance, but not instance store volumes.

**Step 5: Add Tags**
          A tag consists of a case-sensitive key-value pair. For example, you could define a tag with key = Name and value = Webserver.
A copy of a tag can be applied to volumes, instances or both.Tags will be applied to all instances and volumes.

**Step 6: Configure Security Group**
          A security group is a set of firewall rules that control the traffic for your instance. On this page, you can add rules to allow specific traffic to reach your instance. For example, if you want to set up a web server and allow Internet traffic to reach your instance, add rules that allow unrestricted access to the HTTP and HTTPS ports. You can create a new security group or select from an existing one below. 

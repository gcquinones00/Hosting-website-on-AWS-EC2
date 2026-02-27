# Hosting-website-on-AWS-EC2
This lab implements a complete cloud-based web hosting workflow using Amazon Web Services (AWS), specifically leveraging Amazon S3, IAM, and Amazon EC2, as outlined in Lab 1: Hosting a Website on AWS EC2.

The objective is to provision and configure AWS infrastructure components required to deploy a static website on a Linux-based EC2 instance.

The implementation includes creating an S3 bucket to store website assets, configuring an IAM role with AmazonS3FullAccess permissions to enable secure instance-to-bucket communication, and defining an EC2 Security Group to control inbound traffic (SSH, HTTP, HTTPS). An EC2 key pair is generated for secure SSH authentication, and a t2.micro Amazon Linux 2 instance is launched and associated with the configured IAM role and security group.

System-level configuration is performed on the instance, including updating packages, installing and enabling the Apache HTTP server (httpd), synchronizing website files from S3 using the AWS CLI, and starting the web service. The deployment is validated by accessing the public IP address of the EC2 instance via a web browser.

This lab demonstrates foundational cloud engineering skills, including infrastructure provisioning, identity and access management, network security configuration, Linux server administration, and cloud-based web application deployment.

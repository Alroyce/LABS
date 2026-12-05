----------------------------------------AWS------------------------------------------------------------------
AWS service	Full form / Name	Usage in DevOps
EC2	Elastic Compute Cloud	Hosting Jenkins, applications and build servers

VPC	Virtual Private Cloud	Creating isolated cloud networks
IAM	Identity and Access Management	Managing users, roles and permissions

S3	Simple Storage Service	Storing artifacts, backups and Terraform state files
EBS	Elastic Block Store	Persistent disk storage for EC2

ELB	Elastic Load Balancing	Distributing application traffic
ASG	Auto Scaling Group	Automatically scaling EC2 instances

Route 53	DNS Service	Domain management and DNS routing
CloudWatch	Monitoring Service	Monitoring metrics, logs and alarms

EKS	Elastic Kubernetes Service	Managing Kubernetes clusters

-------------------------------------EC2 Instance-------------------------------

= EC2 stands for Elastic Compute Cloud. 
It is an AWS service that provides virtual servers in the cloud to run applications, websites, databases and DevOps tools.

Instead of purchasing a physical server, we can create an EC2 instance based on our CPU, memory, storage and networking requirements.

AWS - achitecture
AWS Cloud --> VPC --> Subnet --> Security Group --> [EC2 instance - (linux/windows -- CPU, RAM , Applications, EBS Storage].

## Most production workloads start with General Purpose instances (such as the M family).

5. How to connect to an EC2 Linux instance
= ssh -i key.pem ubuntu@PUBLIC_IP

6. What is an EC2 instance?
= EC2 is an AWS compute service that provides scalable virtual servers to deploy, manage and run applications in the cloud.

7. What is the difference between stopping and terminating an EC2 instance?
Stopping shuts down the instance temporarily while retaining EBS volumes. 
Terminating permanently deletes the instance. 
Attached EBS volume deletion depends on the Delete on Termination configuration.

8. What will you do if an EC2 instance is not accessible through SSH?
- Check the EC2 instance state.
- Verify system and instance status checks.
- Check security group port 22.
- Verify NACL and route table configuration.
- Check public IP and private key.
- Verify SSH service status and system logs using an alternative access method.

How do you monitor an EC2 instance...?
= Using AWS CloudWatch for CPU utilization, network metrics and status checks. 
For memory utilization, filesystem utilization and additional operating system metrics, we can configure the CloudWatch Agent.

What will you do if EC2 CPU utilization reaches 100%...?
= Identify the high CPU-consuming process using top or ps, investigate application logs,
  check CloudWatch metrics, identify the root cause and take appropriate corrective action, such as optimizing the application or scaling the instance.

How have you used EC2 in your project?
= I have hands-on experience provisioning and configuring Linux EC2 instances in AWS. I have used EC2 instances to configure Jenkins, Maven and Docker for CI/CD pipelines. 
  I have also worked with Terraform for infrastructure provisioning, security group configuration, SSH connectivity, Linux service management 
  and troubleshooting system-related issues.

----------------------------------VPC	Virtual Private Cloud--------------------------------------------------------------------------

# AWS - Amazon VPC is a logically isolated virtual network within AWS where we can launch and manage AWS resources such as EC2 instances.

# It allows us to control the IP address range, subnets, routing, network connectivity and security of our cloud infrastructure.





-----------------------------------------------------------------------------------------------------------------------------------------------------------


# If an interviewer asks, "Why do we use S3 in DevOps?", you can answer:

We use AWS S3 in DevOps mainly for storing build artifacts, application backups, logs, and Terraform state files. 
We also integrate S3 with Jenkins CI/CD pipelines to store and retrieve application artifacts during deployment. 
It provides scalable, durable, and highly available object storage."

My suggestion: Learn one practical project: create an S3 bucket, upload a Java JAR file from Jenkins, and download it on an EC2 instance.
This will help you understand how S3 is used in real-world DevOps projects.

AWS -- VPC -- INTERNET GATEWAY -- SUBNET (select vpc) -- [ Public and Private subnet ] -- ROUTE TABLE ( Route Table ) 
    -- Edit Route Tables ( Internet Gateway ) -- edit subnet associations.  






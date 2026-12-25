# Highly Available Web Application Using AWS EC2, ALB and Auto Scaling

## Project Overview

Deployed a scalable web application on AWS using Amazon EC2, Application Load Balancer (ALB), Auto Scaling Group (ASG) and Nginx.

The application displays the private IP address and hostname of the EC2 instance serving the user's request. This demonstrates how an Application Load Balancer distributes incoming traffic across multiple EC2 instances.

The architecture is designed to support high availability, automatic instance replacement and horizontal scaling.

## Architecture Diagram

![AWS Architecture](screenshots/architecture1.png)

## Technologies Used

- Amazon EC2
- Application Load Balancer (ALB)
- Auto Scaling Group (ASG)
- EC2 Launch Template
- Target Groups
- Amazon VPC
- Security Groups
- Nginx
- HTML and Bash Scripting

## Project Configuration

| Parameter | Configuration |
|---|---|
| AWS Region | us-east-1 |
| Application Type | Static Website |
| Web Server | Nginx |
| Load Balancer | Application Load Balancer |
| Minimum Capacity | 1 |
| Desired Capacity | 2 |
| Maximum Capacity | 4 |

## Implementation

### 1. EC2 Launch Template

Created a Launch Template to standardize EC2 instance configuration and automate web application deployment.

The Launch Template defines:

- Amazon Machine Image (AMI)
- EC2 instance type
- Security Group
- User Data script

The User Data script automatically installs Nginx, creates the HTML webpage and starts the web server whenever a new instance is launched.

### 2. Automated Website Deployment

The following Bash script was used in the Launch Template's User Data section.
Each EC2 instance generates its own webpage containing its private IP address and hostname during initialization.

### 3. Target Group

Created a Target Group to manage the EC2 instances receiving application traffic.

The Target Group acts as an integration point between the Application Load Balancer and Auto Scaling Group.

**Purpose:**

- Registers EC2 instances as targets.
- Monitors application health.
- Identifies healthy and unhealthy instances.
- Allows the ALB to distribute traffic to healthy targets.

Recommended health check configuration:

| Parameter | Value |
|---|---|
| Target Type | Instances |
| Protocol | HTTP |
| Port | 80 |
| Health Check Path | / |
| Success Code | 200 |

### 4. Application Load Balancer

Configured an internet-facing Application Load Balancer to distribute incoming HTTP requests across registered EC2 instances.

**Connectivity:**

- Configured the ALB across multiple Availability Zones.
- Configured an HTTP listener.
- Connected the listener to the Target Group.
- Accessed the application using the ALB DNS name.

The ALB provides a single entry point for users, eliminating the need to access individual EC2 instances directly.

### 5. Auto Scaling Group

Configured an Auto Scaling Group using the Launch Template and integrated it with the Target Group.

| Scaling Parameter | Capacity | Purpose |
|---|---|---|
| Minimum | 1 | Minimum number of instances maintained |
| Desired | 2 | Normal target number of instances |
| Maximum | 4 | Maximum permitted number of instances |

The Auto Scaling Group automatically manages the EC2 instance lifecycle and maintains the desired capacity.

When integrated with the Target Group, newly launched instances are automatically registered to receive application traffic after becoming healthy.

## Application Request Workflow

```text
                  User
                    |
                    v
              ALB DNS Name
                    |
                    v
       Application Load Balancer
                    |
             HTTP Listener
                    |
                    v
              Target Group
               /        \
              v          v
          EC2-01       EC2-02
           Nginx        Nginx
              \          /
               ----------
           Auto Scaling Group
           Min: 1 | Desired: 2
                Max: 4
```

### How It Works

1. The user accesses the application through the ALB DNS name.
2. The Application Load Balancer receives the HTTP request.
3. The listener forwards the request to the configured Target Group.
4. The ALB selects a healthy EC2 instance.
5. Nginx processes the request and returns the static webpage.
6. The webpage displays the responding instance's private IP address and hostname.
7. Subsequent requests may be forwarded to another healthy EC2 instance.

The Auto Scaling Group manages instance capacity independently of the user request flow.

## Application Output and Verification

The application was successfully accessed through the same Application Load Balancer DNS name.

### First EC2 Instance

![First EC2 Response](screenshots/ec2-response-1.webp)

- Private IP: `172.31.87.70`
- Hostname: `ip-172-31-87-70.ec2.internal`

### Second EC2 Instance

![Second EC2 Response](screenshots/ec2-response-2.webp)

- Private IP: `172.31.71.10`
- Hostname: `ip-172-31-71-10.ec2.internal`

### Observed Results

| Observation | Result |
|---|---|
| Application accessible through ALB | Successful |
| Nginx website deployment | Successful |
| Requests served by different EC2 instances | Successful |
| Private IP displayed on webpage | Successful |
| Common ALB endpoint | Successful |

The different private IP addresses displayed through the same ALB endpoint demonstrate successful traffic distribution between EC2 instances.

## Health Checks and Automatic Recovery

Health checks allow the Application Load Balancer to monitor the availability of registered EC2 instances.

### Instance Failure Scenario

If an EC2 instance fails:

1. The ALB health check detects the unhealthy target.
2. The ALB stops forwarding requests to that instance while healthy targets remain available.
3. The remaining healthy instance continues serving application traffic.
4. The Auto Scaling Group detects an unhealthy instance through its configured health checks.
5. The ASG replaces the failed instance to restore the desired capacity.
6. The Launch Template automatically configures the replacement instance.
7. The new instance registers with the Target Group.
8. After passing health checks, the new instance starts receiving traffic.

```text
Normal State
EC2-01 Healthy + EC2-02 Healthy
              |
              v
Instance Failure
EC2-01 Failed + EC2-02 Healthy
              |
              v
Automatic Replacement
EC2-03 Launching + EC2-02 Healthy
              |
              v
Recovered State
EC2-03 Healthy + EC2-02 Healthy
```

ELB health checks must be enabled in the Auto Scaling Group to trigger replacement based on application-level health failures.

This section describes the expected recovery mechanism. Instance failure testing must be performed separately to verify automatic recovery.

## Scaling Mechanism

### Scale-Out

When a configured scaling policy detects increased demand, the Auto Scaling Group can launch additional EC2 instances up to the maximum capacity of four.

### Scale-In

When demand decreases, the scaling policy can reduce the number of instances to the configured minimum capacity of one.

### Self-Healing

If an instance becomes unhealthy, the Auto Scaling Group replaces it to maintain the current desired capacity.

Capacity limits alone do not trigger demand-based scaling. A dynamic scaling policy must also be configured.

## Security Configuration

Recommended Security Group configuration:

| Security Group | Port | Source |
|---|---|---|
| ALB-SG | HTTP 80 | 0.0.0.0/0 |
| EC2-SG | HTTP 80 | ALB-SG |

This configuration allows users to access the application through the Load Balancer while restricting direct HTTP access to backend instances.


## Key Features

- Automated EC2 application deployment
- Application Load Balancing
- Multi-AZ architecture
- Horizontal scaling capability
- Health monitoring
- Automatic instance replacement capability
- Centralized application access

## Learning Outcomes

- EC2 Launch Template configuration
- Automated deployment using User Data
- Application Load Balancer configuration
- Target Group integration
- Auto Scaling capacity management
- Health checks and failure recovery
- High availability architecture

## Conclusion

Successfully deployed a web application using Amazon EC2, Nginx, Application Load Balancer and Auto Scaling.

The observed application responses demonstrate successful load distribution across multiple EC2 instances. The architecture provides the foundation for scalable and fault-tolerant application deployment.

For stronger production availability, the minimum capacity should be at least two, with instances distributed across multiple Availability Zones.

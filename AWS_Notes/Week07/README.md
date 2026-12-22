# Week 07 — EC2 Review and Multi-tier Application Preparation

**Class date:** 2026-10-20 (Tuesday)

[Previous week](../Week06/README.md) | [Course index](../README.md) | [Next week](../Week08/README.md)

## Account and environment review
The teacher shared the AWS Builder ID signup link and reviewed account access and account removal. Builder ID and a full AWS account are distinct identities; confirm that the selected lab environment actually provides access to EC2 resources.

The record on 20 October contains mainly screenshots and the Apache User Data script. The following is a review/preparation note rather than a claim that each load balancing step was shown on this date.

## Reusable web server configuration
To deploy multiple identical instances, install Apache from the same User Data script and include a hostname on the index page. A **launch template** can represent this configuration: AMI, instance type, security groups and User Data.

## Load balancing and scaling concepts
- **Target group:** a collection of servers receiving traffic from a load balancer.
- **Application Load Balancer (ALB):** routes HTTP/HTTPS requests at the application layer.
- **Auto Scaling Group (ASG):** maintains a desired number of EC2 instances and can adjust capacity.
- **Health check:** a request used to determine whether the application is ready to receive traffic.

```
Client -> ALB -> Target group
                  |      |
                 EC2    EC2
                  \      /
                 Private database
```

## Practice preparation
Create a web security group allowing inbound HTTP from the ALB security group, and give the ALB a security group accepting HTTP from clients. Use separate subnets in distinct AZs for the ALB. Configure the target group's health check path, e.g. `/`, and test the response with curl.

```bash
curl -I http://ALB_DNS_NAME/
curl http://ALB_DNS_NAME/
```

A 200 response indicates the requested page is available; target health must also be verified in the console. The next meeting included the HTTPS load balancer tutorial.

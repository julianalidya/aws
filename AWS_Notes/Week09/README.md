# Week 09 — AWS Practical Review: VPC, LAMP and Load Balancing

**Class date:** 2026-11-03 (Tuesday)

[Previous week](../Week08/README.md) | [Course index](../README.md) | [Next week](../Week10/README.md)

## Class record
The 3 November chat has few text messages. The teacher shared MariaDB and LAMP references. My related AWS practical project in early November combined VPC, EC2, a private database, an ALB and Auto Scaling. The notes below summarize the practical architecture rather than inventing a detailed new lecture.

## My AWS practical architecture
The project used `us-east-1` (N. Virginia) and the VPC named `testvpc`.

```
Browser -> DNS / HTTPS -> testvpc-alb
                             |
                        web target group
                         /                              web EC2    web EC2
                         \         /
                       private MySQL

Private subnet outbound -> NAT Gateway -> Internet Gateway
```

### Network checklist
- VPC and non-overlapping public/private subnet CIDR blocks.
- Internet Gateway attached to the VPC.
- Public route table: default route to Internet Gateway.
- Private route table: default route to NAT Gateway.
- Security groups for the ALB, web servers and database, with only required paths permitted.

### Application checklist
- Apache or Flask web application started successfully.
- Database installed and reachable from web layer using a private address.
- Target group health check configured, with the ASG maintaining two web instances.
- HTTP response through the ALB; DNS record and HTTPS configured separately.
- PHP database page should return `connect OK!` and the database records when connectivity and permissions are configured.

```bash
curl -I http://ALB_DNS_NAME/
curl -I https://YOUR_DOMAIN/
mariadb -h PRIVATE_DB_IP -u DB_USER -p
```

When working on the project, I configured HTTPS and checked web access. A separate database page and target health evidence were also part of the verification checklist.

## Common errors
If an ALB reports unhealthy targets, check the health path, security group and service port. A private database timeout usually indicates networking or security group problems. A PHP connection error can also be caused by login permissions, wrong password or the bind address.

Class references: [MariaDB](https://github.com/stereomp3/note/blob/main/linux/112semester01/04.md#Mariadb) and [LAMP](https://github.com/stereomp3/note/blob/main/linux/111semester01/13-.md#LAMP).

# Week 16 — Semester Review and Practical Application

**Class date:** 2026-12-22 (Tuesday)

[Previous week](../Week15/README.md) | [Course index](../README.md)

## Review and submission
The teacher announced on 1 December that teaching would continue through Week 15 and lecture notes were due in Week 16, before 24 December. The Telegram export ends on 15 December, so this entry is a semester review for 22 December rather than a new lecture record.

## Whole-semester architecture
```
Browser
   |
DNS / HTTPS
   |
Application Load Balancer
   |
Web EC2 instances (Auto Scaling)
   |
Private database (MariaDB / RDS)

Static files -> S3
Container image -> ECR -> ECS
Webhook -> Flask / Lambda -> LINE API
Automation -> AWS CLI / Terraform
```

## Review of major AWS services
| Service | What I learned |
|---|---|
| IAM / MFA | Account access and authentication |
| EC2 | Virtual machines and User Data |
| EBS | Block storage, mounting and snapshots |
| VPC | Subnets, routes, gateways and security groups |
| RDS | Managed relational database and TLS connection |
| ALB / ASG | HTTP traffic distribution and instance scaling |
| S3 | Object storage, public static sites and CORS |
| Lambda | Event-driven functions |
| Elastic Beanstalk | Managed application deployment |
| ECR / ECS | Container images and orchestration |
| Terraform | Reproducible infrastructure |

## Practical verification
A normal troubleshooting workflow is to test one layer at a time:

```bash
aws sts get-caller-identity
sudo systemctl status apache2
sudo ss -lntp
curl http://localhost
curl -I https://YOUR_DOMAIN
```

- For EC2, verify the correct region and instance status.
- For a failed website, verify local service before public networking.
- For an ALB, review listener and target health.
- For database connections, check route, security group and database credentials.
- For HTTPS, check DNS, TLS certificate validity and the service listening on port 443.
- For a webhook, verify the local port, tunnel and signature handling.

## Later practical work
Some related exercises from my Linux practical final also reinforced AWS course concepts: installing Apache/PHP and MySQL, accessing Apache from an EC2 public domain, using Flask and ngrok for LINE webhooks, and sending mail from Python. These screenshots are included under the relevant weekly topics; they are not AWS class attendance evidence.

## Resource cleanup and security
Once a lab is finished, terminate unwanted EC2 instances, remove Auto Scaling groups and load balancers, delete unused databases, remove NAT gateways and review EBS volumes, snapshots, public addresses and S3/ECR storage. Check the billing dashboard afterward. Never push AWS access keys, private SSH keys, database passwords, LINE tokens or SMTP credentials into GitHub.

**Conclusion:** AWS combines individual services into a complete application architecture. The most important lesson is understanding how networking, computing, storage, security and automation work together, not only memorizing console steps.

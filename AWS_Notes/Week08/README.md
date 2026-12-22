# Week 08 — Application Load Balancer, DNS and HTTPS

**Class date:** 2026-10-27 (Tuesday)

[Previous week](../Week07/README.md) | [Course index](../README.md) | [Next week](../Week09/README.md)

## Load balancer and Auto Scaling
The teacher reused the Apache User Data script and later shared a tutorial about enabling HTTPS on a load balancer.

1. Create a target group for HTTP port 80 and specify the VPC.
2. Create an internet-facing ALB in public subnets in at least two AZs.
3. Attach the target group to a listener on port 80.
4. Create a launch template with Apache User Data.
5. Create an Auto Scaling Group using that template and attach its target group.
6. Wait until the instances are healthy. Use the ALB DNS name to test the site.

## Domain name and DNS
A domain name is easier to remember than a public IP. The lesson covered domain registration services, email verification and changing name servers to Cloudflare. The teacher emphasized verifying email before configuring A records.

| DNS record | Purpose |
|---|---|
| A | Hostname to IPv4 address |
| CNAME | Hostname to another hostname |
| NS | Authoritative DNS server |

For an EC2 instance with a stable public address, configure an A record. For an ALB, use an appropriate alias/CNAME to the ALB DNS hostname rather than hardcoding its IP.

## HTTPS
HTTPS encrypts HTTP traffic using TLS and lets a browser verify the hostname. For an ALB, request a certificate in ACM in the same region as the ALB, validate ownership through DNS, and create an HTTPS listener on port 443. Forward to the application target group. An HTTP listener can redirect traffic to HTTPS.

For a standalone Apache EC2 server, enable SSL/TLS and install a valid certificate instead. Opening 443 in a security group alone does not start an HTTPS service.

```bash
sudo ss -lntp | grep -E ':80|:443'
curl -I https://YOUR_HOSTNAME
```

## Related final-exam practice
The later final-exam EC2 Apache page loaded through a public domain without a visible browser warning. This is a standalone Apache example, not a screenshot of the ALB.

![Apache web page through public hostname](../assets/final-https-apache.png)

Class reference: [Cloudflare](https://www.cloudflare.com/zh-tw/).

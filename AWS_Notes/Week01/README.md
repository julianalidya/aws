# Week 01 — Introduction to AWS and Cloud Computing

**Class date:** 2026-09-08 (Tuesday)

[Course index](../README.md) | [Next week](../Week02/README.md)

## Cloud computing
Cloud computing provides computing resources through the Internet instead of requiring us to buy and maintain physical servers. AWS offers computing, networking, storage, databases and managed services. A cloud server can be created when needed and removed after the experiment.

- **IaaS**: infrastructure such as EC2 virtual machines; we manage the operating system and application.
- **PaaS**: an environment for deploying an application with less infrastructure management.
- **SaaS**: a complete application that is used as a service.
- **Region**: a geographical area containing multiple Availability Zones; an AZ is an isolated location within a region.

## AWS account and console
The first class introduced AWS and the account creation process. The teacher reminded us to prepare a Visa/Mastercard credit or debit card before class, if needed for the chosen account type. AWS Management Console is the web interface for creating and checking resources.

1. Open the AWS website and register using the required account information.
2. Complete verification and sign in to the AWS console.
3. Check the selected region before making resources.
4. Explore EC2, VPC, S3 and Billing dashboards.
5. Check the billing and free-tier conditions for the account before creating resources.

## Billing and responsibility
AWS charges for some resources even when they are not actively being used. Stopping an EC2 instance does not necessarily stop storage charges. NAT gateways, public IPv4 addresses, databases and load balancers should be removed when no longer needed. Set a budget alert, but remember it is not a spending limit. Root credentials should not be used for ordinary programming tasks.

## Class references
- [AWS website](https://aws.amazon.com/tw/)
- [Lecture references shared by the teacher](https://github.com/z22756392z/AWS_Note/tree/main)
- [Additional AWS course notes](https://hackmd.io/@jenny126/AWS/%2FruDgGNGZRZ61bWg1U9dzhQ)

**Main point:** cloud resources are flexible, but resource management, security and billing are still our responsibility.

# Week 03 — EC2 User Data and EBS

**Class date:** 2026-09-22 (Tuesday)

[Previous week](../Week02/README.md) | [Course index](../README.md) | [Next week](../Week04/README.md)

## EC2 User Data
User Data is a script provided when an instance is configured. It can automate package installation and initial setup so we do not need to repeat the same commands manually on every web server. On Ubuntu the following class script installs Apache and displays the instance hostname:

```bash
#!/bin/bash
apt update -y
apt install -y apache2
systemctl start apache2
systemctl enable apache2
echo "<h1>Hello World from $(hostname -f)</h1>" > /var/www/html/index.html
```

Paste this into User Data at launch, wait for initialization, and access the public IP via HTTP. `$(hostname -f)` is useful for showing which server responded.

### Check the installation
```bash
systemctl status apache2
cat /var/www/html/index.html
curl http://localhost
sudo tail /var/log/cloud-init-output.log
```

## Elastic Block Store (EBS)
EBS provides persistent block storage attached to EC2. A root volume contains the operating system, while an additional volume can store project files or database data. EBS snapshots provide point-in-time backups of the volume.

The teacher explained that a default root EBS volume may be deleted when its EC2 instance is terminated. Whether deletion happens depends on the **Delete on termination** setting. Extra volumes may remain and continue to generate charges.

| Action | Meaning |
|---|---|
| Reboot | Restart the OS |
| Stop | Shut down the instance; EBS may remain |
| Terminate | Permanently delete the instance |
| Snapshot | Save a backup of volume blocks |

## VPC preparation
For later exercises, it is useful to separate the web layer and database layer into subnets. A public subnet needs a route to an Internet Gateway and a public address for direct internet access. A private subnet normally has no direct inbound internet route. A NAT gateway can provide outbound internet access for private instances.

Class reference: [AWS lab notes](https://hackmd.io/@jenny126/AWS/%2Fhf1UK-SvRdSsTpuYap5dlA).

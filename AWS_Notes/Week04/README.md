# Week 04 — EBS Mounting, VPC and MariaDB

**Class date:** 2026-09-29 (Tuesday)

[Previous week](../Week03/README.md) | [Course index](../README.md) | [Next week](../Week05/README.md)

## Attach and mount an EBS volume
The teacher demonstrated that a newly attached data volume can be formatted directly and mounted without partitioning when the lab uses the entire disk. First inspect the real device name, which may be different from the name shown in the console.

```bash
lsblk -f
# Example only: replace /dev/xvdf with the actual new empty device.
sudo mkfs.ext4 /dev/xvdf
sudo mkdir -p /data
sudo mount /dev/xvdf /data
findmnt /data
echo "EBS test" | sudo tee /data/test.txt
cat /data/test.txt
```

Never run mkfs on a disk containing data. To mount again after reboot, use the filesystem UUID in `/etc/fstab`; verify with `sudo mount -a`. Extra EBS volumes need to be checked and manually deleted if they remain after terminating EC2.

## VPC network architecture
```
Internet
   |
Internet Gateway
   |
Public subnet: web EC2
   |
Private subnet: database EC2
   |
MariaDB (TCP 3306)
```

A NAT Gateway in a public subnet permits a private subnet to download packages without exposing its instances directly to the Internet. The public route table points to IGW; the private route table points to NAT. Security groups should permit database access only from the web server's security group.

## MariaDB installation and remote connection
On the database instance:

```bash
sudo apt update
sudo apt install -y mariadb-server
sudo mariadb-secure-installation
sudoedit /etc/mysql/mariadb.conf.d/50-server.cnf
```

Set `bind-address = 0.0.0.0` for the private network lab, then restart:

```bash
sudo systemctl restart mariadb
sudo ss -lntp | grep 3306
sudo mariadb
```

Create a dedicated database account instead of exposing the administrator account:

```sql
CREATE DATABASE testdb;
CREATE USER 'webapp'@'10.0.%' IDENTIFIED BY 'REPLACE_WITH_STRONG_PASSWORD';
GRANT SELECT, INSERT, UPDATE, DELETE ON testdb.* TO 'webapp'@'10.0.%';
FLUSH PRIVILEGES;
```

From the web server, install the client and test the private IP:

```bash
sudo apt install -y mariadb-client
mariadb -h PRIVATE_DB_IP -u webapp -p testdb
```

The original class used remote root login for demonstration; this version uses a limited account to avoid publishing insecure credentials.

## Cleanup
Delete dependent instances, NAT Gateway (wait until deleted), then remove routes and detach/delete the Internet Gateway before deleting the VPC. Check separately for EBS volumes and allocated public addresses.

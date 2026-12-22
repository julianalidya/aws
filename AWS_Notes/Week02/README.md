# Week 02 — MFA, EC2 and a Basic Web Server

**Class date:** 2026-09-15 (Tuesday)

[Previous week](../Week01/README.md) | [Course index](../README.md) | [Next week](../Week03/README.md)

## Multi-factor authentication (MFA)
MFA adds another verification factor to a password, reducing the risk of an unauthorized login. In class the teacher explicitly asked us to configure an MFA device and confirm that we could log in with it. An authenticator app can generate a short-lived code; passkeys or security keys can also be used where supported. Store recovery information safely and never publish MFA QR codes.

## Amazon EC2
Elastic Compute Cloud (EC2) provides virtual machines. An AMI supplies the operating system; the instance type specifies CPU and memory; a key pair provides SSH access, and a security group controls network access.

### Launch a basic Ubuntu instance
1. Choose a region and open EC2 > Instances > Launch instances.
2. Choose Ubuntu, select an appropriate instance type and create/select a key pair.
3. Configure network and security group. Allow SSH (TCP 22) only from the administrator's IP and HTTP (TCP 80) for the demo website.
4. After the instance starts, obtain the public address and connect.

```bash
chmod 400 my-key.pem
ssh -i my-key.pem ubuntu@PUBLIC_IP
sudo apt update
sudo apt install -y apache2
sudo systemctl enable --now apache2
echo '<h1>Hello from AWS</h1>' | sudo tee /var/www/html/test.htm
curl http://localhost/test.htm
```

Open `http://PUBLIC_IP/test.htm` in a browser. The teacher shared URLs ending in `test.htm` and `hi.htm` during this class; the EC2/Apache steps above are a practical reconstruction of the web-server exercise.

## Troubleshooting
- Connection timed out: check public IP, route, security group and system firewall.
- Permission denied (publickey): check the username, key and permissions.
- 404: verify the document root and file name.
- AWS public IP may change after stopping and starting an instance if no stable address is assigned.

## Related practice from the final exam
The screenshot below shows SSH and SCP testing on a local Ubuntu VM, illustrating the same connection and file-transfer commands used with EC2 (not a screenshot of the Week 2 class).

![SSH and SCP practice](../assets/final-ssh-and-scp.png)

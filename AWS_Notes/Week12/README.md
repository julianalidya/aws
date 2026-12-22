# Week 12 — HTTPS Certificates, Amazon S3 and AWS CLI

**Class date:** 2026-11-24 (Tuesday)

[Previous week](../Week11/README.md) | [Course index](../README.md) | [Next week](../Week13/README.md)

## SSL/TLS and Cloudflare
The class discussed HTTPS certificates using Cloudflare and Let's Encrypt. HTTPS requires a certificate trusted by the browser and valid for the requested hostname. A self-signed certificate can encrypt traffic but normally triggers a trust warning.

For an Apache server, configure the hostname, make port 443 available, install a matching certificate, enable the SSL virtual host and restart/reload Apache. Validate using the actual domain.

```bash
sudo apache2ctl configtest
sudo ss -lntp | grep 443
curl -I https://YOUR_DOMAIN
```

## Amazon S3
S3 is object storage, not a normal mounted disk. A **bucket** contains objects, each identified by a key. S3 can store images, backups and static web files. It does not execute PHP.

### Static website hosting
1. Create a bucket with a unique name.
2. Upload `index.html` and other public web assets.
3. In Properties, enable static website hosting and set the index document.
4. For this public demo bucket only, explicitly allow public object reads and configure the necessary public-access settings.
5. Open the website endpoint.

A sample read-only policy from the class (replace the placeholder with the bucket name):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::YOUR_PUBLIC_DEMO_BUCKET/*"
  }]
}
```

Never apply this to a bucket holding private information. An alternative architecture uses CloudFront with a private S3 origin.

## S3 commands
```bash
aws s3 ls
aws s3 cp hi.htm s3://YOUR_BUCKET/
aws s3 ls s3://YOUR_BUCKET/
aws s3 cp s3://YOUR_BUCKET/hi.htm ./downloaded.htm
```

Verify the correct account and bucket before uploads and deletions. Remove the demo objects/bucket after use if no longer needed.

References: [S3 CLI example shared in class](https://blog.gtwang.org/linux/linux-aws-command-upload-download-s3-file-tutorial-examples/) and [HTTPS setup reference](https://realnewbie.com/posts/beginner-guide-configure-https-ssl-with-cloudflare-lets-encrypt-apache).

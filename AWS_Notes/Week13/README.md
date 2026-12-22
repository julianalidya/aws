# Week 13 — S3 Custom Domain, CORS and Python Email

**Class date:** 2026-12-01 (Tuesday)

[Previous week](../Week12/README.md) | [Course index](../README.md) | [Next week](../Week14/README.md)

## Custom domain for S3 static website
The lesson explained how to replace a website hostname using S3 and Cloudflare. When using a DNS alias directly to an S3 website endpoint, the bucket name must match the requested hostname. S3 buckets cannot be renamed; create a new bucket and copy the website assets.

1. Set up a bucket matching the new fully qualified hostname.
2. Enable website hosting and public read for the public site assets.
3. Configure the Cloudflare DNS record pointing to the correct website endpoint.
4. Test the custom domain.

Cloudflare Proxy can provide CDN capabilities and browser-facing TLS. The S3 website endpoint itself uses HTTP. Flexible TLS was demonstrated for this lab, meaning the client-to-Cloudflare connection is encrypted but Cloudflare-to-origin is not. This is **not end-to-end encryption**. For a production design, use a supported HTTPS origin such as CloudFront with private S3 and secure origin access.

The teacher also introduced Cloudflare Turnstile, a challenge tool for limiting automated abuse, and mentioned that proxied DNS can obscure the origin IP where configured correctly.

## Cross-Origin Resource Sharing (CORS)
Browser JavaScript is restricted by the same-origin policy. If a website in one bucket requests a resource from a different origin (for example, `extra.html` in another bucket), the destination must explicitly allow the first origin via CORS.

```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET"],
    "AllowedOrigins": ["http://YOUR_FIRST_WEBSITE_ENDPOINT"],
    "ExposeHeaders": [],
    "MaxAgeSeconds": 3000
  }
]
```

CORS does not grant S3 object access on its own; IAM and bucket policies still determine permissions. The origin includes the scheme, hostname and port. Check the browser network panel when a request is blocked.

## Sending email with Python
The teacher demonstrated sending Gmail via SMTP over SSL (port 465). An app password is used where supported and must not be exposed in the source code.

```python
import smtplib
from email.message import EmailMessage
from getpass import getpass

sender = input('Sender Gmail: ')
receiver = input('Receiver email: ')
password = getpass('App password: ')

msg = EmailMessage()
msg['From'] = sender
msg['To'] = receiver
msg['Subject'] = 'Test email'
msg.set_content('This email was sent from Python.')

with smtplib.SMTP_SSL('smtp.gmail.com', 465) as smtp:
    smtp.login(sender, password)
    smtp.send_message(msg)

print('Email sent successfully.')
```

## Related final-exam practice
The later email exercise printed a success message after sending through SMTP.

![Email sent successfully from the Python script](../assets/final-email-sent.png)

The teacher also announced that lecture notes should be submitted in Week 16, before 24 December.

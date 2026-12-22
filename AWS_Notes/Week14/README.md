# Week 14 — Docker, ECR, ECS and Cloudflare Tunnel

**Class date:** 2026-12-08 (Tuesday)

[Previous week](../Week13/README.md) | [Course index](../README.md) | [Next week](../Week15/README.md)

## Docker containers
A container bundles an application with dependencies and runs in an isolated process environment. An image is the template; a container is its running instance. Unlike a VM, containers share the host kernel.

```bash
docker pull ubuntu/apache2:latest
docker run -d --name apache2-container -p 8080:80 ubuntu/apache2:latest
docker ps
docker exec -it apache2-container bash
```

Host port 8080 forwards to container port 80. Open `http://localhost:8080`. Create a custom image (the class also tested `apache2:v1` on port 8081):

```dockerfile
FROM ubuntu/apache2:latest
COPY index.html /var/www/html/index.html
```

```bash
docker build -t apache2:v1 .
docker run -d --name apache-demo -p 8081:80 apache2:v1
```

## Amazon ECR
Elastic Container Registry stores container images. Create a repository, then tag and push the image after authenticating Docker.

```bash
aws sts get-caller-identity
REGION=us-east-2
REGISTRY=ACCOUNT_ID.dkr.ecr.us-east-2.amazonaws.com
aws ecr get-login-password --region "$REGION" |   docker login --username AWS --password-stdin "$REGISTRY"
docker tag apache2:v1 "$REGISTRY/apache2:v1"
docker push "$REGISTRY/apache2:v1"
```

## Amazon ECS
Elastic Container Service orchestrates containers. A task definition describes the image, CPU, memory, networking and port mappings. A task is a running copy of the definition; a service keeps the desired number of tasks running in a cluster. Fargate can run containers without managing EC2 worker servers.

The teacher introduced the task execution role and the managed policy `AmazonECSTaskExecutionRolePolicy`. Execution roles allow ECS to fetch images/logs; task roles grant permissions to the app itself.

To clean up, scale down/delete services, stop standalone tasks, remove the cluster and check related ALB, ECR images and networking resources.

## Cloudflare Tunnel
A tunnel exposes a local web application using an outbound connection from the local machine, without opening a public inbound port directly. The teacher demonstrated a local Flask app on port 5000 and a configuration for a public HTTPS hostname.

```yaml
tunnel: YOUR_TUNNEL_ID
credentials-file: /home/user/.cloudflared/YOUR_TUNNEL_ID.json
ingress:
  - hostname: flask.example.com
    service: http://localhost:5000
  - service: http_status:404
```

Configure the tunnel and DNS for your own domain, run cloudflared and test the hostname. Treat tunnel credentials as secrets. This is similar to the ngrok use case, but the setup and DNS management differ.

## Terraform preview
The class also introduced Infrastructure as Code: configuration files describe resources, allowing changes to be reviewed and reproduced. See Week 15 for the full Terraform practice.

References: [FRP project](https://github.com/fatedier/frp), [Cloudflare Tunnel tutorial shared by teacher](https://blog.miniasp.com/post/2025/04/09/How-to-install-and-configure-Cloudflare-Tunnel-service-on-Ubuntu).

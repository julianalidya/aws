# Week 10 — Python Flask, uv and AWS CLI

**Class date:** 2026-11-10 (Tuesday)

[Previous week](../Week09/README.md) | [Course index](../README.md) | [Next week](../Week11/README.md)

## Python development with uv
uv manages Python projects and dependencies. A virtual environment separates project packages from system Python.

```bash
uv init hello-flask --python 3.12
cd hello-flask
uv add flask
```

Create `app.py`:

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return 'Hello, World!'

if __name__ == '__main__':
    app.run(port=5000)
```

```bash
uv run python app.py
# in another terminal
curl http://localhost:5000
```

Flask routes map a URL path to a Python function. The development server is suitable for testing, not production deployment.

## AWS CLI
AWS CLI provides terminal commands to interact with AWS services. In contrast with the Management Console, CLI commands can be used in scripts, enabling repeatable operations. Install the CLI from the official distribution for the OS and check the version.

```bash
aws --version
aws configure
aws sts get-caller-identity
aws ec2 describe-vpcs --region us-east-1
```

Use appropriate IAM permissions and avoid storing credentials in Git. Prefer short-lived credentials when available.

## Create a VPC through CLI
The class demonstrated creating a VPC with a command instead of clicking in the console.

```bash
aws ec2 create-vpc   --region us-east-1   --cidr-block 10.0.0.0/16   --instance-tenancy default   --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=yourvpc}]'
```

The command returns JSON including the VPC ID. List and verify the resource:

```bash
aws ec2 describe-vpcs --region us-east-1
```

After practice and after removing any dependent resources, delete the unused VPC with `aws ec2 delete-vpc --vpc-id VPC_ID --region us-east-1`.

## CLI vs console
Console is convenient for exploring new services. CLI supports scripting and makes commands easier to repeat, but requires attention to region, permissions and resource IDs.

# Week 15 — Terraform and Infrastructure as Code

**Class date:** 2026-12-15 (Tuesday)

[Previous week](../Week14/README.md) | [Course index](../README.md) | [Next week](../Week16/README.md)

## Imperative vs declarative
An imperative approach tells the system the steps to execute, whereas a declarative approach describes the intended final state. Terraform uses declarative configuration (HCL) to manage cloud infrastructure. Configuration can be reviewed, versioned and reused instead of manually repeating console operations.

## Terraform components
- **Provider:** connects Terraform to a platform such as AWS.
- **Resource:** infrastructure Terraform creates and manages.
- **Data source:** reads information about existing resources.
- **Variable:** makes a configuration reusable.
- **Output:** exposes selected values after execution.
- **State:** keeps track of the relationship between configuration and real resources.
- **Module:** groups reusable configurations.

## VPC and subnet example
The teacher demonstrated a VPC named testvpc and then added a subnet. Use a valid region (the initial class example had a region typo).

`main.tf`:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = var.region
}

resource "aws_vpc" "testvpc" {
  cidr_block = "192.168.0.0/16"
  tags = { Name = "testvpc" }
}

resource "aws_subnet" "web" {
  vpc_id            = aws_vpc.testvpc.id
  cidr_block        = "192.168.1.0/24"
  availability_zone = "${var.region}a"
  tags = { Name = "testvpc-web" }
}

output "vpc_id" {
  value = aws_vpc.testvpc.id
}
```

`variables.tf`:

```hcl
variable "region" {
  type        = string
  default     = "us-east-2"
  description = "AWS region"
}
```

## Terraform workflow
```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output
terraform destroy
```

| Command | Purpose |
|---|---|
| init | Initialize directory and install providers |
| fmt | Format HCL files |
| validate | Check configuration syntax and consistency |
| plan | Preview resource changes |
| apply | Execute changes after confirmation |
| destroy | Delete resources managed by this configuration |

Do not use auto-approve casually. Review the plan before creating or destroying infrastructure. Avoid committing `.terraform/`, sensitive variables, credentials or state to a public repository.

## Resource versus data
A resource such as `aws_vpc` creates/manages a VPC, while a data source reads existing information. The teacher demonstrated querying S3 buckets with a data source; support depends on provider version. Another simple read-only example is:

```hcl
data "aws_caller_identity" "current" {}

output "account_id" {
  value = data.aws_caller_identity.current.account_id
}
```

Terraform can infer dependencies when one resource references another, such as the subnet using `aws_vpc.testvpc.id`.

Class reference: [Terraform installation](https://developer.hashicorp.com/terraform/install) and [AWS VPC resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc).

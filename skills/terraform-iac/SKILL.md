---
name: terraform-iac
description: >
  Terraform IaC modules, state management, workspaces, and drift detection.
  Activate when writing Terraform infrastructure or managing IaC.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Terraform IaC

## When to Activate
- Writing Terraform infrastructure code
- Setting up remote state management
- Creating reusable Terraform modules
- Managing multi-environment infrastructure

## Core Patterns

- **Remote state**: `terraform { backend "s3" { ... } }` — never keep state local in team environments
- **State locking**: DynamoDB table for S3 backend locking — prevents concurrent applies
- **Modules**: Reusable, versioned — `module "vpc" { source = "./modules/vpc" }`; input/output variables
- **Workspaces**: `terraform workspace new staging` — separate state per env; prefer separate backends for prod isolation
- **Variable types**: `string`, `number`, `bool`, `list`, `map`, `object` — type all variables
- **Locals**: `locals { name = "${var.prefix}-${var.env}" }` — computed values, avoid repetition
- **Data sources**: `data "aws_availability_zones" "available"` — fetch existing resource info
- **Provider versioning**: Lock provider versions in `required_providers` — prevents unexpected upgrades
- **Lifecycle rules**: `prevent_destroy = true` on databases; `ignore_changes` for auto-scaling
- **Import**: `terraform import aws_s3_bucket.existing bucket-name` — bring existing resources under management

## Example Usage

```hcl
# main.tf
terraform {
  required_version = ">= 1.8"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 5.0" }
  }
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "production/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-state-lock"
    encrypt        = true
  }
}

locals {
  name = "${var.project}-${var.environment}"
  tags = {
    Project     = var.project
    Environment = var.environment
    ManagedBy   = "terraform"
  }
}

# Reusable module call
module "webapp" {
  source = "./modules/webapp"

  name           = local.name
  instance_count = var.environment == "production" ? 3 : 1
  instance_type  = var.instance_type
  tags           = local.tags
}

# Database with lifecycle protection
resource "aws_db_instance" "main" {
  identifier     = "${local.name}-db"
  engine         = "postgres"
  engine_version = "16.2"
  instance_class = "db.t3.medium"

  lifecycle {
    prevent_destroy       = true
    ignore_changes        = [password]  # Managed by Secrets Manager rotation
  }
}
```

## Key Principles
1. Remote state is mandatory for team use — local state gets lost and causes conflicts
2. Never run `terraform apply` without `terraform plan` first — always review the diff
3. Use modules for anything used in more than one environment — DRY infrastructure
4. `prevent_destroy` on databases and stateful resources — prevents accidental deletion
5. Drift detection: run `terraform plan` in CI regularly — alerts you to manual changes

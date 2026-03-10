# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

Didactic AWS portfolio repository. Each project must have a detailed README written for beginners, explaining every concept, why it exists, and how the pieces connect — not just how to run the code.

## Repository layout

```
aws-projects/
├── CLAUDE.md            # This file — AI assistant instructions
├── README.md            # Root portfolio overview (keep project table up to date)
└── NN-project-name/     # One folder per project, numbered sequentially
    ├── README.md        # Detailed didactic documentation (see standard below)
    ├── terraform/
    │   ├── versions.tf  # Terraform + provider version constraints
    │   ├── variables.tf # All input variables with descriptions and defaults
    │   ├── main.tf      # Resources + locals block for common_tags
    │   └── outputs.tf   # Output values
    └── src/             # Application code (when applicable)
```

## Current project status

| # | Folder | Status | Key services |
|---|--------|--------|-------------|
| 01 | `01-vpc/` | **Complete** | VPC, Subnets, IGW, NAT Gateway |
| 02 | `02-serverless/` | Planned | Lambda, API Gateway |
| 03 | `03-cicd/` | Planned | CodePipeline, CodeBuild |
| 04 | `04-eks/` | Planned | EKS, EC2 |
| 05 | `05-multi-account/` | Planned | AWS Organizations, IAM |

## Terraform conventions

### Versions
- Terraform: `>= 1.5.0`
- AWS provider: `hashicorp/aws ~> 5.0`
- Region is always a variable, defaulting to `us-east-1`

### Tagging pattern
Every resource must carry `local.common_tags` merged with a `Name` tag. The `locals` block lives at the top of `main.tf`:

```hcl
locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}
```

Apply tags like this — never use `common_tags` directly without merging:

```hcl
tags = merge(local.common_tags, {
  Name = "${var.project_name}-<resource-suffix>"
})
```

Additional tags (e.g. `Tier = "public"`) are added inside the same `merge`.

### Multi-AZ resources
Use `count` driven by a list variable, never hardcode AZ names:

```hcl
resource "aws_subnet" "public" {
  count             = length(var.public_subnet_cidrs)
  availability_zone = var.availability_zones[count.index]
  cidr_block        = var.public_subnet_cidrs[count.index]
  ...
}
```

Name resources with `count.index + 1` (1-based): `"${var.project_name}-public-${count.index + 1}"`.

### Variables
Every variable must have both `description` and `default`. Types must be explicit (`string`, `list(string)`, etc.).

```hcl
variable "public_subnet_cidrs" {
  description = "CIDR blocks for public subnets (one per AZ)"
  type        = list(string)
  default     = ["10.0.1.0/24", "10.0.2.0/24"]
}
```

### Outputs
Every output must have a `description`.

```hcl
output "vpc_id" {
  description = "VPC ID"
  value       = aws_vpc.main.id
}
```

### File organization in main.tf
Separate logical sections with banner comments:

```hcl
# ─── VPC ────────────────────────────────────────────────────────────────────
# ─── SUBNETS ────────────────────────────────────────────────────────────────
# ─── INTERNET GATEWAY ───────────────────────────────────────────────────────
# ─── NAT GATEWAY ────────────────────────────────────────────────────────────
# ─── ROUTE TABLES ───────────────────────────────────────────────────────────
```

## README standard for each project

Every project README must include all nine sections in this order:

1. **What you will learn** — bullet list of concepts covered
2. **Context** — why this infrastructure exists / what problem it solves
3. **Architecture diagram** — ASCII art showing how components connect
4. **Component explanations** — each AWS resource explained in plain language with real-world analogies
5. **Terraform file breakdown** — what each `.tf` file does
6. **Prerequisites** — tools needed with install links and version check commands
7. **Step-by-step deploy** — `init`, `plan`, `apply`, `destroy`
8. **Variables table** — name, type, default, description columns
9. **Key concepts glossary** — table with Term / Definition columns

Tone: clear and neutral, beginner-friendly without being condescending. Explain the *why*, not just the *what*.

## Root README.md

The file `README.md` at the repo root is the public portfolio page. When a project is added or reaches completion:
- Update the `🗂️ Projetos` table to list the project with its services and status
- Check off the item in the `🧭 Roadmap` checklist

## Git workflow

- **Commit prefixes:** `feat:` (new project/resource), `docs:` (README changes), `fix:` (bug/correction), `chore:` (tooling/config)
- **Identity:** name `filipelyrio`, email `filipelyrio@gmail.com`
- **Remote:** `https://github.com/filipelyrio/aws-projects.git`
- Always update the root `README.md` project table in the same commit that completes a project

## Naming conventions summary

| Resource | Pattern |
|----------|---------|
| VPC | `{project_name}-vpc` |
| Public subnet | `{project_name}-public-{N}` |
| Private subnet | `{project_name}-private-{N}` |
| Internet Gateway | `{project_name}-igw` |
| NAT Gateway | `{project_name}-nat` |
| NAT EIP | `{project_name}-nat-eip` |
| Public route table | `{project_name}-rt-public` |
| Private route table | `{project_name}-rt-private` |

Follow the same `{project_name}-{component}` pattern for resources in future projects.

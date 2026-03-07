# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

Didactic AWS portfolio repository. Each project must have a detailed README written for beginners, explaining every concept, why it exists, and how the pieces connect — not just how to run the code.

## Project structure

Each project lives in its own numbered folder (`01-vpc/`, `02-serverless/`, etc.) with this layout:

```
NN-project-name/
├── README.md        # Detailed didactic documentation (see README standard below)
├── terraform/       # IaC code
│   ├── versions.tf  # Terraform + provider version constraints
│   ├── variables.tf # All input variables with descriptions and defaults
│   ├── main.tf      # Resources
│   └── outputs.tf   # Output values
└── src/             # Application code (when applicable)
```

## Terraform conventions

- Provider: `hashicorp/aws ~> 5.0`, Terraform `>= 1.5.0`
- All resources must have a `Name` tag and inherit `local.common_tags` (Project, Environment, ManagedBy = "Terraform")
- Variables must have `description` and `default` values
- Use `count` + list variables for multi-AZ resources
- Outputs must have `description`

## README standard for each project

Every project README must include:
1. **What you will learn** — bullet list of concepts covered
2. **Context** — why this infrastructure exists / what problem it solves
3. **Architecture diagram** — ASCII art showing how components connect
4. **Component explanations** — each AWS resource explained in plain language with real-world analogies
5. **Terraform file breakdown** — what each `.tf` file does
6. **Prerequisites** — tools needed with install links and version check commands
7. **Step-by-step deploy** — `init`, `plan`, `apply`, `destroy`
8. **Variables table** — with defaults and descriptions
9. **Key concepts glossary** — table summarizing every term used

## Roadmap

| # | Project | Key services |
|---|---|---|
| 01 | VPC with public/private subnets | VPC, Subnets, IGW, NAT Gateway |
| 02 | Serverless | Lambda, API Gateway |
| 03 | CI/CD Pipeline | CodePipeline, CodeBuild |
| 04 | EKS Cluster | EKS, EC2 |
| 05 | Multi-account | AWS Organizations, IAM |

## Git workflow

- Commit messages: `feat:`, `docs:`, `fix:` prefixes
- Always update the root `README.md` project table when adding or completing a project
- Git identity: `filipelyrio` / `filipelyrio@gmail.com`
- Remote: `https://github.com/filipelyrio/aws-projects.git`

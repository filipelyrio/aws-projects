# Projeto 01 — VPC com Subnets Públicas e Privadas

## Arquitetura

```
                        Internet
                           │
                    ┌──────▼──────┐
                    │     IGW     │
                    └──────┬──────┘
                           │
              ┌────────────▼────────────┐
              │        VPC (10.0.0.0/16)│
              │                         │
              │  ┌──────────────────┐   │
              │  │  Public Subnets  │   │
              │  │  10.0.1.0/24 (a) │   │
              │  │  10.0.2.0/24 (b) │   │
              │  └────────┬─────────┘   │
              │           │ NAT GW      │
              │  ┌────────▼─────────┐   │
              │  │  Private Subnets │   │
              │  │  10.0.11.0/24 (a)│   │
              │  │  10.0.12.0/24 (b)│   │
              │  └──────────────────┘   │
              └─────────────────────────┘
```

## Recursos criados

| Recurso | Quantidade |
|---|---|
| VPC | 1 |
| Subnets públicas | 2 (multi-AZ) |
| Subnets privadas | 2 (multi-AZ) |
| Internet Gateway | 1 |
| NAT Gateway | 1 |
| Elastic IP | 1 |
| Route Tables | 2 |

## Como usar

### Pré-requisitos

- [Terraform](https://developer.hashicorp.com/terraform/downloads) >= 1.5.0
- AWS CLI configurado (`aws configure`)

### Deploy

```bash
cd terraform/

terraform init
terraform plan
terraform apply
```

### Destruir

```bash
terraform destroy
```

## Variáveis

| Variável | Padrão | Descrição |
|---|---|---|
| `region` | `us-east-1` | Região AWS |
| `project_name` | `vpc-project` | Nome do projeto |
| `environment` | `dev` | Ambiente |
| `vpc_cidr` | `10.0.0.0/16` | CIDR da VPC |
| `public_subnet_cidrs` | `["10.0.1.0/24", "10.0.2.0/24"]` | CIDRs das subnets públicas |
| `private_subnet_cidrs` | `["10.0.11.0/24", "10.0.12.0/24"]` | CIDRs das subnets privadas |
| `availability_zones` | `["us-east-1a", "us-east-1b"]` | AZs utilizadas |

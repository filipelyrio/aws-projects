# Projeto 01 — VPC com Subnets Públicas e Privadas

VPC multi-AZ com subnets públicas e privadas, Internet Gateway, NAT Gateway e route tables provisionados via Terraform.

---

## Arquitetura

```
                        INTERNET
                           │
                    ┌──────▼──────┐
                    │     IGW     │
                    └──────┬──────┘
                           │
         ┌─────────────────▼──────────────────┐
         │           VPC  10.0.0.0/16          │
         │                                     │
         │  ┌─────────────────────────────┐    │
         │  │       SUBNETS PÚBLICAS      │    │
         │  │  10.0.1.0/24  (us-east-1a)  │    │
         │  │  10.0.2.0/24  (us-east-1b)  │    │
         │  └──────────────┬──────────────┘    │
         │                 │ NAT Gateway        │
         │  ┌──────────────▼──────────────┐    │
         │  │       SUBNETS PRIVADAS      │    │
         │  │  10.0.11.0/24 (us-east-1a)  │    │
         │  │  10.0.12.0/24 (us-east-1b)  │    │
         │  └─────────────────────────────┘    │
         └─────────────────────────────────────┘
```

---

## Componentes

### VPC

Rede privada isolada dentro da AWS. O bloco `10.0.0.0/16` define o espaço de endereços IP disponíveis (~65.000 IPs).

### Subnets

**Públicas** — recebem e enviam tráfego direto da internet via IGW. Usadas para load balancers, servidores web e o próprio NAT Gateway.

**Privadas** — sem acesso direto à internet. Saem via NAT Gateway, mas não recebem conexões externas. Usadas para bancos de dados, servidores de aplicação e serviços internos.

Recursos distribuídos em duas AZs para alta disponibilidade.

### Internet Gateway (IGW)

Conecta a VPC à internet. Cada VPC tem no máximo 1 IGW. As route tables precisam apontar para ele para o tráfego funcionar.

### NAT Gateway

Permite que recursos em subnets privadas façam requisições à internet sem expor seus IPs. O tráfego sai pelo NAT Gateway (subnet pública), que usa um Elastic IP fixo como endereço externo.

### Route Tables

**Pública:**
```
10.0.0.0/16  →  local
0.0.0.0/0    →  Internet Gateway
```

**Privada:**
```
10.0.0.0/16  →  local
0.0.0.0/0    →  NAT Gateway
```

---

## Recursos criados

| Recurso | Qtd | Descrição |
|---------|-----|-----------|
| `aws_vpc` | 1 | Rede principal |
| `aws_subnet` (public) | 2 | Subnets públicas em 2 AZs |
| `aws_subnet` (private) | 2 | Subnets privadas em 2 AZs |
| `aws_internet_gateway` | 1 | Conexão com a internet |
| `aws_eip` | 1 | IP público fixo para o NAT |
| `aws_nat_gateway` | 1 | Saída controlada para subnets privadas |
| `aws_route_table` | 2 | Rotas pública e privada |
| `aws_route_table_association` | 4 | Associação subnet ↔ route table |

---

## Estrutura do código

```
terraform/
├── versions.tf    # Versão do Terraform e do provider AWS
├── variables.tf   # Parâmetros configuráveis
├── main.tf        # Recursos provisionados
└── outputs.tf     # Valores exibidos após o apply
```

---

## Pré-requisitos

- **Terraform >= 1.5.0** — [Download](https://developer.hashicorp.com/terraform/downloads)
- **AWS CLI configurado** — [Download](https://aws.amazon.com/cli/)

```bash
aws configure
# Access Key ID, Secret Access Key, região, formato (json)
```

- Credenciais com permissão `AmazonVPCFullAccess`

---

## Deploy

```bash
cd 01-vpc/terraform/

terraform init    # baixa o provider AWS
terraform plan    # exibe o que será criado
terraform apply   # cria os recursos (confirme com "yes")
```

> **Atenção:** o NAT Gateway tem custo por hora. Destrua os recursos após os testes:
> ```bash
> terraform destroy
> ```

---

## Variáveis

Crie um `terraform.tfvars` para sobrescrever os valores padrão:

```hcl
region               = "sa-east-1"
project_name         = "meu-projeto"
environment          = "prod"
vpc_cidr             = "172.16.0.0/16"
public_subnet_cidrs  = ["172.16.1.0/24", "172.16.2.0/24"]
private_subnet_cidrs = ["172.16.11.0/24", "172.16.12.0/24"]
availability_zones   = ["sa-east-1a", "sa-east-1b"]
```

| Variável | Padrão | Descrição |
|----------|--------|-----------|
| `region` | `us-east-1` | Região AWS |
| `project_name` | `vpc-project` | Prefixo dos recursos |
| `environment` | `dev` | Tag de ambiente |
| `vpc_cidr` | `10.0.0.0/16` | Bloco de IPs da VPC |
| `public_subnet_cidrs` | `["10.0.1.0/24", "10.0.2.0/24"]` | IPs das subnets públicas |
| `private_subnet_cidrs` | `["10.0.11.0/24", "10.0.12.0/24"]` | IPs das subnets privadas |
| `availability_zones` | `["us-east-1a", "us-east-1b"]` | Zonas de disponibilidade |

# Projeto 01 — VPC com Subnets Públicas e Privadas

## O que você vai aprender

- O que é uma VPC e por que ela existe
- A diferença entre subnets públicas e privadas
- Como o tráfego entra e sai da sua rede na AWS
- Como provisionar toda essa infraestrutura com Terraform

---

## Contexto: por que precisamos de uma VPC?

Quando você sobe recursos na AWS (servidores, bancos de dados, etc.), eles precisam existir dentro de uma rede. Sem uma rede configurada corretamente, qualquer coisa que você criar ficaria exposta à internet ou completamente isolada — nenhum dos dois é o que você quer.

A **VPC (Virtual Private Cloud)** é essa rede. Ela é como construir um condomínio fechado dentro da AWS: você decide quem entra, quem sai, e quais partes do condomínio são acessíveis ao público.

---

## Arquitetura

```
                        INTERNET
                           │
                    ┌──────▼──────┐
                    │     IGW     │  ← porta de entrada/saída para a internet
                    └──────┬──────┘
                           │
         ┌─────────────────▼──────────────────┐
         │           VPC  10.0.0.0/16          │
         │                                     │
         │  ┌─────────────────────────────┐    │
         │  │       SUBNETS PÚBLICAS      │    │
         │  │  10.0.1.0/24  (us-east-1a)  │    │  ← acessíveis pela internet
         │  │  10.0.2.0/24  (us-east-1b)  │    │
         │  └──────────────┬──────────────┘    │
         │                 │ NAT Gateway        │
         │  ┌──────────────▼──────────────┐    │
         │  │       SUBNETS PRIVADAS      │    │
         │  │  10.0.11.0/24 (us-east-1a)  │    │  ← isoladas da internet
         │  │  10.0.12.0/24 (us-east-1b)  │    │
         │  └─────────────────────────────┘    │
         └─────────────────────────────────────┘
```

---

## Entendendo cada componente

### VPC — Virtual Private Cloud

A VPC é a sua rede privada dentro da AWS. Tudo que você criar (servidores, bancos de dados, etc.) vai existir dentro dela.

O bloco `10.0.0.0/16` define o espaço de endereços IP disponíveis na sua rede. O `/16` significa que você tem ~65.000 endereços IP para distribuir entre os recursos. Isso é mais do que suficiente para qualquer projeto.

### Subnets — subdivisões da rede

Uma subnet é uma fatia da sua VPC. Assim como um condomínio tem áreas comuns (piscina, portaria) e áreas privadas (apartamentos), a VPC tem subnets públicas e privadas.

**Subnet pública:**
- Recursos aqui podem receber e enviar tráfego direto da internet
- Usado para: load balancers, servidores web, NAT Gateway
- Exemplo do mundo real: a recepção de um hotel — qualquer pessoa pode chegar até lá

**Subnet privada:**
- Recursos aqui **não** têm acesso direto à internet
- Podem sair para a internet via NAT Gateway, mas ninguém de fora consegue entrar diretamente
- Usado para: bancos de dados, servidores de aplicação, microserviços internos
- Exemplo do mundo real: a cozinha de um restaurante — clientes não entram, mas os pedidos chegam

**Por que criar em duas AZs?**

AZ (Availability Zone) é um datacenter físico diferente dentro da mesma região. Criar recursos em duas AZs garante **alta disponibilidade**: se um datacenter cair, o outro continua funcionando. Isso é uma boa prática essencial em produção.

### Internet Gateway (IGW)

O IGW é a "porta" entre a sua VPC e a internet. Sem ele, nada dentro da VPC consegue se comunicar com o mundo exterior.

- Uma VPC tem no máximo 1 IGW
- Ele permite tráfego de entrada E de saída para subnets públicas
- Por si só não basta: as route tables precisam apontar para ele

### NAT Gateway — Network Address Translation

O NAT Gateway resolve um problema específico: recursos nas subnets privadas precisam sair para a internet (para baixar atualizações, chamar APIs externas), mas não podem receber conexões de fora.

Como funciona:
1. Um servidor na subnet privada quer acessar `api.exemplo.com`
2. O tráfego vai até o NAT Gateway (que fica na subnet pública)
3. O NAT Gateway faz a requisição em nome do servidor, usando seu IP público
4. A resposta volta para o NAT Gateway e ele repassa para o servidor privado

Resultado: o servidor privado acessa a internet, mas ninguém sabe o IP real dele.

O NAT Gateway precisa de um **Elastic IP** — um IP público fixo na AWS que não muda.

### Route Tables — tabelas de rotas

Uma route table funciona como um GPS dentro da VPC: define para onde vai cada pacote de dados.

**Route table pública:**
```
Destino         Via
10.0.0.0/16  →  local (tráfego interno da VPC)
0.0.0.0/0    →  Internet Gateway (todo o resto vai para a internet)
```

**Route table privada:**
```
Destino         Via
10.0.0.0/16  →  local (tráfego interno da VPC)
0.0.0.0/0    →  NAT Gateway (todo o resto passa pelo NAT)
```

---

## Estrutura do código Terraform

```
terraform/
├── versions.tf    # Define qual versão do Terraform e do provider AWS usar
├── variables.tf   # Parâmetros configuráveis (região, CIDRs, nomes)
├── main.tf        # Recursos criados na AWS
└── outputs.tf     # Valores que o Terraform exibe após o apply (IDs, IPs)
```

### versions.tf

Define as dependências do projeto:
- Versão mínima do Terraform (>= 1.5.0)
- Provider AWS versão ~5.x (quem faz a comunicação com a API da AWS)
- Região onde os recursos serão criados

### variables.tf

Torna o código reutilizável. Em vez de fixar valores no código, você define variáveis com valores padrão que podem ser sobrescritos. Exemplo: trocar a região de `us-east-1` para `sa-east-1` (São Paulo) sem alterar o `main.tf`.

### main.tf

Onde os recursos são declarados. O Terraform lê esse arquivo e compara com o que já existe na AWS — criando, atualizando ou destruindo recursos conforme necessário.

Recursos criados:
| Recurso | Quantidade | Para que serve |
|---|---|---|
| `aws_vpc` | 1 | A rede principal |
| `aws_subnet` (public) | 2 | Subnets acessíveis pela internet |
| `aws_subnet` (private) | 2 | Subnets isoladas |
| `aws_internet_gateway` | 1 | Conexão com a internet |
| `aws_eip` | 1 | IP público fixo para o NAT |
| `aws_nat_gateway` | 1 | Saída controlada para subnets privadas |
| `aws_route_table` | 2 | Rotas pública e privada |
| `aws_route_table_association` | 4 | Liga cada subnet à sua route table |

### outputs.tf

Após o `terraform apply`, esses valores são exibidos no terminal para facilitar o uso em outros projetos ou scripts.

---

## Pré-requisitos

Antes de rodar o Terraform, você precisa:

1. **Terraform instalado** — [Download aqui](https://developer.hashicorp.com/terraform/downloads)
   ```bash
   terraform -version  # deve mostrar >= 1.5.0
   ```

2. **AWS CLI configurado** — [Download aqui](https://aws.amazon.com/cli/)
   ```bash
   aws configure
   # Informe: Access Key ID, Secret Access Key, região (us-east-1), formato (json)
   ```

3. **Credenciais AWS com permissões** para criar VPC, subnets, IGW, NAT Gateway, EIP e route tables (a política `AmazonVPCFullAccess` cobre tudo isso)

---

## Como fazer o deploy

```bash
# 1. Entre na pasta do Terraform
cd 01-vpc/terraform/

# 2. Inicializa o projeto — baixa o provider AWS
terraform init

# 3. Veja o que será criado ANTES de criar (boa prática sempre)
terraform plan

# 4. Cria os recursos na AWS (vai pedir confirmação — digite "yes")
terraform apply
```

Ao final do `apply`, você verá os outputs com os IDs e o IP público do NAT Gateway.

**Atenção:** o NAT Gateway tem custo por hora na AWS. Lembre de destruir os recursos após os testes:

```bash
terraform destroy
```

---

## Variáveis disponíveis

Você pode personalizar o projeto criando um arquivo `terraform.tfvars` na pasta `terraform/`:

```hcl
region               = "sa-east-1"           # Muda para São Paulo
project_name         = "meu-projeto"
environment          = "prod"
vpc_cidr             = "172.16.0.0/16"
public_subnet_cidrs  = ["172.16.1.0/24", "172.16.2.0/24"]
private_subnet_cidrs = ["172.16.11.0/24", "172.16.12.0/24"]
availability_zones   = ["sa-east-1a", "sa-east-1b"]
```

| Variável | Padrão | Descrição |
|---|---|---|
| `region` | `us-east-1` | Região AWS |
| `project_name` | `vpc-project` | Prefixo usado no nome dos recursos |
| `environment` | `dev` | Tag de ambiente (dev, staging, prod) |
| `vpc_cidr` | `10.0.0.0/16` | Bloco de IPs da VPC |
| `public_subnet_cidrs` | `["10.0.1.0/24", "10.0.2.0/24"]` | IPs das subnets públicas |
| `private_subnet_cidrs` | `["10.0.11.0/24", "10.0.12.0/24"]` | IPs das subnets privadas |
| `availability_zones` | `["us-east-1a", "us-east-1b"]` | Zonas de disponibilidade |

---

## Conceitos-chave revisados

| Conceito | O que é |
|---|---|
| VPC | Sua rede privada na AWS |
| Subnet pública | Subdivisão acessível pela internet |
| Subnet privada | Subdivisão isolada da internet |
| Internet Gateway | Porta de entrada/saída da VPC |
| NAT Gateway | Permite saída da internet para recursos privados, sem expô-los |
| Route Table | Define o caminho que os pacotes de dados percorrem |
| Elastic IP | IP público fixo |
| Availability Zone | Datacenter físico diferente para alta disponibilidade |
| Terraform | Ferramenta que cria infraestrutura a partir de código (IaC) |

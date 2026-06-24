# Fundamentos Terraform

## Visão Geral

Terraform é uma ferramenta de Infrastructure as Code (IaC) da HashiCorp que permite definir, provisionar e gerenciar infraestrutura através de código declarativo. Suporta múltiplos provedores de cloud como AWS, Azure, GCP, OpenStack e serviços on-premise.

## Instalação e Configuração

### Instalação via Package Manager

```bash
# Linux (Ubuntu/Debian)
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform

# Linux (RHEL/CentOS/Rocky)
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
sudo yum -y install terraform

# macOS (Homebrew)
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# Verificar instalação
terraform version
terraform -help
```

### Instalação via tfenv (Recomendado)

```bash
# Gerenciar múltiplas versões do Terraform
git clone https://github.com/tfutils/tfenv.git ~/.tfenv
echo 'export PATH="$HOME/.tfenv/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Instalar e usar versão específica
tfenv install 1.6.0
tfenv use 1.6.0
tfenv list
```

### Configuração Básica

```hcl
# versions.tf - Requisitos de versão
terraform {
  required_version = ">= 1.5, < 2.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.5"
    }
  }
}
```

## HCL Básico (HashiCorp Configuration Language)

### Resources

Recursos são os blocos fundamentais do Terraform. Eles representam componentes de infraestrutura.

```hcl
# resource "tipo" "nome_local" {
#   configuração...
# }

resource "aws_instance" "web_server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name        = "WebServer"
    Environment = "Development"
  }
}
```

### Data Sources

Data sources permitem consultar informações de recursos existentes.

```hcl
# data "tipo" "nome_local" {
#   filtros...
# }

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]  # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-22.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

# Usar o data source
resource "aws_instance" "server" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t2.micro"
}
```

### Variables

Variáveis tornam a configuração reutilizável e parametrizável.

```hcl
# variables.tf
variable "environment" {
  description = "Ambiente alvo (dev, staging, production)"
  type        = string
  default     = "dev"
  validation {
    condition     = contains(["dev", "staging", "production"], var.environment)
    error_message = "O ambiente deve ser dev, staging ou production."
  }
}

variable "instance_count" {
  description = "Número de instâncias"
  type        = number
  default     = 1
}

variable "allowed_ips" {
  description = "IPs permitidos para acesso SSH"
  type        = list(string)
  default     = ["10.0.0.0/8", "172.16.0.0/12"]
}

variable "tags" {
  description = "Tags para os recursos"
  type        = map(string)
  default = {
    ManagedBy = "Terraform"
    Project   = "MyApp"
  }
}

# Variável sensível (não aparece em logs)
variable "db_password" {
  description = "Senha do banco de dados"
  type        = string
  sensitive   = true
}
```

**Formas de passar valores**:

```bash
# 1. Arquivo terraform.tfvars
echo 'environment = "production"' > terraform.tfvars

# 2. Arquivo .auto.tfvars (auto-carregado)
echo 'instance_count = 3' > dev.auto.tfvars

# 3. Linha de comando
terraform apply -var="environment=staging"

# 4. Variável de ambiente
export TF_VAR_environment=production
```

### Outputs

Outputs expõem informações de recursos para uso externo ou em outros módulos.

```hcl
# outputs.tf
output "instance_public_ip" {
  description = "IP público da instância"
  value       = aws_instance.web_server.public_ip
}

output "instance_arn" {
  description = "ARN da instância"
  value       = aws_instance.web_server.arn
}

output "connection_string" {
  description = "String de conexão SSM"
  value       = "aws ssm start-session --target ${aws_instance.web_server.id}"
}

# Output sensível (não exibe no console)
output "db_password" {
  description = "Senha do banco"
  value       = var.db_password
  sensitive   = true
}
```

## State Management

### State Local (Padrão)

```hcl
terraform {
  backend "local" {
    path = "terraform.tfstate"
  }
}
```

### State Remoto - S3 (AWS)

```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "my-company-terraform-state"
    key            = "project/environment/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-locks"
  }
}
```

### State Remoto - Azure

```hcl
terraform {
  backend "azurerm" {
    storage_account_name = "mystorageaccount"
    container_name       = "terraform-state"
    key                  = "prod.terraform.tfstate"
  }
}
```

### State Remoto - GCS (Google Cloud)

```hcl
terraform {
  backend "gcs" {
    bucket = "my-company-terraform-state"
    prefix = "project/environment"
  }
}
```

### Boas Práticas de State

```bash
# Comandos úteis para gerenciamento de state
terraform state list                          # Listar recursos no state
terraform state show aws_instance.web        # Mostrar detalhes de um recurso
terraform state mv aws_instance.web aws_instance.web_new  # Renomear recurso
terraform state rm aws_instance.old          # Remover recurso do state (não destrói)
terraform state pull > backup.tfstate         # Fazer backup do state remoto
terraform state push backup.tfstate           # Restaurar state

# Migrar state local para remoto
terraform init -migrate-state
```

**Cuidados com State**:

1. Nunca editar o state manualmente
2. Habilitar versionamento no bucket S3 para recovery
3. Usar DynamoDB/Consul para locking (evitar race conditions)
4. State contém dados sensíveis - criptografar em repouso
5. Não commitar state no Git (adicionar ao .gitignore)

## Providers e Autenticação

### Provider AWS

```hcl
provider "aws" {
  region = "us-east-1"

  # Ordem de autenticação:
  # 1. Variáveis de ambiente (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY)
  # 2. ~/.aws/credentials
  # 3. Instance Profile (EC2)
  # 4. ECS / EKS roles
  # 5. Web Identity (OIDC)
}
```

```hcl
# Múltiplos providers (regiões diferentes)
provider "aws" {
  alias  = "west"
  region = "us-west-2"
}

provider "aws" {
  alias  = "east"
  region = "us-east-1"
}

resource "aws_instance" "west_server" {
  provider = aws.west
  ami      = "ami-xxx"
  instance_type = "t2.micro"
}
```

### Provider Azure

```hcl
provider "azurerm" {
  features {}

  # Autenticação via Azure CLI (recomendado)
  # Ou Service Principal:
  # client_id       = var.azure_client_id
  # client_secret   = var.azure_client_secret
  # tenant_id       = var.azure_tenant_id
  # subscription_id = var.azure_subscription_id
}
```

### Provider Google Cloud

```hcl
provider "google" {
  project = "my-project-id"
  region  = "us-central1"

  # Autenticação via:
  # 1. gcloud auth application-default login
  # 2. GOOGLE_APPLICATION_CREDENTIALS (variável de ambiente)
  # 3. credentials = file("service-account.json")
}
```

## Modules

### Estrutura de Módulo

```
modules/
├── vpc/
│   ├── main.tf       # Definição dos recursos
│   ├── variables.tf  # Variáveis de entrada
│   ├── outputs.tf    # Valores de saída
│   └── README.md     # Documentação
└── ec2/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    └── README.md
```

### Exemplo de Módulo

```hcl
# modules/vpc/main.tf
resource "aws_vpc" "this" {
  cidr_block = var.cidr_block
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = merge(var.tags, {
    Name = var.vpc_name
  })
}

resource "aws_subnet" "public" {
  count             = length(var.public_subnet_cidrs)
  vpc_id            = aws_vpc.this.id
  cidr_block        = var.public_subnet_cidrs[count.index]
  availability_zone = var.availability_zones[count.index]

  map_public_ip_on_launch = true

  tags = merge(var.tags, {
    Name = "${var.vpc_name}-public-${count.index + 1}"
    Type = "Public"
  })
}
```

```hcl
# modules/vpc/variables.tf
variable "cidr_block" {
  description = "CIDR block para a VPC"
  type        = string
}

variable "vpc_name" {
  description = "Nome da VPC"
  type        = string
}

variable "public_subnet_cidrs" {
  description = "Lista de CIDRs para subnets públicas"
  type        = list(string)
}

variable "availability_zones" {
  description = "Lista de zonas de disponibilidade"
  type        = list(string)
}

variable "tags" {
  description = "Tags para os recursos"
  type        = map(string)
  default     = {}
}
```

```hcl
# modules/vpc/outputs.tf
output "vpc_id" {
  description = "ID da VPC"
  value       = aws_vpc.this.id
}

output "public_subnet_ids" {
  description = "IDs das subnets públicas"
  value       = aws_subnet.public[*].id
}
```

### Uso do Módulo

```hcl
module "vpc" {
  source = "./modules/vpc"

  cidr_block          = "10.0.0.0/16"
  vpc_name            = "myapp-vpc"
  public_subnet_cidrs = ["10.0.1.0/24", "10.0.2.0/24"]
  availability_zones  = ["us-east-1a", "us-east-1b"]
  tags = {
    Environment = "production"
    ManagedBy   = "terraform"
  }
}

# Usar outputs do módulo
resource "aws_instance" "web" {
  subnet_id = module.vpc.public_subnet_ids[0]
  # ... outras configs
}
```

### Módulos do Registry

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"

  name = "myapp-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["us-east-1a", "us-east-1b"]
  private_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  public_subnets  = ["10.0.101.0/24", "10.0.102.0/24"]

  enable_nat_gateway = true
  enable_vpn_gateway = false

  tags = {
    Environment = "production"
  }
}
```

## Workspaces

Workspaces permitem gerenciar múltiplos ambientes com a mesma configuração.

```bash
# Criar/alternar workspaces
terraform workspace new dev
terraform workspace new staging
terraform workspace new production

# Listar workspaces
terraform workspace list

# Ver workspace atual
terraform workspace show

# Alternar workspace
terraform workspace select staging
```

```hcl
# Uso de workspaces em configurações
resource "aws_instance" "server" {
  ami           = var.ami_id
  instance_type = terraform.workspace == "production" ? "t3.large" : "t3.micro"

  tags = {
    Name        = "${var.project_name}-${terraform.workspace}"
    Environment = terraform.workspace
  }
}

# Backend com workspaces (state separado por workspace)
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "myapp/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    
    # Workspace é usado automaticamente no path
    # workspace_key_prefix = "env:"  # default
  }
}
```

**Estrutura no S3 com Workspaces**:

```
s3://my-terraform-state/myapp/terraform.tfstate          # workspace: default
s3://my-terraform-state/myapp/env:dev/terraform.tfstate   # workspace: dev
s3://my-terraform-state/myapp/env:prod/terraform.tfstate  # workspace: prod
```

## Boas Práticas

### 1. Estrutura de Diretórios

```
terraform-project/
├── environments/
│   ├── dev/
│   │   ├── terraform.tfvars
│   │   └── backend.tfvars
│   ├── staging/
│   │   ├── terraform.tfvars
│   │   └── backend.tfvars
│   └── production/
│       ├── terraform.tfvars
│       └── backend.tfvars
├── modules/
│   ├── vpc/
│   ├── ec2/
│   ├── rds/
│   └── security-groups/
├── shared/
│   └── providers.tf
├── main.tf
├── variables.tf
├── outputs.tf
├── versions.tf
└── .gitignore
```

### 2. Nomenclatura

```hcl
# Padrão: tipo_recurso_recurso
resource "aws_instance" "web_server_01" {}
resource "aws_s3_bucket" "app_logs" {}
resource "aws_db_instance" "main_postgres" {}

# Tags consistentes
locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
    Owner       = var.owner
    CreatedAt   = formatdate("YYYY-MM-DD", timestamp())
  }
}
```

### 3. Versionamento e CI/CD

```hcl
# Sempre fixar versões dos providers
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"  # Permite atualizações minor/patch
    }
  }
}

# Pin versão do Terraform
required_version = ">= 1.5, < 2.0"
```

### 4. Segurança

```hcl
# Variáveis sensíveis
variable "db_master_password" {
  type        = string
  sensitive   = true
  description = "Senha mestre do RDS"
}

# Proteger recursos críticos
resource "aws_instance" "database" {
  # ...
  lifecycle {
    prevent_destroy = true
  }
}
```

### 5. Performance

```hcl
# Paralelismo controlado
# terraform apply -parallelism=10

# Cache de providers em CI/CD
# export TF_PLUGIN_CACHE_DIR="$HOME/.terraform.d/plugin-cache"
```

### 6. Documentação

```hcl
# Sempre documentar variáveis com description
variable "vpc_cidr" {
  description = "CIDR block para a VPC. Deve ser um bloco privado /16 ou maior."
  type        = string
  validation {
    condition     = can(cidrhost(var.vpc_cidr, 0))
    error_message = "Deve ser um CIDR block válido."
  }
}
```

## Comandos Essenciais

```bash
# Inicialização
terraform init                                    # Inicializar diretório
terraform init -upgrade                           # Atualizar providers
terraform init -reconfigure                       # Reconfigurar backend
terraform init -migrate-state                     # Migrar state (local -> remoto)

# Validação
terraform validate                                # Validar sintaxe
terraform fmt                                     # Formatar código
terraform fmt -recursive                          # Formatar recursivamente

# Planejamento
terraform plan                                    # Mostrar mudanças
terraform plan -out=plan.tfplan                   # Salvar plano
terraform plan -destroy                           # Plano de destruição
terraform plan -var-file=prod.tfvars              # Usar arquivo de variáveis

# Aplicação
terraform apply                                   # Aplicar mudanças
terraform apply plan.tfplan                       # Aplicar plano salvo
terraform apply -auto-approve                     # Sem confirmação
terraform apply -target=aws_instance.web          # Aplicar recurso específico

# Destruição
terraform destroy                                 # Destruir infraestrutura
terraform destroy -target=aws_instance.web        # Destruir recurso específico

# Gerenciamento de state
terraform state list                              # Listar recursos no state
terraform state show resource_name                # Mostrar detalhes
terraform state pull                              # Baixar state remoto
terraform state push                              # Enviar state

# Utilitários
terraform output                                  # Mostrar outputs
terraform output instance_ip                      # Output específico
terraform console                                # Console interativo
terraform get                                    # Baixar módulos
terraform graph | dot -Tpng > graph.png          # Gerar gráfico de dependências
```

### .gitignore para Terraform

```gitignore
# Terraform
**/.terraform/*
*.tfstate
*.tfstate.*
crash.log
crash.*.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
*.terraform.lock.hcl
.terraformrc
terraform.rc
```

## Referências

- Documentação oficial: https://developer.hashicorp.com/terraform/docs
- Registry de módulos: https://registry.terraform.io/
- Terraform Best Practices: https://www.terraform-best-practices.com/

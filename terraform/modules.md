# Módulos Terraform

## Visão Geral

Módulos Terraform são contêineres para múltiplos recursos que são usados juntos. Eles permitem encapsular configurações complexas, promover reutilização e manter consistência entre ambientes. Baseado na experiência no projeto Revelo, onde modularizamos toda a infraestrutura AWS para gerenciar múltiplos microserviços com dezenas de ambientes.

## Criação de Módulos Reutilizáveis

### Estrutura Padrão de Módulo

```
modules/
├── vpc/
│   ├── main.tf          # Recursos principais
│   ├── variables.tf     # Variáveis de entrada
│   ├── outputs.tf       # Valores de saída
│   ├── locals.tf        # Locals
│   ├── data.tf          # Data sources
│   └── README.md        # Documentação
├── ec2/
│   └── ...
├── s3/
│   └── ...
└── rds/
    └── ...
```

### Módulo VPC Reutilizável (AWS)

```hcl
# modules/vpc/main.tf
locals {
  name_prefix = "${var.project_name}-${var.environment}"
}

# VPC
resource "aws_vpc" "this" {
  cidr_block           = var.vpc_cidr
  enable_dns_support   = true
  enable_dns_hostnames = true

  tags = merge(var.tags, {
    Name = "${local.name_prefix}-vpc"
  })
}

# Subnets Públicas
resource "aws_subnet" "public" {
  count = length(var.public_subnet_cidrs)

  vpc_id                  = aws_vpc.this.id
  cidr_block              = var.public_subnet_cidrs[count.index]
  availability_zone       = var.availability_zones[count.index]
  map_public_ip_on_launch = true

  tags = merge(var.tags, {
    Name = "${local.name_prefix}-public-${count.index + 1}"
    Type = "Public"
  })
}

# Subnets Privadas
resource "aws_subnet" "private" {
  count = length(var.private_subnet_cidrs)

  vpc_id            = aws_vpc.this.id
  cidr_block        = var.private_subnet_cidrs[count.index]
  availability_zone = var.availability_zones[count.index]

  tags = merge(var.tags, {
    Name = "${local.name_prefix}-private-${count.index + 1}"
    Type = "Private"
  })
}

# Internet Gateway
resource "aws_internet_gateway" "this" {
  vpc_id = aws_vpc.this.id

  tags = merge(var.tags, {
    Name = "${local.name_prefix}-igw"
  })
}

# Elastic IP para NAT Gateway
resource "aws_eip" "nat" {
  count  = var.enable_nat_gateway ? (var.single_nat_gateway ? 1 : length(var.public_subnet_cidrs)) : 0
  domain = "vpc"

  tags = merge(var.tags, {
    Name = "${local.name_prefix}-nat-eip-${count.index + 1}"
  })
}

# NAT Gateway
resource "aws_nat_gateway" "this" {
  count = var.enable_nat_gateway ? (var.single_nat_gateway ? 1 : length(var.public_subnet_cidrs)) : 0

  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id

  tags = merge(var.tags, {
    Name = "${local.name_prefix}-nat-${count.index + 1}"
  })

  depends_on = [aws_internet_gateway.this]
}

# Tabela de Roteamento Pública
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.this.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.this.id
  }

  tags = merge(var.tags, {
    Name = "${local.name_prefix}-public-rt"
  })
}

resource "aws_route_table_association" "public" {
  count = length(var.public_subnet_cidrs)

  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

# Tabelas de Roteamento Privadas
resource "aws_route_table" "private" {
  count  = var.enable_nat_gateway ? (var.single_nat_gateway ? length(var.private_subnet_cidrs) : length(var.private_subnet_cidrs)) : 0
  vpc_id = aws_vpc.this.id

  dynamic "route" {
    for_each = var.enable_nat_gateway ? [1] : []
    content {
      cidr_block     = "0.0.0.0/0"
      nat_gateway_id = var.single_nat_gateway ? aws_nat_gateway.this[0].id : aws_nat_gateway.this[count.index % length(aws_nat_gateway.this)].id
    }
  }

  tags = merge(var.tags, {
    Name = "${local.name_prefix}-private-rt-${count.index + 1}"
  })
}

resource "aws_route_table_association" "private" {
  count = length(var.private_subnet_cidrs)

  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private[count.index].id
}

# Security Groups básicos
resource "aws_security_group" "default" {
  name        = "${local.name_prefix}-default-sg"
  description = "Security group padrão para a VPC"
  vpc_id      = aws_vpc.this.id

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = merge(var.tags, {
    Name = "${local.name_prefix}-default-sg"
  })
}

# VPC Flow Logs (opcional)
resource "aws_flow_log" "this" {
  count = var.enable_flow_logs ? 1 : 0

  iam_role_arn    = aws_iam_role.flow_logs[0].arn
  log_destination = aws_cloudwatch_log_group.flow_logs[0].arn
  traffic_type    = "ALL"
  vpc_id          = aws_vpc.this.id

  tags = merge(var.tags, {
    Name = "${local.name_prefix}-flow-logs"
  })
}
```

```hcl
# modules/vpc/variables.tf
variable "project_name" {
  description = "Nome do projeto (prefixo para nomes dos recursos)"
  type        = string
}

variable "environment" {
  description = "Ambiente (dev, staging, production)"
  type        = string
  validation {
    condition     = contains(["dev", "staging", "production"], var.environment)
    error_message = "Ambiente invalido. Valores aceitos: dev, staging, production."
  }
}

variable "vpc_cidr" {
  description = "CIDR block para a VPC"
  type        = string
  validation {
    condition = can(cidrhost(var.vpc_cidr, 0))
    error_message = "Deve ser um CIDR block valido."
  }
}

variable "availability_zones" {
  description = "Lista de zonas de disponibilidade"
  type        = list(string)
}

variable "public_subnet_cidrs" {
  description = "Lista de CIDRs para subnets públicas"
  type        = list(string)
}

variable "private_subnet_cidrs" {
  description = "Lista de CIDRs para subnets privadas"
  type        = list(string)
}

variable "enable_nat_gateway" {
  description = "Habilitar NAT Gateway para subnets privadas"
  type        = bool
  default     = true
}

variable "single_nat_gateway" {
  description = "Usar um único NAT Gateway para todas as subnets (economia)"
  type        = bool
  default     = false
}

variable "enable_flow_logs" {
  description = "Habilitar VPC Flow Logs"
  type        = bool
  default     = false
}

variable "tags" {
  description = "Tags a serem aplicadas em todos os recursos"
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

output "vpc_cidr_block" {
  description = "CIDR block da VPC"
  value       = aws_vpc.this.cidr_block
}

output "public_subnet_ids" {
  description = "IDs das subnets públicas"
  value       = aws_subnet.public[*].id
}

output "private_subnet_ids" {
  description = "IDs das subnets privadas"
  value       = aws_subnet.private[*].id
}

output "public_subnet_cidrs" {
  description = "CIDRs das subnets públicas"
  value       = aws_subnet.public[*].cidr_block
}

output "default_security_group_id" {
  description = "ID do security group padrao"
  value       = aws_security_group.default.id
}

output "nat_gateway_ips" {
  description = "IPs elasticos dos NAT Gateways"
  value       = aws_eip.nat[*].public_ip
}

output "internet_gateway_id" {
  description = "ID do Internet Gateway"
  value       = aws_internet_gateway.this.id
}
```

### Módulo EC2 com Auto Scaling

```hcl
# modules/ec2-asg/main.tf
resource "aws_launch_template" "this" {
  name_prefix   = "${var.name}-"
  image_id      = var.ami_id
  instance_type = var.instance_type
  key_name      = var.key_name
  user_data     = base64encode(var.user_data)

  vpc_security_group_ids = var.security_group_ids

  block_device_mappings {
    device_name = "/dev/xvda"

    ebs {
      volume_size           = var.root_volume_size
      volume_type           = var.root_volume_type
      encrypted             = var.encrypt_volumes
      delete_on_termination = true
    }
  }

  iam_instance_profile {
    arn = var.instance_profile_arn
  }

  monitoring {
    enabled = var.detailed_monitoring
  }

  tag_specifications {
    resource_type = "instance"
    tags = merge(var.tags, {
      Name = "${var.name}-asg"
    })
  }

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_autoscaling_group" "this" {
  name                = "${var.name}-asg"
  vpc_zone_identifier = var.subnet_ids
  target_group_arns   = var.target_group_arns

  min_size             = var.min_size
  max_size             = var.max_size
  desired_capacity     = var.desired_capacity
  health_check_type    = var.health_check_type
  health_check_grace_period = var.health_check_grace_period

  launch_template {
    id      = aws_launch_template.this.id
    version = "$Latest"
  }

  dynamic "tag" {
    for_each = var.tags
    content {
      key                 = tag.key
      value               = tag.value
      propagate_at_launch = true
    }
  }

  lifecycle {
    create_before_destroy = true
  }
}

# Scaling Policies
resource "aws_autoscaling_policy" "cpu_high" {
  count = var.enable_scaling ? 1 : 0

  name                   = "${var.name}-cpu-high"
  scaling_adjustment     = 1
  adjustment_type        = "ChangeInCapacity"
  cooldown               = 300
  autoscaling_group_name = aws_autoscaling_group.this.name
}

resource "aws_autoscaling_policy" "cpu_low" {
  count = var.enable_scaling ? 1 : 0

  name                   = "${var.name}-cpu-low"
  scaling_adjustment     = -1
  adjustment_type        = "ChangeInCapacity"
  cooldown               = 300
  autoscaling_group_name = aws_autoscaling_group.this.name
}
```

## Versionamento de Módulos

### Versionamento Semântico (SemVer)

```
MAJOR.MINOR.PATCH

MAJOR: Mudanças incompatíveis (breaking changes)
MINOR: Novas funcionalidades compatíveis
PATCH: Bug fixes compatíveis
```

### Versionamento com Git Tags

```bash
# Criar tag de versão
git tag v1.0.0
git push origin v1.0.0

git tag v1.1.0
git push origin v1.1.0
```

### Referenciar versões no código

```hcl
# Módulo local (sem versionamento)
module "vpc" {
  source = "./modules/vpc"
}

# Módulo Git (com tag)
module "vpc" {
  source = "git::https://github.com/myorg/terraform-modules.git//vpc?ref=v1.2.0"
}

# Módulo Git (com branch - cuidado!)
module "vpc" {
  source = "git::https://github.com/myorg/terraform-modules.git//vpc?ref=develop"
}

# Módulo do Registry (recomendado)
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"
}

# Módulo do Registry privado
module "internal" {
  source  = "app.terraform.io/myorg/vpc/aws"
  version = "~> 1.0"
}
```

### Estratégia de Versionamento (Projeto Revelo)

No projeto Revelo, adotamos o seguinte fluxo:

```
main (v1.2.0)
  |
  ├── releases/v1.1.x (bug fixes)
  ├── releases/v1.0.x (LTS)
  └── develop (próxima versão)
```

Cada módulo versionado individualmente:

```bash
# Publicar nova versão
git checkout main
git merge develop
git tag v1.3.0
git push origin v1.3.0

# Hotfix
git checkout -b hotfix/v1.2.1 main
# corrigir bug
git checkout main
git merge hotfix/v1.2.1
git tag v1.2.1
git push origin v1.2.1
```

## Publicação em Registry

### Registry Público (Terraform Registry)

```hcl
# terraform-<provider>-<name>
# Exemplo: terraform-aws-vpc

# Estrutura do repositório
terraform-aws-vpc/
├── main.tf
├── variables.tf
├── outputs.tf
├── README.md           # Obrigatório - será exibido no Registry
├── LICENSE
└── examples/
    └── complete/
        ├── main.tf
        ├── variables.tf
        ├── outputs.tf
        └── terraform.tfvars
```

**README.md** (documentação que aparece no Registry):

```markdown
# AWS VPC Module

Terraform module for creating VPC with public and private subnets, NAT Gateways, and security groups.

## Usage

```hcl
module "vpc" {
  source  = "myorg/vpc/aws"
  version = "1.0.0"

  project_name = "myapp"
  environment  = "production"
  vpc_cidr     = "10.0.0.0/16"
  # ...
}
```

## Requirements

| Name | Version |
|------|---------|
| terraform | >= 1.5 |
| aws | ~> 5.0 |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| project_name | Nome do projeto | `string` | n/a | yes |
| environment | Ambiente | `string` | n/a | yes |
| vpc_cidr | CIDR da VPC | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| vpc_id | ID da VPC |
| public_subnet_ids | IDs das subnets públicas |
```

### Registry Privado (Terraform Cloud/Enterprise)

```hcl
# Configuração no Terraform Cloud
# Settings > Registry > Add Module

# provider = "aws" / "gcp" / "azure" / ...
# source = "myorg/vpc/aws"

# Uso no código
module "vpc" {
  source  = "myorg/vpc/aws"
  version = "~> 1.0"
}
```

## Exemplos de Módulos AWS (Projeto Revelo)

### Módulo S3

```hcl
# modules/s3/main.tf
resource "aws_s3_bucket" "this" {
  bucket = var.bucket_name

  tags = merge(var.tags, {
    Name = var.bucket_name
  })
}

resource "aws_s3_bucket_versioning" "this" {
  bucket = aws_s3_bucket.this.id
  versioning_configuration {
    status = var.enable_versioning ? "Enabled" : "Suspended"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "this" {
  bucket = aws_s3_bucket.this.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "this" {
  bucket = aws_s3_bucket.this.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_lifecycle_configuration" "this" {
  count = var.enable_lifecycle_rules ? 1 : 0

  bucket = aws_s3_bucket.this.id

  rule {
    id     = "transition-to-ia"
    status = "Enabled"

    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }

    transition {
      days          = 90
      storage_class = "GLACIER"
    }

    expiration {
      days = var.expiration_days
    }
  }
}
```

```hcl
# Uso do módulo S3
module "logs_bucket" {
  source = "./modules/s3"

  bucket_name        = "app-logs-${var.environment}-${data.aws_caller_identity.current.account_id}"
  enable_versioning  = true
  enable_lifecycle   = true
  expiration_days    = 365

  tags = var.common_tags
}
```

### Módulo RDS

```hcl
# modules/rds/main.tf
resource "aws_db_subnet_group" "this" {
  name       = "${var.name}-db-subnet-group"
  subnet_ids = var.subnet_ids

  tags = var.tags
}

resource "aws_db_instance" "this" {
  identifier = "${var.name}-db"

  engine         = var.engine
  engine_version = var.engine_version
  instance_class = var.instance_class

  db_name  = var.db_name
  username = var.username
  password = var.password
  port     = var.port

  allocated_storage     = var.allocated_storage
  max_allocated_storage = var.max_allocated_storage
  storage_type          = var.storage_type
  storage_encrypted     = true

  db_subnet_group_name   = aws_db_subnet_group.this.name
  vpc_security_group_ids = var.security_group_ids

  backup_retention_period = var.backup_retention_days
  backup_window           = var.backup_window
  maintenance_window      = var.maintenance_window

  multi_az               = var.multi_az
  publicly_accessible    = false
  skip_final_snapshot    = var.skip_final_snapshot
  final_snapshot_identifier = var.skip_final_snapshot ? null : "${var.name}-final-${formatdate("YYYYMMDDHHmmss", timestamp())}"

  enabled_cloudwatch_logs_exports = var.enabled_logs_exports

  tags = var.tags

  lifecycle {
    prevent_destroy = var.prevent_destroy
  }
}
```

## Boas Práticas de Modularização (Projeto Revelo)

### 1. Princípios de Design

1. **Responsabilidade Única**: Cada módulo faz uma coisa bem feita
2. **Composição**: Módulos pequenos compõem infraestruturas maiores
3. **Encapsulamento**: Detalhes internos não vazam para o consumidor
4. **Flexibilidade**: Inputs bem definidos com defaults sensatos
5. **Documentação**: README com exemplos de uso, requisitos e outputs

### 2. Estrutura de Módulo Padrão

```
modules/
├── nome-do-módulo/
│   ├── main.tf          # Recursos principais
│   ├── variables.tf     # Inputs com descrição, tipo e validação
│   ├── outputs.tf       # Outputs úteis para composição
│   ├── locals.tf        # Locals para lógica interna
│   ├── data.tf          # Data sources
│   ├── versions.tf      # Requisitos de versão
│   └── README.md        # Documentação
```

### 3. Uso de Locals para Consistência

```hcl
# modules/vpc/locals.tf
locals {
  name_prefix = "${var.project_name}-${var.environment}"

  common_tags = merge(var.tags, {
    Name        = local.name_prefix
    Environment = var.environment
    ManagedBy   = "terraform"
    Module      = "vpc"
  })

  # Validação
  validate_cidrs = length(var.public_subnet_cidrs) == length(var.availability_zones) ? true : tobool("Numero de subnets públicas deve ser igual ao numero de AZs")
}
```

### 4. Validação Robusta de Inputs

```hcl
variable "instance_type" {
  description = "Tipo de instancia EC2"
  type        = string
  default     = "t3.medium"

  validation {
    condition = can(regex("^(t3|m5|c5|r5)\\.", var.instance_type))
    error_message = "Tipo de instancia invalido. Use familias t3, m5, c5, r5."
  }
}

variable "allowed_ports" {
  description = "Portas permitidas no security group"
  type = list(object({
    port        = number
    protocol    = string
    cidr_blocks = list(string)
  }))
  validation {
    condition = alltrue([
      for rule in var.allowed_ports : rule.port >= 1 && rule.port <= 65535
    ])
    error_message = "Portas devem estar entre 1 e 65535."
  }
}
```

### 5. Condicionais com count/for_each

```hcl
# Criar recursos condicionalmente
resource "aws_nat_gateway" "this" {
  count = var.enable_nat_gateway ? length(var.public_subnet_cidrs) : 0
  # ...
}

# for_each com map
resource "aws_iam_policy" "custom" {
  for_each = var.custom_policies

  name   = each.key
  policy = each.value
}
```

### 6. Composição de Módulos

```hcl
# main.tf - Composição de módulos (padrão Revelo)
module "vpc" {
  source = "./modules/vpc"
  project_name = var.project_name
  environment  = var.environment
  vpc_cidr     = var.vpc_cidr
  # ...
}

module "rds" {
  source = "./modules/rds"
  name   = "${var.project_name}-${var.environment}"

  subnet_ids         = module.vpc.private_subnet_ids
  security_group_ids = [module.vpc.default_security_group_id]
  # ...
}

module "ecs_cluster" {
  source = "./modules/ecs"
  name   = "${var.project_name}-${var.environment}"

  vpc_id         = module.vpc.vpc_id
  subnet_ids     = module.vpc.private_subnet_ids
  db_connection  = module.rds.connection_string
  # ...
}
```

### 7. Tratamento de Dependências

```hcl
# Explícito com depends_on (quando necessário)
resource "aws_instance" "app" {
  # ...
  depends_on = [
    aws_db_instance.main,
    aws_elasticache_cluster.redis
  ]
}

# Implícito via outputs de módulos
module "vpc" {
  source = "./modules/vpc"
}

module "ecs" {
  source    = "./modules/ecs"
  vpc_id    = module.vpc.vpc_id  # Dependência implícita
  subnet_ids = module.vpc.private_subnet_ids
}
```

### 8. Testes de Módulos

```hcl
# tests/basic_test.go (Terratest)
package test

import (
  "testing"
  "github.com/gruntwork-io/terratest/modules/terraform"
)

func TestVPCModule(t *testing.T) {
  terraformOptions := &terraform.Options{
    TerraformDir: "../examples/complete",
    Vars: map[string]interface{}{
      "project_name": "test",
      "environment": "test",
      "vpc_cidr": "10.0.0.0/16",
    },
  }

  defer terraform.Destroy(t, terraformOptions)
  terraform.InitAndApply(t, terraformOptions)

  vpcID := terraform.Output(t, terraformOptions, "vpc_id")
  if vpcID == "" {
    t.Error("VPC ID não deve ser vazio")
  }
}
```

### 9. Exemplo Real: Projeto Revelo

No projeto Revelo, a estrutura de módulos permitiu:

```hcl
# Gerenciar 15+ microserviços com ambientes dev, staging, production
# Cada microserviço usa os mesmos módulos com variáveis diferentes

# environments/production/main.tf
module "service_a" {
  source = "../../modules/service"
  service_name  = "service-a"
  instance_type = "t3.large"
  min_capacity  = 3
  max_capacity  = 10
  # ...
}

module "service_b" {
  source = "../../modules/service"
  service_name  = "service-b"
  instance_type = "t3.medium"
  min_capacity  = 2
  max_capacity  = 5
  # ...
}
```

**Benefícios observados**:
- Redução de 70% na duplicação de código
- Consistencia entre ambientes (dev igual a prod em configuração)
- Onboarding de novos devs em 1 dia (vs 1 semana antes)
- Audit trail completo via Git
- Rollback rapido (reverter commit do módulo)

## Referências

- Terraform Module Registry: https://registry.terraform.io/
- Documentação oficial de módulos: https://developer.hashicorp.com/terraform/language/modules
- Terratest: https://terratest.gruntwork.io/
- Projeto Revelo: exemplos práticos de modularização AWS

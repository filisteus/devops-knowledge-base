# Automação com Terraform

## Visão Geral

Automação com Terraform vai além de simples `terraform apply`. Envolve integração com pipelines CI/CD, ferramentas como Terragrunt, políticas de segurança, infraestrutura imutável e automação pós-deploy. Este guia cobre práticas avançadas baseadas em experiência real.

## CI/CD com Terraform

### Pipeline GitLab CI para Terraform

```yaml
# .gitlab-ci.yml
stages:
  - validate
  - plan
  - apply

variables:
  TF_ROOT: ${CI_PROJECT_DIR}/terraform
  TF_VERSION: "1.6.0"
  TF_VAR_environment: ${CI_ENVIRONMENT_NAME}

cache:
  key: "${CI_COMMIT_REF_SLUG}"
  paths:
    - ${TF_ROOT}/.terraform/

# Template reutilizável
.terraform-init: &terraform-init
  before_script:
    - cd ${TF_ROOT}
    - terraform init -input=false

terraform-validate:
  stage: validate
  image:
    name: hashicorp/terraform:${TF_VERSION}
    entrypoint: [""]
  script:
    - cd ${TF_ROOT}
    - terraform init -backend=false
    - terraform validate
    - terraform fmt -check -diff
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == "main"'

terraform-plan-dev:
  stage: plan
  image:
    name: hashicorp/terraform:${TF_VERSION}
    entrypoint: [""]
  <<: *terraform-init
  script:
    - terraform workspace select dev || terraform workspace new dev
    - terraform plan -out=plan.tfplan
  artifacts:
    paths:
      - ${TF_ROOT}/plan.tfplan
    expire_in: 1 day
  environment:
    name: dev
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'

terraform-apply-dev:
  stage: apply
  image:
    name: hashicorp/terraform:${TF_VERSION}
    entrypoint: [""]
  <<: *terraform-init
  script:
    - terraform workspace select dev
    - terraform apply "plan.tfplan"
  environment:
    name: dev
    action: apply
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
  needs: ["terraform-plan-dev"]

# Pipeline multi-ambiente
terraform-plan-prod:
  stage: plan
  image:
    name: hashicorp/terraform:${TF_VERSION}
    entrypoint: [""]
  <<: *terraform-init
  script:
    - terraform workspace select production || terraform workspace new production
    - terraform plan -out=plan_prod.tfplan
  artifacts:
    paths:
      - ${TF_ROOT}/plan_prod.tfplan
    expire_in: 7 days
  environment:
    name: production
    action: prepare
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'

terraform-apply-prod:
  stage: apply
  image:
    name: hashicorp/terraform:${TF_VERSION}
    entrypoint: [""]
  <<: *terraform-init
  script:
    - terraform workspace select production
    - terraform apply "plan_prod.tfplan"
  environment:
    name: production
    action: apply
  when: manual
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
  needs: ["terraform-plan-prod"]
```

### Pipeline com Approvals

```yaml
# Fluxo com aprovação manual em produção
stages:
  - validate
  - plan
  - security-scan
  - apply-prod

# Job de aprovação (usando GitLab environment protection)
# Configurar no GitLab: Settings > CI/CD > Protected Environments
# production environment requer aprovação de maintainer/owner

terraform-plan-prod:
  stage: plan
  # Gera plano para revisão

# Security scan automático
checkov-scan:
  stage: security-scan
  image:
    name: bridgecrew/checkov:latest
    entrypoint: [""]
  script:
    - checkov -d ${TF_ROOT} --framework terraform
    - checkov -d ${TF_ROOT} --framework terraform --output cli
  allow_failure: false
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'

terraform-apply-prod:
  stage: apply-prod
  when: manual
  # Requer aprovação de 2 pessoas para ambientes protegidos
  environment:
    name: production
    action: apply
    deployment_tier: production
```

### Pipeline GitHub Actions

```yaml
# .github/workflows/terraform.yml
name: Terraform CI/CD

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

env:
  TF_VERSION: 1.6.0
  TF_WORKSPACE: ${{ github.ref_name == 'main' && 'production' || 'dev' }}

jobs:
  terraform:
    name: Terraform Validate and Plan
    runs-on: ubuntu-latest
    
    defaults:
      run:
        working-directory: ./terraform

    steps:
      - uses: actions/checkout@v3

      - uses: hashicorp/setup-terraform@v2
        with:
          terraform_version: ${{ env.TF_VERSION }}

      - name: Terraform Init
        run: terraform init
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

      - name: Terraform Format
        run: terraform fmt -check -diff

      - name: Terraform Validate
        run: terraform validate

      - name: Terraform Plan
        id: plan
        run: terraform plan -no-color -out=plan.tfplan
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

      - name: Post Plan as Comment (PR only)
        if: github.event_name == 'pull_request'
        uses: actions/github-script@v6
        with:
          script: |
            const fs = require('fs');
            const planOutput = fs.readFileSync('${{ env.TF_ROOT }}/plan_output.txt', 'utf8');
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `## Terraform Plan\n\`\`\`\n${planOutput}\n\`\`\``
            });

  apply:
    if: github.ref == 'refs/heads/main'
    needs: [terraform]
    runs-on: ubuntu-latest
    
    environment:
      name: production
    
    steps:
      - uses: actions/checkout@v3
      - uses: hashicorp/setup-terraform@v2
      
      - name: Terraform Apply
        run: |
          terraform init
          terraform workspace select production
          terraform apply -auto-approve plan.tfplan
        working-directory: ./terraform
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

## Terragrunt

Terragrunt é uma camada adicional que elimina duplicação em configurações Terraform, gerenciando estados remotos e variáveis de forma consistente.

### Instalação

```bash
# Linux
wget https://github.com/gruntwork-io/terragrunt/releases/download/v0.54.0/terragrunt_linux_amd64
sudo mv terragrunt_linux_amd64 /usr/local/bin/terragrunt
sudo chmod +x /usr/local/bin/terragrunt

# macOS
brew install terragrunt
```

### Estrutura Terragrunt

```
infrastructure-live/
├── terragrunt.hcl              # Configuração raiz (compartilhada)
├── dev/
│   ├── terragrunt.hcl          # Configuração do ambiente dev
│   ├── vpc/
│   │   └── terragrunt.hcl      # Configuração VPC dev
│   ├── rds/
│   │   └── terragrunt.hcl      # Configuração RDS dev
│   └── ecs/
│       └── terragrunt.hcl      # Configuração ECS dev
└── production/
    ├── terragrunt.hcl
    ├── vpc/
    │   └── terragrunt.hcl
    ├── rds/
    │   └── terragrunt.hcl
    └── ecs/
        └── terragrunt.hcl

infrastructure-modules/
├── vpc/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── rds/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
└── ecs/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

### terragrunt.hcl Raiz

```hcl
# infrastructure-live/terragrunt.hcl
locals {
  # Extrair informações do path para determinar ambiente
  environment = reverse(split("/", get_terragrunt_dir()))[1]
}

# Configuração de remote state (aplicada a todos os módulos)
remote_state {
  backend = "s3"
  config = {
    bucket         = "myorg-terraform-state"
    key            = "${path_relative_to_include()}/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-state-locks"
    
    s3_bucket_tags = {
      Name        = "Terraform State"
      Environment = local.environment
      ManagedBy   = "terragrunt"
    }
  }
  generate = {
    path      = "backend.tf"
    if_exists = "overwrite_terragrunt"
  }
}

# Provider config (gerado automaticamente para todos os módulos)
generate "provider" {
  path      = "provider.tf"
  if_exists = "overwrite_terragrunt"
  contents = <<EOF
provider "aws" {
  region = "${local.environment == "production" ? "us-east-1" : "us-east-1"}"
  default_tags {
    tags = {
      Environment = "${local.environment}"
      ManagedBy   = "terragrunt"
    }
  }
}
EOF
}
```

### terragrunt.hcl por Ambiente

```hcl
# infrastructure-live/dev/terragrunt.hcl
locals {
  environment = "dev"
  aws_region  = "us-east-1"
  vpc_cidr    = "10.0.0.0/16"
}

# Incluir configuração raiz
include "root" {
  path = find_in_parent_folders()
}

inputs = {
  environment  = local.environment
  aws_region   = local.aws_region
  vpc_cidr     = local.vpc_cidr
  instance_type = "t3.medium"
  min_size     = 1
  max_size     = 3
}
```

### terragrunt.hcl por Módulo

```hcl
# infrastructure-live/dev/vpc/terragrunt.hcl
terraform {
  source = "${get_parent_terragrunt_dir()}/../infrastructure-modules//vpc"
}

include "root" {
  path = find_in_parent_folders()
}

inputs = {
  vpc_cidr           = "10.0.0.0/16"
  public_subnets     = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets    = ["10.0.10.0/24", "10.0.20.0/24"]
  availability_zones = ["us-east-1a", "us-east-1b"]
  enable_nat_gateway = true
  single_nat_gateway = true  # Economia em dev
}
```

```hcl
# infrastructure-live/dev/rds/terragrunt.hcl
terraform {
  source = "${get_parent_terragrunt_dir()}/../infrastructure-modules//rds"
}

include "root" {
  path = find_in_parent_folders()
}

dependencies {
  paths = ["../vpc"]
}

inputs = {
  db_name     = "myapp_${local.environment}"
  engine      = "postgres"
  engine_version = "15.3"
  instance_class = "db.t3.medium"
  allocated_storage = 20
  multi_az    = false  # Dev não precisa de HA

  # Obter outputs de dependências
  subnet_ids         = dependency.vpc.outputs.private_subnet_ids
  security_group_ids = [dependency.vpc.outputs.database_security_group_id]
}
```

### Comandos Terragrunt

```bash
# Executar em todos os módulos de um ambiente
cd infrastructure-live/dev
terragrunt run-all plan
terragrunt run-all apply

# Executar em módulo específico
cd infrastructure-live/dev/vpc
terragrunt plan
terragrunt apply

# Destruir em ordem reversa de dependências
terragrunt run-all destroy

# Ver dependências
terragrunt graph-dependencies
```

## Terraform Cloud / Enterprise

### Workspaces no Terraform Cloud

```hcl
# Configuração principal
terraform {
  cloud {
    organization = "mycompany"

    workspaces {
      name = "myapp-production"
      # Ou usar tags:
      # tags = ["myapp", "production"]
    }
  }
}
```

```bash
# Login no Terraform Cloud
terraform login

# Inicializar com configuração cloud
terraform init

# Workspace management via CLI
terraform workspace new dev
terraform workspace new staging
terraform workspace list
```

### VCS-Driven Workflow

```hcl
# terraform.tf
terraform {
  cloud {
    organization = "mycompany"
    
    workspaces {
      tags = ["myapp"]
    }
  }
}
```

1. **VCS Integration**: Conectar repositório Git ao Terraform Cloud
2. **Speculative Plans**: Plan automático em Pull Requests
3. **Auto Apply**: Apply automático em merge para main
4. **Cost Estimation**: Preview de custos das mudanças
5. **Policy Enforcement**: Verificar políticas OPA/Sentinel

### API-Driven Workflow

```bash
# Iniciar run via API
curl -X POST \
  -H "Authorization: Bearer $TFE_TOKEN" \
  -H "Content-Type: application/vnd.api+json" \
  -d '{
    "data": {
      "attributes": {
        "message": "Triggered by CI pipeline",
        "is-destroy": false
      },
      "type": "runs",
      "relationships": {
        "workspace": {
          "data": {
            "type": "workspaces",
            "id": "ws-xxxx"
          }
        }
      }
    }
  }' \
  https://app.terraform.io/api/v2/runs
```

## Infraestrutura Imutável

### Conceitos

Infraestrutura imutável significa que recursos nunca são modificados após criados. Em vez de "consertar" um servidor, cria-se um novo com a configuração correta.

### Implementação com Terraform

```hcl
# Estratégia: Auto Scaling Group + Launch Template
# Em vez de atualizar uma instância, cria-se nova versão do ASG

resource "aws_launch_template" "app" {
  name_prefix   = "app-"
  image_id      = data.aws_ami.amazon_linux_2.id
  instance_type = "t3.medium"

  user_data = base64encode(templatefile("${path.module}/user_data.sh", {
    app_version = var.app_version  # Mudança de versão = novo template
  }))

  # Sempre criar novo antes de destruir
  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_autoscaling_group" "app" {
  name = "app-asg-${var.app_version}"  # Versão no nome

  min_size         = 2
  max_size         = 10
  desired_capacity = 2

  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }

  # Rolling update com tempo mínimo de saúde
  instance_refresh {
    strategy = "Rolling"
    preferences {
      min_healthy_percentage = 50
      instance_warmup        = 300
    }
  }

  lifecycle {
    create_before_destroy = true
    ignore_changes = [
      desired_capacity,  # Não resetar scaling automático
    ]
  }
}
```

### Blue-Green Deployment

```hcl
# Criar dois ASGs: azul (atual) e verde (novo)
resource "aws_autoscaling_group" "blue" {
  count = var.active_color == "blue" ? 1 : 0
  name  = "app-blue-${var.app_version}"
  min_size = var.desired_capacity
  max_size = var.desired_capacity * 2
}

resource "aws_autoscaling_group" "green" {
  count = var.active_color == "green" ? 1 : 0
  name  = "app-green-${var.app_version}"
  min_size = var.desired_capacity
  max_size = var.desired_capacity * 2
}

# Alternar entre cores mudando o target group do load balancer
resource "aws_lb_target_group" "blue" {
  name = "app-blue-tg"
}

resource "aws_lb_target_group" "green" {
  name = "app-green-tg"
}

resource "aws_lb_listener" "main" {
  # Aponta para o target group da cor ativa
  default_action {
    type             = "forward"
    target_group_arn = var.active_color == "blue" ? aws_lb_target_group.blue.arn : aws_lb_target_group.green.arn
  }
}
```

## Políticas de Segurança com Sentinel/OPA

### Sentinel (Terraform Cloud/Enterprise)

```hcl
# Política: Restringir tipos de instância
import "tfplan"

allowed_instance_types = [
  "t3.medium", "t3.large", "t3.xlarge",
  "m5.large", "m5.xlarge", "m5.2xlarge",
  "r5.large", "r5.xlarge",
]

main = rule {
  all tfplan.resources.aws_instance as _, instances {
    all instances as _, instance {
      instance.applied.instance_type in allowed_instance_types
    }
  }
}
```

```hcl
# Política: Obrigar tags
import "tfplan"

required_tags = ["Environment", "Owner", "Project", "CostCenter"]

main = rule {
  all tfplan.resource_changes as _, change {
    change.mode == "managed" and not change.type in ["aws_s3_bucket_public_access_block"] imply
    has_required_tags(change)
  }
}

has_required_tags = rule {
  all required_tags as tag {
    change.change.after.tags[tag] else false
  }
}
```

```hcl
# Política: Proibir S3 público
import "tfplan"

main = rule {
  all tfplan.resources.aws_s3_bucket as _, instances {
    all instances as _, instance {
      not instance.applied.acl in ["public-read", "public-read-write"]
    }
  }
}
```

### OPA (Open Policy Agent) com Terraform

```rego
# policy/terraform.rego
package terraform

# Proibir CIDR 0.0.0.0/0 em security groups
deny[msg] {
  resource := input.resource_changes[_]
  resource.type == "aws_security_group_rule"
  resource.change.after.cidr_blocks[_] == "0.0.0.0/0"
  resource.change.after.from_port != 443
  resource.change.after.from_port != 80
  
  msg = sprintf("Security group rule %s expoe porta %d para 0.0.0.0/0", [
    resource.address,
    resource.change.after.from_port
  ])
}

# Obrigar encryption em volumes EBS
deny[msg] {
  resource := input.resource_changes[_]
  resource.type == "aws_instance"
  not resource.change.after.root_block_device.encrypted
  
  msg = sprintf("Instancia %s tem volume root sem encryption", [resource.address])
}

# Verificar tags obrigatórias
required_tags := {"Environment", "Owner", "ManagedBy"}

deny[msg] {
  resource := input.resource_changes[_]
  resource.mode == "managed"
  tags := resource.change.after.tags
  
  missing := required_tags - {tag | tags[tag]}
  count(missing) > 0
  
  msg = sprintf("Tags obrigatorias faltando em %s: %v", [resource.address, missing])
}
```

```bash
# Executar OPA contra plano Terraform
terraform plan -out=plan.tfplan
terraform show -json plan.tfplan > plan.json
opa eval --data policy/terraform.rego --input plan.json "data.terraform.deny"
```

## Integração com Ansible para Configuração Pós-Deploy

### Workflow Híbrido

```
Terraform (Provisionamento)
  ├── Cria VPC, subnets, security groups
  ├── Cria instâncias EC2
  ├── Cria RDS, ElastiCache, S3
  └── Output: IPs, DNS, endpoints

Ansible (Configuração)
  ├── Instala pacotes e dependências
  ├── Configura aplicação
  ├── Deploy de certificados
  └── Health check pós-configuração
```

### Integração via Terraform Provisioner (Último Caso)

```hcl
# NOTA: Provisioners são último recurso!
# Prefira user_data ou ferramentas externas

resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.medium"

  # Gerar inventário Ansible como output
  provisioner "local-exec" {
    command = <<EOF
cat > inventory/hosts <<INI
[webservers]
${self.public_ip} ansible_user=ubuntu ansible_ssh_private_key_file=${var.ssh_key_path}
INI
EOF
  }
}

# Output para Ansible
output "ansible_inventory" {
  value = <<EOF
[webservers]
${aws_instance.web.public_ip} ansible_user=ubuntu
EOF
}
```

### Integração via Pipeline (Recomendado)

```yaml
# .gitlab-ci.yml
stages:
  - terraform
  - ansible

terraform-apply:
  stage: terraform
  script:
    - terraform init
    - terraform apply -auto-approve
    # Gerar inventário dinâmico
    - terraform output -json > /tmp/tf_output.json
  artifacts:
    paths:
      - /tmp/tf_output.json

ansible-deploy:
  stage: ansible
  script:
    # Gerar inventário a partir do output do Terraform
    - |
      python3 -c "
      import json
      with open('/tmp/tf_output.json') as f:
          data = json.load(f)
      
      inventory = {
        'webservers': {
          'hosts': {
            host: {'ansible_host': ip}
            for host, ip in data['instance_ips']['value'].items()
          }
        }
      }
      
      with open('inventory/production.json', 'w') as f:
          json.dump(inventory, f)
      "
    - ansible-playbook -i inventory/production.json playbooks/deploy-app.yml
```

### Playbook Ansible Integrado

```yaml
# playbooks/deploy-app.yml
---
- name: Configurar servidor web
  hosts: webservers
  become: yes
  vars:
    app_version: "{{ lookup('env', 'APP_VERSION') | default('latest') }}"
    db_endpoint: "{{ lookup('env', 'DB_ENDPOINT') }}"
    redis_endpoint: "{{ lookup('env', 'REDIS_ENDPOINT') }}"

  tasks:
    - name: Instalar dependências
      apt:
        name:
          - nginx
          - certbot
          - python3-pip
          - docker.io
        state: present
        update_cache: yes

    - name: Configurar nginx
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/sites-available/app
      notify: restart nginx

    - name: Deploy aplicação via Docker
      docker_container:
        name: app
        image: "registry.example.com/app:{{ app_version }}"
        state: started
        restart_policy: always
        env:
          DB_HOST: "{{ db_endpoint }}"
          REDIS_HOST: "{{ redis_endpoint }}"
        ports:
          - "8080:8080"

    - name: Health check
      uri:
        url: "http://localhost:8080/health"
        status_code: 200
      register: health
      retries: 5
      delay: 10
      until: health.status == 200

  handlers:
    - name: restart nginx
      service:
        name: nginx
        state: restarted
```

### Gerando Inventário Dinâmico

```python
#!/usr/bin/env python3
# inventory/tf_inventory.py
# Inventário dinâmico que lê outputs do Terraform

import json
import subprocess
import sys

def get_tf_output():
    """Executa terraform output e retorna JSON"""
    result = subprocess.run(
        ["terraform", "output", "-json"],
        capture_output=True,
        text=True,
        cwd="/path/to/terraform"
    )
    return json.loads(result.stdout)

def build_inventory():
    """Constrói inventário Ansible a partir do Terraform"""
    tf = get_tf_output()
    
    inventory = {
        "_meta": {
            "hostvars": {}
        },
        "all": {
            "children": ["webservers", "databases"]
        },
        "webservers": {
            "hosts": []
        },
        "databases": {
            "hosts": []
        }
    }
    
    # Processar instâncias EC2
    for name, details in tf.get("instances", {}).get("value", {}).items():
        host = f"ec2-{details['public_ip'].replace('.', '-')}"
        inventory["_meta"]["hostvars"][host] = {
            "ansible_host": details["public_ip"],
            "ansible_user": "ubuntu",
            "instance_id": details["id"],
            "environment": details.get("environment", "unknown")
        }
        inventory["webservers"]["hosts"].append(host)
    
    # Adicionar endpoints RDS como grupos
    if "rds_endpoint" in tf:
        inventory["_meta"]["hostvars"]["rds-primary"] = {
            "ansible_connection": "local",
            "rds_endpoint": tf["rds_endpoint"]["value"]
        }
        inventory["databases"]["hosts"].append("rds-primary")
    
    return inventory

if __name__ == "__main__":
    if len(sys.argv) > 1 and sys.argv[1] == "--list":
        print(json.dumps(build_inventory()))
    elif len(sys.argv) > 2 and sys.argv[1] == "--host":
        print(json.dumps({}))
    else:
        print(json.dumps(build_inventory()))
```

```bash
# Usar inventário dinâmico
ansible-playbook -i inventory/tf_inventory.py playbooks/deploy.yml
```

## Automatização de Plan/Apply em Pipelines

### Script de Automação Completo

```bash
#!/bin/bash
# scripts/terraform-pipeline.sh
# Script de automação Terraform para CI/CD

set -euo pipefail

TF_DIR="${1:-terraform}"
ENVIRONMENT="${2:-dev}"
ACTION="${3:-plan}"
AUTO_APPROVE="${4:-false}"

echo "=== Terraform Pipeline ==="
echo "Diretorio: ${TF_DIR}"
echo "Ambiente: ${ENVIRONMENT}"
echo "Acao: ${ACTION}"

cd "${TF_DIR}"

# Função para log
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1"
}

# 1. Init
log "Inicializando Terraform..."
terraform init -input=false -backend-config="environments/${ENVIRONMENT}/backend.tfvars"

# 2. Workspace
log "Configurando workspace ${ENVIRONMENT}..."
terraform workspace select "${ENVIRONMENT}" || terraform workspace new "${ENVIRONMENT}"

# 3. Validate
log "Validando configuração..."
terraform validate

# 4. Plan / Apply
case "${ACTION}" in
    plan)
        log "Gerando plano..."
        terraform plan \
            -var-file="environments/${ENVIRONMENT}/terraform.tfvars" \
            -out="plan_${ENVIRONMENT}.tfplan"
        
        # Salvar output legível para review
        terraform plan \
            -var-file="environments/${ENVIRONMENT}/terraform.tfvars" \
            -no-color > "plan_${ENVIRONMENT}.txt"
        
        log "Plano salvo: plan_${ENVIRONMENT}.tfplan"
        ;;
    
    apply)
        if [ "${AUTO_APPROVE}" = "true" ]; then
            log "Aplicando alterações (auto-approve)..."
            terraform apply -auto-approve \
                -var-file="environments/${ENVIRONMENT}/terraform.tfvars"
        else
            log "Aplicando plano salvo..."
            if [ -f "plan_${ENVIRONMENT}.tfplan" ]; then
                terraform apply "plan_${ENVIRONMENT}.tfplan"
            else
                terraform apply \
                    -var-file="environments/${ENVIRONMENT}/terraform.tfvars"
            fi
        fi
        ;;
    
    destroy)
        if [ "${ENVIRONMENT}" = "production" ]; then
            echo "ERRO: Nao e possivel destruir ambiente de produção via pipeline!"
            exit 1
        fi
        
        log "Destruindo ambiente ${ENVIRONMENT}..."
        if [ "${AUTO_APPROVE}" = "true" ]; then
            terraform destroy -auto-approve \
                -var-file="environments/${ENVIRONMENT}/terraform.tfvars"
        else
            terraform destroy \
                -var-file="environments/${ENVIRONMENT}/terraform.tfvars"
        fi
        ;;
    
    *)
        echo "Acao invalida: ${ACTION}. Use: plan, apply, destroy"
        exit 1
        ;;
esac

log "Pipeline concluido com sucesso!"
```

### CI/CD Job Usando o Script

```yaml
# GitLab CI usando o script de automação
terraform-custom:
  stage: deploy
  image: hashicorp/terraform:1.6.0
  script:
    - chmod +x scripts/terraform-pipeline.sh
    - ./scripts/terraform-pipeline.sh terraform ${CI_ENVIRONMENT_NAME} plan
  artifacts:
    paths:
      - terraform/plan_*.txt
    expire_in: 1 week
  environment:
    name: ${CI_ENVIRONMENT_NAME}
```

## Boas Práticas de Automação

### 1. Terraform Version Management

```bash
# .tfswitchrc ou .terraform-version
1.6.0

# Instalar automaticamente no CI
tfenv install
```

### 2. Cache de Providers

```bash
# CI: cache do diretório .terraform para acelerar init
variables:
  TF_PLUGIN_CACHE_DIR: "${CI_PROJECT_DIR}/.terraform.d/plugin-cache"

cache:
  paths:
    - .terraform/
    - .terraform.d/plugin-cache/
```

### 3. Segurança em Pipeline

```yaml
# Nunca expor secrets nos logs
variables:
  TF_IN_AUTOMATION: "true"
  TF_INPUT: "0"

# Usar tokens temporários
before_script:
  - export AWS_ACCESS_KEY_ID=${AWS_ACCESS_KEY_ID}
  - export AWS_SECRET_ACCESS_KEY=${AWS_SECRET_ACCESS_KEY}
  - export AWS_SESSION_TOKEN=${AWS_SESSION_TOKEN}  # STS temporary
```

### 4. Notificações

```yaml
after_script:
  - |
    if [ "$CI_JOB_STATUS" == "failed" ]; then
      curl -X POST -H "Content-Type: application/json" \
        -d '{"text": "Falha no pipeline Terraform: '"${CI_JOB_URL}"'"}' \
        ${SLACK_WEBHOOK_URL}
    fi
```

### 5. Cost Estimation

```yaml
infracost:
  stage: validate
  image:
    name: infracost/infracost:latest
    entrypoint: [""]
  script:
    - infracost breakdown --path terraform/
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
```

## Referências

- Terragrunt: https://terragrunt.gruntwork.io/
- Terraform Cloud: https://developer.hashicorp.com/terraform/cloud-docs
- Sentinel: https://developer.hashicorp.com/sentinel/docs
- OPA: https://www.openpolicyagent.org/
- Infracost: https://www.infracost.io/
- Checkov: https://www.checkov.io/

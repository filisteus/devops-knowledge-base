# Terraform com OpenStack

## Provider OpenStack

O provider OpenStack para Terraform permite gerenciar recursos de nuvem OpenStack usando código HCL.

### Instalação

```hcl
# provider.tf
terraform {
  required_version = ">= 1.5"
  required_providers {
    openstack = {
      source  = "terraform-provider-openstack/openstack"
      version = "~> 1.53"
    }
  }
}

provider "openstack" {
  user_name           = var.os_username
  tenant_name         = var.os_tenant_name
  password            = var.os_password
  auth_url            = var.os_auth_url
  region              = var.os_region
  user_domain_name    = "Default"
  project_domain_name = "Default"

  # Opcional: usar application credential
  # application_credential_id     = var.app_cred_id
  # application_credential_secret = var.app_cred_secret
}
```

### Autenticação

O provider suporta múltiplos métodos de autenticação:

```bash
# Método 1: Arquivo openrc (source)
source ~/openrc.sh
export OS_USERNAME=admin
export OS_PASSWORD=senha_segura
export OS_PROJECT_NAME=admin
export OS_USER_DOMAIN_NAME=Default
export OS_PROJECT_DOMAIN_NAME=Default
export OS_AUTH_URL=https://cloud.example.com:5000/v3
export OS_IDENTITY_API_VERSION=3

# Método 2: Application Credentials (recomendado)
openstack application credential create terraform \
  --description "Credentials for Terraform automation" \
  --unrestricted
# Saída: application_credential_id e application_credential_secret
```

```hcl
# Uso de application credentials no provider
provider "openstack" {
  auth_url                     = "https://cloud.example.com:5000/v3"
  application_credential_id    = var.app_cred_id
  application_credential_secret = var.app_cred_secret
}
```

## Provisionamento de Instâncias

### Exemplo Básico

```hcl
# variables.tf
variable "os_username" { sensitive = true }
variable "os_password" { sensitive = true }
variable "os_auth_url" {}
variable "os_tenant_name" {}
variable "os_region" { default = "RegionOne" }

variable "instance_count" {
  description = "Número de instâncias"
  type        = number
  default     = 1
}

variable "flavor_name" {
  description = "Flavor da instância"
  default     = "m1.small"
}

variable "image_name" {
  description = "Nome da imagem (Glance)"
  default     = "Ubuntu-22.04"
}

variable "keypair_name" {
  description = "Nome do keypair existente no OpenStack"
  default     = "admin-key"
}
```

```hcl
# main.tf
# Data sources
data "openstack_images_image_v2" "image" {
  name        = var.image_name
  most_recent = true
}

data "openstack_compute_flavor_v2" "flavor" {
  name = var.flavor_name
}

data "openstack_networking_network_v2" "external" {
  name = "public-net"
}

# Security Group
resource "openstack_networking_secgroup_v2" "basic" {
  name        = "basic-sg"
  description = "Security group básico - SSH e ICMP"
}

resource "openstack_networking_secgroup_rule_v2" "ssh" {
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 22
  port_range_max    = 22
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.basic.id
}

resource "openstack_networking_secgroup_rule_v2" "icmp" {
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "icmp"
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.basic.id
}

# Instâncias
resource "openstack_compute_instance_v2" "server" {
  count = var.instance_count

  name        = "server-${count.index + 1}"
  image_id    = data.openstack_images_image_v2.image.id
  flavor_id   = data.openstack_compute_flavor_v2.flavor.id
  key_pair    = var.keypair_name
  config_drive = true

  network {
    name = "internal-net"
  }

  metadata = {
    environment = "dev"
    managed_by  = "terraform"
    service     = "web"
  }

  lifecycle {
    ignore_changes = [
      image_id,
      user_data,
    ]
  }
}

# Floating IP
resource "openstack_networking_floatingip_v2" "fip" {
  count = var.instance_count
  pool  = "public-net"
}

resource "openstack_compute_floatingip_associate_v2" "fip_assoc" {
  count       = var.instance_count
  floating_ip = openstack_networking_floatingip_v2.fip[count.index].address
  instance_id = openstack_compute_instance_v2.server[count.index].id
}
```

```hcl
# outputs.tf
output "instance_ips" {
  value = {
    for idx, server in openstack_compute_instance_v2.server :
    server.name => {
      private_ip = server.access_ip_v4
      public_ip  = openstack_networking_floatingip_v2.fip[idx].address
    }
  }
}

output "instance_ids" {
  value = [for server in openstack_compute_instance_v2.server : server.id]
}
```

## Provisionamento de Redes

### Rede Self-Service Completa

```hcl
# Rede interna
resource "openstack_networking_network_v2" "internal" {
  name           = "terraform-internal-net"
  admin_state_up = true
}

resource "openstack_networking_subnet_v2" "internal" {
  name       = "terraform-internal-subnet"
  network_id = openstack_networking_network_v2.internal.id
  cidr       = "10.0.10.0/24"
  ip_version = 4
  dns_nameservers = ["8.8.8.8", "1.1.1.1"]
}

# Roteador
resource "openstack_networking_router_v2" "router" {
  name                = "terraform-router"
  external_network_id = data.openstack_networking_network_v2.external.id
}

resource "openstack_networking_router_interface_v2" "router_iface" {
  router_id = openstack_networking_router_v2.router.id
  subnet_id = openstack_networking_subnet_v2.internal.id
}

# Porta com IP fixo
resource "openstack_networking_port_v2" "web" {
  name       = "web-port"
  network_id = openstack_networking_network_v2.internal.id

  fixed_ip {
    subnet_id  = openstack_networking_subnet_v2.internal.id
    ip_address = "10.0.10.100"
  }
}

# Instância usando porta específica
resource "openstack_compute_instance_v2" "web" {
  name      = "web-server"
  image_id  = data.openstack_images_image_v2.image.id
  flavor_id = data.openstack_compute_flavor_v2.flavor.id
  key_pair  = var.keypair_name

  network {
    port = openstack_networking_port_v2.web.id
  }
}
```

## Volumes e Block Storage

### Volume Persistentes

```hcl
# Volume básico
resource "openstack_blockstorage_volume_v3" "data" {
  name        = "data-volume"
  description = "Volume de dados para aplicação"
  size        = 50  # GB
  volume_type = "ssd"  # Opcional: gold, ssd, hdd
  image_id    = data.openstack_images_image_v2.image.id
}

# Anexar volume à instância
resource "openstack_compute_volume_attach_v2" "data_attach" {
  instance_id = openstack_compute_instance_v2.server[0].id
  volume_id   = openstack_blockstorage_volume_v3.data.id
  device      = "/dev/vdb"  # Opcional: OpenStack escolhe automaticamente
}

# Volume a partir de snapshot
resource "openstack_blockstorage_volume_v3" "from_snapshot" {
  name        = "restored-volume"
  description = "Volume restaurado de snapshot"
  size        = 50
  snapshot_id = openstack_blockstorage_snapshot_v3.data_snapshot.id
}

# Snapshot de volume
resource "openstack_blockstorage_snapshot_v3" "data_snapshot" {
  name        = "data-snapshot-${formatdate("YYYYMMDD", timestamp())}"
  volume_id   = openstack_blockstorage_volume_v3.data.id
  description = "Snapshot automático - backup"
}
```

## Security Groups Avançados

```hcl
# Security group para servidor web
resource "openstack_networking_secgroup_v2" "web_sg" {
  name        = "web-security-group"
  description = "Regras para servidor web (HTTP/HTTPS)"
}

resource "openstack_networking_secgroup_rule_v2" "web_sg_http" {
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 80
  port_range_max    = 80
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.web_sg.id
}

resource "openstack_networking_secgroup_rule_v2" "web_sg_https" {
  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 443
  port_range_max    = 443
  remote_ip_prefix  = "0.0.0.0/0"
  security_group_id = openstack_networking_secgroup_v2.web_sg.id
}

# Regra usando security group como source (comunicação entre serviços)
resource "openstack_networking_secgroup_rule_v2" "app_to_db" {
  direction             = "ingress"
  ethertype             = "IPv4"
  protocol              = "tcp"
  port_range_min        = 3306
  port_range_max        = 3306
  remote_group_id       = openstack_networking_secgroup_v2.app_sg.id
  security_group_id     = openstack_networking_secgroup_v2.db_sg.id
}

# Security group com Terraform interpolation
resource "openstack_networking_secgroup_v2" "monitoring_sg" {
  name        = "monitoring-sg"
  description = "Regras para monitoração interna"
}

locals {
  monitoring_cidrs = ["10.0.0.0/16", "172.16.0.0/12"]
}

resource "openstack_networking_secgroup_rule_v2" "monitoring" {
  for_each = toset(local.monitoring_cidrs)

  direction         = "ingress"
  ethertype         = "IPv4"
  protocol          = "tcp"
  port_range_min    = 9100  # Node Exporter
  port_range_max    = 9100
  remote_ip_prefix  = each.value
  security_group_id = openstack_networking_secgroup_v2.monitoring_sg.id
}
```

## Módulos Terraform para OpenStack

### Exemplo de Módulo: compute-instance

```hcl
# modules/compute-instance/main.tf
variable "name" {}
variable "flavor_name" { default = "m1.small" }
variable "image_name" {}
variable "network_name" { default = "internal-net" }
variable "keypair_name" {}
variable "security_groups" { type = list(string) }
variable "user_data" { default = null }
variable "metadata" { type = map(string) }

resource "openstack_compute_instance_v2" "instance" {
  name        = var.name
  flavor_name = var.flavor_name
  image_name  = var.image_name
  key_pair    = var.keypair_name
  user_data   = var.user_data
  metadata    = var.metadata

  network {
    name = var.network_name
  }

  security_groups = var.security_groups
}

output "instance_id" {
  value = openstack_compute_instance_v2.instance.id
}

output "access_ip_v4" {
  value = openstack_compute_instance_v2.instance.access_ip_v4
}
```

```hcl
# Uso do módulo
module "web_server" {
  source = "./modules/compute-instance"

  name       = "web-01"
  flavor_name = "m1.medium"
  image_name  = "Ubuntu-22.04"
  keypair_name = var.keypair_name
  security_groups = [openstack_networking_secgroup_v2.web_sg.name]
  metadata = {
    environment = "production"
    role        = "web"
    managed_by  = "terraform"
  }
}
```

### Terraform Registry Modules

```hcl
# Módulo do Registry
module "compute" {
  source  = "terraform-openstack-modules/compute/openstack"
  version = "~> 1.0"

  instance_name = "app-server"
  image_name    = "CentOS-9"
  flavor_name   = "m1.medium"
  keypair_name  = "admin-key"
  network_name  = "internal-net"
}
```

## Boas Práticas

### Estrutura de Diretórios

```
terraform-openstack/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   └── production/
├── modules/
│   ├── compute-instance/
│   ├── network/
│   └── storage/
├── scripts/
│   └── deploy.sh
├── terraform.tf
├── variables.tf
└── outputs.tf
```

### Remote State (Swift ou S3)

```hcl
# backend.tf
terraform {
  backend "s3" {
    bucket         = "terraform-state-bucket"
    key            = "openstack/dev/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"
  }
}

# Alternativa: Swift (Object Storage do OpenStack)
# backend "swift" {
#   container = "terraform-state"
#   archive_container = "terraform-state-archive"
# }
```

### Variáveis Sensíveis

```hcl
# Variáveis marcadas como sensitive
variable "os_password" {
  description = "Senha do admin OpenStack"
  type        = string
  sensitive   = true
}

variable "app_cred_secret" {
  description = "Application credential secret"
  type        = string
  sensitive   = true
}

# Usar em CI/CD via variáveis de ambiente
# export TF_VAR_os_password="senha_segura"
```

### Lifecycle e Prevenção de Destruição

```hcl
resource "openstack_blockstorage_volume_v3" "critical_data" {
  name = "critical-data"
  size = 100
}

resource "openstack_compute_instance_v2" "production" {
  name      = "prod-db"
  flavor_id = data.openstack_compute_flavor_v2.flavor.id
  image_id  = data.openstack_images_image_v2.image.id

  lifecycle {
    prevent_destroy = true  # Impede destruição acidental
    ignore_changes = [
      image_id,
      user_data,
    ]
  }
}
```

## Comandos Úteis

```bash
# Validar configuração
terraform validate

# Ver plano
terraform plan -var-file=environments/dev/terraform.tfvars

# Aplicar
terraform apply -auto-approve \
  -var-file=environments/dev/terraform.tfvars

# Destruir com cuidado
terraform plan -destroy
terraform destroy -var-file=environments/dev/terraform.tfvars

# Formatar código
terraform fmt -recursive

# Listar recursos no state
terraform state list

# Remover recurso específico do state
terraform state rm openstack_compute_instance_v2.server[0]
```

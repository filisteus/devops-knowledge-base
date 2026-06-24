# Inventarios Ansible

Baseado na estrutura real de inventarios utilizada no TJBA e no homelab do autor.

## Sumário

1. [Inventarios Estáticos](#inventarios-estáticos)
2. [Inventarios Dinâmicos](#inventarios-dinâmicos)
3. [Group Vars e Host Vars](#group-vars-e-host-vars)
4. [Padroes de Inventario](#padroes-de-inventario)
5. [Estrategias de Organização](#estrategias-de-organização)
6. [Exemplos Sanitizados](#exemplos-sanitizados)

---

## Inventarios Estáticos

### Formato INI

Formato tradicional, mais conciso. Adequado para ambientes pequenos.

```ini
# inventory/production.ini
[webservers]
web01.tjba.jus.br
web02.tjba.jus.br

[database_servers]
db01.tjba.jus.br
db02.tjba.jus.br

[application_servers]
app01.tjba.jus.br
app02.tjba.jus.br

[all:vars]
ansible_user=ansible
ansible_become=yes
ansible_become_method=sudo
ansible_python_interpreter=/usr/bin/python3
```

### Formato YAML (recomendado)

Mais legivel, suporta estrutura rica e aninhamento. Formato usado no TJBA.

```yaml
# inventory/production.yml
---
all:
  children:
    webservers:
      hosts:
        web01.tjba.jus.br:
        web02.tjba.jus.br:
      vars:
        apache_service: httpd

    database_servers:
      hosts:
        db01.tjba.jus.br:
        db02.tjba.jus.br:
      vars:
        postgres_service: postgresql
        mysql_service: mysqld

    application_servers:
      hosts:
        app01.tjba.jus.br:
          ansible_host: 10.10.1.10
        app02.tjba.jus.br:
          ansible_host: 10.10.1.11

  vars:
    ansible_user: ansible
    ansible_become: yes
    ansible_become_method: sudo
    ansible_python_interpreter: /usr/bin/python3
```

### Vantagens do YAML sobre INI

| Característica | INI | YAML |
|---------------|-----|------|
| Estrutura aninhada | Limitado | Completo |
| Variáveis por host | Dificil | Nativo |
| Múltiplos grupos pais | Nao suporta | Suporta |
| Integração com AWX | OK | Melhor |
| Validação via schema | Nao | Sim (yamllint) |

---

## Inventarios Dinâmicos

### AWS EC2

Plugin usado no TJBA para detectar automaticamente instancias EC2:

```yaml
# aws_ec2.yml
---
plugin: amazon.aws.aws_ec2
regions:
  - sa-east-1
filters:
  tag:Environment:
    - production
    - staging
  instance-state-name:
    - running
hostnames:
  - dns-name
  - private-dns-name
compose:
  ansible_host: private_ip_address
  ansible_user: "'ec2-user'"
keyed_groups:
  - key: tags.Environment
    prefix: env
  - key: tags.Role
    prefix: role
  - key: placement.region
    prefix: aws
```

Para usar no AWX:
1. Criar um inventario do tipo "Inventory Plugin"
2. Selecionar plugin "AWS EC2"
3. Associar Credential AWS
4. Colar o YAML acima no campo "Source Variables"

### VMware vSphere

```yaml
# vmware.yml
---
plugin: vmware.vmware_vm_inventory
hostname: vcenter.tjba.jus.br
username: "{{ lookup('env', 'VMWARE_USER') }}"
password: "{{ lookup('env', 'VMWARE_PASSWORD') }}"
validate_certs: false
properties:
  - guest.hostName
  - guest.ipAddress
  - config.hardware.memoryMB
  - config.hardware.numCPU
strict: false
keyed_groups:
  - key: guest.guestFullName
    prefix: os
hostnames:
  - guest.hostName
compose:
  ansible_host: guest.ipAddress
```

### OpenStack

```yaml
# openstack.yml
---
plugin: openstack.cloud.inventory
expand_hostvars: true
fail_on_errors: true
keyed_groups:
  - key: openstack.metadata.group
    prefix: "os_"
hostname_resolve: public
```

---

## Group Vars e Host Vars

### Estrutura de diretorios

```
inventory/
|-- production.yml          # Inventario principal
|-- staging.yml             # Inventario de homologação
|-- testing.yml             # Inventario de testes
|-- host_vars/              # Variáveis por host
|   |-- web01.tjba.jus.br.yml
|   |-- db01.tjba.jus.br.yml
|-- group_vars/             # Variáveis por grupo
    |-- all.yml             # Aplica a todos os hosts
    |-- webservers.yml      # Aplica ao grupo webservers
    |-- database_servers.yml
```

### group_vars/all.yml (usado no TJBA)

```yaml
---
# Variáveis globais para todos os hosts

# Thresholds de monitoramento
memory_alert_threshold: 85
disk_alert_threshold: 90
swap_alert_threshold: 50
cpu_alert_threshold: 80

# Configuracoes de backup
backup_base_dir: /backup
backup_retention_days: 30
backup_paths:
  - /etc
  - /var/log
  - /opt/applications

# Configuracoes de notificação
alert_email: equipe-linux@tjba.jus.br
slack_webhook: ""  # Configure se usar Slack

# Configuracoes de log
log_server: ""  # Configure se tiver servidor central de logs
log_port: 514

# Timezone
timezone: America/Bahia
```

### group_vars/webservers.yml

```yaml
---
# Variáveis especificas para servidores web

apache_service: httpd
apache_config_path: /etc/httpd/conf/httpd.conf
apache_log_path: /var/log/httpd
apache_document_root: /var/www/html

# Módulos Apache necessarios
apache_modules:
  - mod_ssl
  - mod_rewrite
  - mod_proxy
  - mod_proxy_http

# Portas
http_port: 80
https_port: 443
```

### host_vars (exemplo)

```yaml
# host_vars/web01.tjba.jus.br.yml
---
apache_server_name: web01.tjba.jus.br
apache_listen_port: 443
ssl_certificate_file: /etc/pki/tls/certs/web01.crt
ssl_certificate_key_file: /etc/pki/tls/private/web01.key
monitoring_priority: critical
```

---

## Padroes de Inventario

### Estrutura por ambiente

```
inventory/
|-- production/            # Diretorio com múltiplos arquivos
|   |-- inventory.yml
|   |-- group_vars/
|   |-- host_vars/
|-- staging/
|   |-- inventory.yml
|   |-- group_vars/
|-- testing/
    |-- inventory.yml
```

### Configuração no ansible.cfg

```ini
[defaults]
# Com inventario único
inventory = inventory/production.yml

# OU com múltiplos inventarios (diretorio)
inventory = inventory/
```

### Exemplo: Production vs Staging

**production.yml**:
```yaml
all:
  children:
    webservers:
      hosts:
        web01.tjba.jus.br:
        web02.tjba.jus.br:
    database_servers:
      hosts:
        db01.tjba.jus.br:
        db02.tjba.jus.br:
    application_servers:
      hosts:
        app01.tjba.jus.br:
        app02.tjba.jus.br:
```

**staging.yml**:
```yaml
all:
  children:
    webservers:
      hosts:
        web-stg01.tjba.jus.br:
    database_servers:
      hosts:
        db-stg01.tjba.jus.br:
```

---

## Estrategias de Organização

### 1. Por ambiente (recomendado)

Separar inventarios por ambiente (production, staging, testing).
Cada ambiente tem seu próprio arquivo YAML. Usar o AWX para selecionar
o inventario correto em cada Job Template.

### 2. Por função

Agrupar hosts por função (webservers, database_servers, application_servers).
Facilita aplicar playbooks especificos para cada tipo de servidor.

### 3. Por localização física

```
datacenter_a/
datacenter_b/
```

Util no TJBA para separar servidores do DC principal (TJBA) dos servidores
em nuvem (AWS).

### 4. Grupos filhos e pais

```yaml
all:
  children:
    rhel_servers:
      hosts:
        web01.tjba.jus.br:
        db01.tjba.jus.br:
    ubuntu_servers:
      hosts:
        app01.ubuntu.local:
    linux_servers:
      children:
        rhel_servers:
        ubuntu_servers:
    production:
      children:
        linux_servers:
```

### 5. Uso de padroes (patterns)

```bash
# Todos os servidores
ansible all -m ping

# Apenas webservers
ansible webservers -m ping

# Webservers E database_servers (uniao)
ansible 'webservers:database_servers' -m ping

# Todos EXCETO database_servers
ansible 'all:!database_servers' -m ping

# Interseção: hosts que estao em ambos os grupos
ansible 'webservers:&production' -m ping
```

---

## Exemplos Sanitizados

### Estrutura real do TJBA

```
playbooks-monitoração/
|-- ansible.cfg
|-- inventory/
|   |-- production.yml
|   |-- staging.yml
|-- group_vars/
|   |-- all.yml
|   |-- webservers.yml
|-- roles/
|   |-- common/
|       |-- tasks/main.yml
|       |-- handlers/main.yml
|       |-- defaults/main.yml
|-- collections/
    |-- requirements.yml
```

### requirements.yml das collections

```yaml
---
collections:
  - name: community.general
```

### Inventario de staging

```yaml
---
all:
  children:
    webservers:
      hosts:
        web-stg01.tjba.jus.br:
      vars:
        apache_service: httpd
    database_servers:
      hosts:
        db-stg01.tjba.jus.br:
      vars:
        postgres_service: postgresql
  vars:
    ansible_user: ansible
    ansible_become: yes
    ansible_become_method: sudo
    ansible_python_interpreter: /usr/bin/python3
```

### Dicas de seguranca para inventarios

1. **Nunca colocar senhas em inventarios** - Usar Ansible Vault ou Credentials do AWX
2. **Host key checking desabilitado** - `host_key_checking = False` em ambientes com recriação frequente de servidores
3. **ansible_user separado por grupo** - Cada grupo pode ter seu próprio usuario de conexão
4. **Usar `ansible_host` para IPs** - Quando o hostname DNS nao corresponde ao IP de gerenciamento
5. **Evitar duplicação** - Usar `children` para heranca em vez de repetir hosts

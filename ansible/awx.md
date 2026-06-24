# AWX / Ansible Tower

Baseado na experiência real de administração do AWX no Tribunal de Justica da Bahia (TJBA),
automatizando a configuração de servidores RHEL 8/9, deploy de agentes Zabbix 7.4.4,
htop 3.4.1, e integração com Active Directory.

## Sumário

1.  [Arquitetura AWX](#arquitetura-awx)
2.  [Instalação](#instalação)
3.  [RBAC - Organizacoes, Equipes, Usuarios e Permissoes](#rbac)
4.  [Credentials](#credentials)
5.  [Inventories](#inventories)
6.  [Projects](#projects)
7.  [Job Templates](#job-templates)
8.  [Schedules](#schedules)
9.  [Notificações](#notificações)
10. [Workflow Templates](#workflow-templates)
11. [Integração com Ansible Galaxy e Collections](#integração-com-ansible-galaxy-e-collections)
12. [Troubleshooting](#troubleshooting)

---

## Arquitetura AWX

O AWX e o projeto upstream gratuito do Red Hat Ansible Automation Platform (AAP).
Sua arquitetura e composta pelos seguintes componentes principais:

### Control Plane

- **AWX Web** - Interface web (Django REST API + UI em Angular)
- **awx-ee** - Execution Environment padrao (imagem container com Ansible e dependencias)
- **PostgreSQL** - Banco de dados principal (jobs, inventarios, credentials, historico)
- **Redis** - Cache de tarefas e fila de mensagens (task queue)
- **Receptor** - Comunação segura entre o AWX e os nodes remotos (isolated nodes)

### Execution Environments (EE)

Substituem o tradicional virtualenv do Ansible. Cada EE e uma imagem container que contem:

- Versão especifica do Ansible e ansible-core
- Collections e módulos
- Dependencias de sistema (Python, bibliotecas, binarios)
- Variáveis de ambiente e configuração

Exemplo de EE usado no TJBA:

```yaml
# execution_environment.yml
---
version: 3
dependencies:
  galaxy: collections/requirements.yml
  python: requirements.txt
  system: bindep.txt
```

### Fluxo de Execução

1. Usuario dispara um Job Template via UI, API ou schedule
2. AWX cria uma tarefa na fila do Redis
3. O worker (awx-task) consome a tarefa
4. O worker instancia um container do EE configurado
5. Dentro do EE, o `ansible-playbook` executa contra o inventario
6. Resultados sao transmitidos em tempo real via WebSocket
7. Ao finalizar, o resultado completo e persistido no PostgreSQL

### Diagrama da Arquitetura

```mermaid
graph TB
    subgraph "AWX Control Plane"
        A[AWX Web UI] --> B[Django REST API]
        B --> C[PostgreSQL]
        B --> D[Redis]
        E[awx-task Worker] --> D
        E --> C
    end

    subgraph "Execution Environment"
        F[Container EE] --> G[ansible-playbook]
        F --> H[Collections<br/>community.general]
        F --> I[Python Dependencies]
    end

    subgraph "Alvos Gerenciados"
        J[RHEL 8/9 Servers]
        K[Ubuntu Servers]
        L[Windows Servers]
        M[Network Devices]
    end

    E --> F
    F --> J
    F --> K
    F --> L
    F --> M
```

---

## Instalação

### Via Docker Compose (Homelab / Dev)

Procedimento utilizado no homelab do autor:

```bash
# Requisitos: Docker Engine 24+, docker compose plugin
git clone https://github.com/ansible/awx.git -b devel
cd awx/tools/docker-compose

# Gerar SECRET_KEY
python3 -c "import secrets; print(secrets.token_urlsafe(32))"

# Editar inventory com as configuracoes
vim inventory

# Iniciar
docker compose up -d

# Acessar: https://localhost:8043
# Usuario: admin
# Senha: definida em admin_password no inventory
```

Inventory mínimo para Docker Compose:

```ini
[all:vars]
postgres_data_dir=/opt/awx/pgdocker
docker_compose_dir=/opt/awx/awx-docker-compose
awx_image=ghcr.io/ansible/awx:24.6.0
awx_task_image=ghcr.io/ansible/awx:24.6.0
pg_image=postgres:15
admin_user=admin
admin_password=SEGREDO_ADMIN
secret_key=GERAR_SECRET_KEY_32_BYTES
project_data_dir=/opt/awx/projects
```

### Via Kubernetes (K3s)

Procedimento utilizado no cluster K3s do homelab:

```bash
# Usando helm
helm repo add awx-operator https://ansible.github.io/awx-operator/
helm repo update

# Criar namespace
kubectl create namespace awx

# Instalar AWX Operator
helm install awx-operator awx-operator/awx-operator -n awx

# Criar AWX instance
kubectl apply -n awx -f - <<EOF
apiVersion: awx.ansible.com/v1beta1
kind: AWX
metadata:
  name: awx
spec:
  service_type: ClusterIP
  ingress_type: Traefik
  hostname: awx.homelab.local
  admin_user: admin
  admin_password_secret: awx-admin-password
  postgres_storage_class: local-path
  postgres_storage_requirements:
    requests:
      storage: 10Gi
  projects_persistence: true
  projects_storage_class: local-path
  projects_storage_requirements:
    requests:
      storage: 5Gi
EOF
```

---

## RBAC

### Organizacoes

No TJBA, a estrutura de organizacoes segue o modelo:

- **TI/TJBA** - Organização principal contendo todos os ativos
- **TI/Infraestrutura** - Separação lógica para equipe de infra
- **TI/Desenvolvimento** - Equipe de dev com permissoes restritas

### Equipes

- **Linux Admins** - Acesso total a servidores Linux
- **Database Admins** - Acesso apenas a servidores de banco
- **Network Team** - Acesso a equipamentos de rede
- **DevOps** - Acesso a pipelines e automação

### Usuarios

```yaml
# Exemplo de estrutura de usuarios
usuarios:
  - nome: paulo.evaristo
    role: System Administrator
    organização: TI/TJBA
    equipes:
      - Linux Admins
      - DevOps
  - nome: deployservice
    role: Service Account
    organização: TI/Automação
    equipes:
      - DevOps
```

### Permissoes

Os tipos de permissao no AWX:

| Tipo | Descrição |
|------|-----------|
| Admin | Acesso total a organização |
| Execute | Executar Job Templates |
| Read | Visualizar recursos sem modificar |
| Update | Atualizar inventarios/projetos |
| Use | Usar credentials em jobs |
| Adhoc | Executar comandos adhoc |

---

## Credentials

### Credential Types padrao

**Maquina (SSH)**

```yaml
name: Credencial SSH RHEL
type: Machine
inputs:
  username: ansible
  password: ""  # OU usar chave SSH
  ssh_key_data: "<PRIVATE_KEY_SANITIZADA>"
  become_method: sudo
  become_username: root
```

No TJBA, o usuario `ansible` e configurado com chave SSH e acesso sudo NOPASSWD em todos os servidores.

**SCM (Git)**

```yaml
name: Credencial Git Playbooks
type: Source Control
inputs:
  username: deployservice
  password: "<TOKEN_GITLAB_SANITIZADO>"
```

**Cloud (AWS)**

```yaml
name: Credencial AWS TJBA
type: Amazon Web Services
inputs:
  access_key: "<AWS_ACCESS_KEY_SANITIZADO>"
  secret_key: "<AWS_SECRET_KEY_SANITIZADO>"
```

**Ansible Vault**

```yaml
name: Vault TJBA
type: Ansible Vault
inputs:
  vault_password: "<VAULT_PASSWORD_SANITIZADO>"
```

### Exemplo real: Credencial RHSM (custom)

No TJBA, foi criado um **Credential Type custom** para injetar variáveis de ambiente RHSM:

```yaml
kind: CredentialType
name: Red Hat Subscription Manager
inputs:
  fields:
    - id: rhsm_activation_key
      label: RHSM Activation Key
      type: string
      secret: true
    - id: rhsm_org
      label: RHSM Org ID
      type: string
      secret: true
    - id: rhsm_username
      label: RHSM Username
      type: string
    - id: rhsm_password
      label: RHSM Password
      type: string
      secret: true
injectors:
  env:
    RHSM_ACTIVATION_KEY: '{{ rhsm_activation_key }}'
    RHSM_ORG: '{{ rhsm_org }}'
    RHSM_USERNAME: '{{ rhsm_username }}'
    RHSM_PASSWORD: '{{ rhsm_password }}'
```

Utilizado nos playbooks `rhel_register_update.yml` e `playbook_configuracao_tjba.yaml`:
```yaml
rhsm_activation_key: "{{ rhsm_activation_key | default(lookup('env','RHSM_ACTIVATION_KEY'), true) }}"
rhsm_org: "{{ rhsm_org | default(lookup('env','RHSM_ORG'), true) }}"
```

---

## Inventories

### Estáticos

Inventario YAML do TJBA (production):

```yaml
# inventories/production.yml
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
    application_servers:
      hosts:
        app01.tjba.jus.br:
        app02.tjba.jus.br:
  vars:
    ansible_user: ansible
    ansible_become: yes
    ansible_become_method: sudo
    ansible_python_interpreter: /usr/bin/python3
```

### Dinâmicos

Scripts de inventario dinâmico suportados:

- **AWS EC2** - `amazon.aws.aws_ec2` - Descoberta automática de instancias por tag/regiao
- **VMware** - `vmware.vmware_vm_inventory` - Inventario vCenter
- **OpenStack** - `openstack.cloud.inventory` - Descoberta de instancias OpenStack

Exemplo de configuração AWS EC2 no AWX:

```yaml
# Dentro do AWX, plugin de inventario
plugin: amazon.aws.aws_ec2
regions:
  - sa-east-1
filters:
  tag:Environment:
    - production
  instance-state-name:
    - running
hostnames:
  - dns-name
  - private-dns-name
compose:
  ansible_host: private_ip_address
```

### Smart Inventories

Combinam hosts de múltiplos inventarios estáticos e/ou dinâmicos baseado em filtros.

Exemplo: `Smart Inventory "Linux RHEL"` filtra todos os hosts cujo
fato `ansible_os_family` e `RedHat`, independente de qual inventario fonte pertencem.

---

## Projects

Integração com repositorios Git.

No TJBA, o projeto principal e configurado:

```
Name: Playbooks Monitoração
SCM Type: Git
SCM URL: https://gitlab.tjba.jus.br/infra/playbooks-monitoração.git
SCM Branch: main
SCM Credential: Credencial Git Playbooks
SCM Update on Launch: Yes
```

Estrutura do repositorio:

```
playbooks-monitoração/
|-- ansible.cfg
|-- backup_files.yml
|-- check_apache_health.yml
|-- check_database.yml
|-- check_updates.yml
|-- config_vmec2.yml
|-- criar_vmec2.yml
|-- disk_cleanup.yml
|-- playbook_configuracao_tjba.yaml
|-- rhel_register_update.yml
|-- system_updates.yml
|-- test_samba_access.yml
|-- collections/
|   |-- requirements.yml
|-- group_vars/
|   |-- all.yml
|   |-- webservers.yml
|-- inventory/
|   |-- production.yml
|   |-- staging.yml
|-- roles/
|   |-- common/
|       |-- defaults/main.yml
|       |-- handlers/main.yml
|       |-- tasks/main.yml
-- pacotes/
    |-- rhel9/zabbix-agent2-7.4.4-release1.el9.x86_64.rpm
    |-- rhel10/zabbix-agent2-7.4.4-release1.el10.x86_64.rpm
```

---

## Job Templates

### Criação

Exemplo de Job Template real utilizado no TJBA:

```yaml
Name: Configuração Servidor RHEL
Job Type: Run
Inventory: Inventario Produção
Project: Playbooks Monitoração
Playbook: playbook_configuracao_tjba.yaml
Credentials:
  - Credencial SSH RHEL
  - Credencial RHSM
Execution Environment: Default EE (ou EE customizado com community.general)
Limit: ""  # ou host especifico
Options:
  - Privilege Escalation: YES
  - Allow Callback: NO
  - Enable Webhook: NO
  - Show Changes: YES
  - Job Tags: ""  # Opcional para filtrar partes do playbook
  - Skip Tags: ""
```

### Parametros e Surveys

Survey para o playbook de configuração do TJBA:

```yaml
survey:
  - question: "NMTUI concluido? (Configure IP/hostname com nmtui)"
    type: multiplechoice
    variable: nmtui_confirm
    required: yes
    choices:
      - yes
      - no
  - question: "Método de join no domínio"
    type: multiplechoice
    variable: join_method
    required: yes
    default: "SSSD"
    choices:
      - "SSSD"
      - "SSSD_SAMBA"
  - question: "Usuario admin do domínio"
    type: text
    variable: domain_admin_user
    required: yes
  - question: "Senha do admin do domínio"
    type: password
    variable: domain_admin_password
    required: yes
```

---

## Schedules

Execucoes agendadas no TJBA:

| Nome | Playbook | Cron | Descrição |
|------|----------|------|-----------|
| Health Check Diario | `check_apache_health.yml` | `0 6 * * *` | Verifica serviços toda manha |
| Limpeza semanal | `disk_cleanup.yml` | `0 22 * * 0` | Limpeza de disco aos domingos |
| Backup noturno | `backup_files.yml` | `0 2 * * *` | Backup de arquivos críticos |
| Verificação atualizações | `check_updates.yml` | `0 7 * * 1` | Lista atualizações pendentes |

---

## Notificações

### Slack

```yaml
name: Slack Infra
type: Slack
host: hooks.slack.com
token: TXXXXX/BXXXXX/XXXXXXXXXX
default_notification_template:
  body: |
    Playbook {{ job.playbook }} executado em {{ job.finished }}
    Status: {{ job.status }}
```

### Email

```yaml
name: Email Equipe Linux
type: Email
host: smtp.tjba.jus.br
port: 587
username: ansible@tjba.jus.br
password: "<PASSWORD_SANITIZADA>"
use_tls: yes
recipients:
  - equipe-linux@tjba.jus.br
```

### Webhook

Integração com Zabbix via webhook para acionar alertas em caso de falha de playbook.

---

## Workflow Templates

Exemplo de workflow de provisionamento completo de servidor:

```
Workflow: "Provisionar Novo Servidor RHEL"
  1. [Node] Criar VM EC2
     Job Template: criar_vmec2.yml
     Sempre executar: YES
  2. [Node] Configurar Sistema
     Job Template: playbook_configuracao_tjba.yaml
     Configuração: toda parte de configuração (rede -> RHSM -> pacotes -> Zabbix -> AD)
     Sempre executar: YES
     Condição: Node anterior bem-sucedido
  3. [Node] Backup pos-config
     Job Template: backup_files.yml
     Condição: Node anterior bem-sucedido
  4. [Node] Notificar equipe
     Job Template: Notificação Slack
     Condição: Qualquer resultado
```

Outro workflow comum:

```
Workflow: "Manutenção Mensal"
  1. [Node] Verificar atualizações
     Job Template: check_updates.yml
  2. [Node - Aprovação] Aplicar atualizações
     Job Template: system_updates.yml
     Approval Node: aprovação manual
  3. [Node - Always] Limpeza pos-atualização
     Job Template: disk_cleanup.yml
```

---

## Integração com Ansible Galaxy e Collections

No AWX, as collections podem ser instaladas dentro do Execution Environment
ou via `requirements.yml` no projeto.

Requirements usado no TJBA:

```yaml
# collections/requirements.yml
---
collections:
  - name: community.general
  - name: amazon.aws
  - name: ansible.posix
```

Exemplo de EE com collections customizadas:

```yaml
# Containerfile ou definição do EE
---
version: 3
images:
  base_image: quay.io/ansible/ansible-runner:stable-2.16-latest
dependencies:
  galaxy: |
    ---
    collections:
      - name: community.general
      - name: amazon.aws
      - name: ansible.posix
      - name: community.zabbix
  python: |
    requests
    netaddr
    pywinrm
  system:
    - git-core [platform:rpm]
    - sshpass [platform:rpm]
    - python3-pip [platform:rpm]
options:
  package_manager_path: /usr/bin/microdnf
```

---

## Troubleshooting

### Jobs travados (stuck)

Sintomas: Job aparece como "Running" por horas sem progresso.

Soluções:

```bash
# 1. Verificar workers ativos
awx-manage list_workers

# 2. Resetar job travado via shell do container AWX
docker exec -it awx_task bash
awx-manage task_manager
awx-manage run_task_manager

# 3. Verificar fila no Redis
redis-cli -h awx-redis -p 6379 keys "*awx*"
redis-cli -h awx-redis -p 6379 llen awx_jobs

# 4. Forcar cancelamento de job (caso extremo)
awx-manage cancel_job <job_id>
```

### Workers offline

Sintomas: Nenhum worker disponivel, jobs enfileiram mas nao executam.

```bash
# Verificar pods (K3s)
kubectl get pods -n awx | grep task
kubectl logs -n awx -l app.kubernetes.io/component=awx-task

# Verificar containers (Docker compose)
docker compose -f /opt/awx/awx-docker-compose/inventory ps
docker compose -f /opt/awx/awx-docker-compose/inventory logs awx-task

# Causas comuns
# - EE muito grande (excedendo memória do node)
# - Espaco em disco no nodo de execução
# - Problema de DNS resolvendo o AWX server
```

### DB Connection

Sintomas: Erro `could not connect to server: Connection refused` ao acessar AWX.

```bash
# Verificar PostgreSQL
docker exec -it awx-postgres pg_isready -U awx

# Verificar logs do banco
docker logs awx-postgres --tail 50

# Aumentar max_connections se necessario
# Editar postgresql.conf
max_connections = 200  # default 100

# Apos o AWX 22+, o container de banco usa volume persistente
# Verificar espaco em disco do volume
df -h /opt/awx/pgdocker
```

### Execution Environment lento

Sintomas: Jobs demoram muito para iniciar.

```bash
# Verificar tamanho da imagem EE
docker images | grep awx-ee

# Se muito grande, otimizar o EE
# Usar ansible-builder para construir EE customizado
ansible-builder build -f execution_environment.yml -t awx-ee-custom:latest

# Ajustar recursos do worker
# No K3s: resource limits no deployment
kubectl set resources deployment/awx-task -n awx \
  --limits=cpu=2,memory=2Gi \
  --requests=cpu=500m,memory=512Mi
```

### Problemas especificos do TJBA

1. **Jobs com `no_log: true` demorando**: Playbooks com `no_log: true` (como registro RHSM) impossibilitam debug. Solução: testar em staging sem `no_log`.

2. **Host key checking**: Resolvido com `host_key_checking = False` no ansible.cfg, pois servidores sao recriados frequentemente.

3. **Permission denied (publickey)**: Verificar se a chave SSH do usuario `ansible` esta no authorized_keys do servidor alvo. Usar `ansible_user` correto por grupo.

4. **Falha de conexão com o Zabbix NOC**: O `zabbix_agentd.conf` aponta para `noc.tjba.jus.br`. Jobs travam se a resolução de DNS do NOC falhar. Usar IP direto como fallback.

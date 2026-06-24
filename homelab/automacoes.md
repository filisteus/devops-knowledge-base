# Automacoes do Homelab

Automacoes utilizadas no ambiente de laboratorio domestico do autor (Paulo Evaristo),
abrangendo gerenciamento de servidores, backups, monitoramento e pipelines CI/CD.

## Sumário

1. [Ansible para Gerenciamento de Servidores](#ansible-para-gerenciamento-de-servidores)
2. [Cron Jobs e Scripts](#cron-jobs-e-scripts)
3. [Backups Automatizados](#backups-automatizados)
4. [Monitoramento Proativo](#monitoramento-proativo)
5. [CI/CD Pipelines](#cicd-pipelines)
6. [Deploy Automatizado de Aplicações](#deploy-automatizado-de-aplicações)

---

## Ansible para Gerenciamento de Servidores

### Inventario do Homelab

```yaml
# inventory/homelab.yml
---
all:
  children:
    k3s_nodes:
      hosts:
        node-01.homelab.local:
        node-02.homelab.local:
        node-03.homelab.local:
      vars:
        ansible_user: ansible
        role: k3s

    infra_servers:
      hosts:
        infra-01.homelab.local:
        infra-02.homelab.local:
      vars:
        ansible_user: ansible
        role: infra

    openstack_nodes:
      hosts:
        cloud-01.homelab.local:
      vars:
        ansible_user: ansible
        role: openstack
```

### Playbook de bootstrap

```yaml
# bootstrap.yml
---
- name: Bootstrap inicial de servidores homelab
  hosts: all
  become: yes
  gather_facts: no

  tasks:
    - name: Aguardar SSH estar disponivel
      ansible.builtin.wait_for:
        port: 22
        host: "{{ ansible_host }}"
        delay: 5
        timeout: 120

    - name: Coletar facts
      ansible.builtin.setup:

    - name: Criar usuario ansible
      ansible.builtin.user:
        name: ansible
        shell: /bin/bash
        groups: sudo
        append: yes
        create_home: yes

    - name: Configurar chave SSH do ansible
      ansible.builtin.authorized_key:
        user: ansible
        state: present
        key: "{{ lookup('file', '~/.ssh/id_rsa.pub') }}"

    - name: Configurar sudo NOPASSWD para ansible
      ansible.builtin.copy:
        dest: /etc/sudoers.d/ansible
        content: "ansible ALL=(ALL) NOPASSWD:ALL\n"
        mode: '0440'
        validate: /usr/sbin/visudo -cf %s
```

### Playbook de configuração padrao

```yaml
# configure.yml
---
- name: Configuração padrao de servidores homelab
  hosts: all
  become: yes
  gather_facts: yes

  vars:
    timezone: America/Bahia
    dns_servers:
      - 10.0.0.53  # Pi-hole local
      - 8.8.8.8
    ntp_servers:
      - a.ntp.br
      - b.ntp.br

  tasks:
    - name: Configurar timezone
      ansible.builtin.timezone:
        name: "{{ timezone }}"

    - name: Instalar pacotes essenciais
      ansible.builtin.package:
        name:
          - curl
          - wget
          - git
          - vim
          - htop
          - net-tools
          - tmux
          - tree
          - jq
          - unzip
          - fail2ban
        state: present

    - name: Configurar fail2ban
      ansible.builtin.copy:
        dest: /etc/fail2ban/jail.local
        content: |
          [DEFAULT]
          bantime = 3600
          findtime = 600
          maxretry = 5
          [sshd]
          enabled = true
      notify: restart fail2ban

    - name: Garantir que fail2ban esta rodando
      ansible.builtin.systemd:
        name: fail2ban
        state: started
        enabled: yes

  handlers:
    - name: restart fail2ban
      ansible.builtin.systemd:
        name: fail2ban
        state: restarted
```

---

## Cron Jobs e Scripts

### Script de limpeza de disco

```bash
#!/bin/bash
# /usr/local/bin/disk-cleanup.sh
# Limpeza automática de disco - executado semanalmente

LOG_FILE="/var/log/disk-cleanup.log"

echo "[$(date)] Iniciando limpeza de disco..." >> "$LOG_FILE"

# Remover logs do journalctl com mais de 7 dias
journalctl --vacuum-time=7d >> "$LOG_FILE" 2>&1

# Limpar cache do apt
apt-get clean -y >> "$LOG_FILE" 2>&1
apt-get autoremove -y >> "$LOG_FILE" 2>&1

# Remover arquivos temporarios com mais de 14 dias
find /tmp -type f -atime +14 -delete 2>/dev/null
find /var/tmp -type f -atime +14 -delete 2>/dev/null

# Remover imagens Docker nao utilizadas
docker system prune -af --volumes >> "$LOG_FILE" 2>&1

echo "[$(date)] Limpeza concluida." >> "$LOG_FILE"
```

### Cron jobs configurados

```bash
# /etc/cron.d/homelab-maintenance

# Limpeza de disco - todo domingo as 22h
0 22 * * 0 root /usr/local/bin/disk-cleanup.sh

# Backup dos playbooks Ansible - diario as 2h
0 2 * * * root /usr/local/bin/backup-playbooks.sh

# Backup do GitLab - diario as 3h
0 3 * * * root /usr/local/bin/backup-gitlab.sh

# Verificação de atualizações de seguranca - segunda as 7h
0 7 * * 1 root /usr/local/bin/check-security-updates.sh

# Health check dos serviços - a cada 5 minutos
*/5 * * * * root /usr/local/bin/healthcheck.sh
```

### Script de health check dos serviços

```bash
#!/bin/bash
# /usr/local/bin/healthcheck.sh
# Verifica serviços críticos e notifica se necessario

SERVICES=("sshd" "docker" "k3s" "chronyd")
WEBHOOK="https://hooks.slack.com/services/HOMELAB/WEBHOOK/SANITIZADO"

for svc in "${SERVICES[@]}"; do
    if ! systemctl is-active --quiet "$svc"; then
        MESSAGE="ALERTA: Serviço $svc parado em $(hostname)!"
        echo "$MESSAGE"
        curl -s -X POST -H 'Content-type: application/json' \
            --data "{\"text\":\"$MESSAGE\"}" "$WEBHOOK"
    fi
done
```

---

## Backups Automatizados

### Backup dos playbooks Ansible

```bash
#!/bin/bash
# /usr/local/bin/backup-playbooks.sh
# Backup do repositorio de playbooks e configuração Ansible

BACKUP_DIR="/srv/backup/ansible-playbooks"
DATE=$(date +%Y%m%d_%H%M%S)
RETENTION_DAYS=30

mkdir -p "$BACKUP_DIR"

# Backup do repositorio principal
tar -czf "$BACKUP_DIR/playbooks-$DATE.tar.gz" \
    -C /home/paulo playbooks-monitoração

# Backup do ansible.cfg e collections
tar -czf "$BACKUP_DIR/ansible-config-$DATE.tar.gz" \
    /etc/ansible/ansible.cfg 2>/dev/null || true

# Remover backups antigos
find "$BACKUP_DIR" -name "*.tar.gz" -mtime +$RETENTION_DAYS -delete

# Log
echo "[$DATE] Backup concluido: playbooks-$DATE.tar.gz" >> /var/log/backup-playbooks.log
```

### Backup do GitLab

```bash
#!/bin/bash
# /usr/local/bin/backup-gitlab.sh

BACKUP_DIR="/srv/backup/gitlab"
DATE=$(date +%Y%m%d_%H%M%S)
RETENTION_DAYS=14

mkdir -p "$BACKUP_DIR"

# Backup GitLab via ferramenta nativa
docker exec gitlab gitlab-backup create

# Copiar backup para diretorio local
cp /srv/gitlab/data/backups/*.tar "$BACKUP_DIR/"

# Compactar
cd "$BACKUP_DIR" && tar -czf "gitlab-backup-$DATE.tar.gz" *.tar
rm -f *.tar

# Remover backups antigos
find "$BACKUP_DIR" -name "*.tar.gz" -mtime +$RETENTION_DAYS -delete

echo "[$DATE] Backup GitLab concluido" >> /var/log/backup-gitlab.log
```

### Backup dos bancos Zabbix

```bash
#!/bin/bash
# /usr/local/bin/backup-zabbix-db.sh

BACKUP_DIR="/srv/backup/zabbix"
DATE=$(date +%Y%m%d)

mkdir -p "$BACKUP_DIR"

# Backup do banco PostgreSQL do Zabbix
docker exec zabbix-db pg_dump -U zabbix zabbix | gzip > "$BACKUP_DIR/zabbix-db-$DATE.sql.gz"

# Remover backups com mais de 7 dias
find "$BACKUP_DIR" -name "*.sql.gz" -mtime +7 -delete
```

---

## Monitoramento Proativo

### Zabbix auto-registration

Script de auto-registro executado via cron em cada servidor:

```bash
#!/bin/bash
# /usr/local/bin/zabbix-register.sh

ZABBIX_SERVER="zabbix.homelab.local"
HOSTNAME=$(hostname -f)
IP=$(hostname -I | awk '{print $1}')

# Verificar se ja esta registrado no Zabbix
curl -s -o /dev/null -w "%{http_code}" \
    "http://$ZABBIX_SERVER/api_jsonrpc.php" \
    -H "Content-Type: application/json-rpc" \
    -d "{
        \"jsonrpc\": \"2.0\",
        \"method\": \"host.get\",
        \"params\": {
            \"filter\": {
                \"host\": [\"$HOSTNAME\"]
            }
        },
        \"auth\": \"TOKEN_AUTH_SANITIZADO\",
        \"id\": 1
    }"
```

### Alertas configurados no Zabbix

| Nome | Gatilho | Acao |
|------|---------|------|
| CPU > 90% | `avg(/Linux by Zabbix agent/system.cpu.util,5m) > 90` | Notificar Slack |
| Disco > 85% | `last(/Linux by Zabbix agent/vfs.fs.size[pfree]) < 15` | Executar cleanup via webhook AWX |
| Memória < 10% free | `last(/Linux by Zabbix agent/vm.memory.size[available]) < 10` | Notificar Slack |
| Serviço parado | `last(/Linux by Zabbix agent/systemd.unit.info[UNIT]) <> 0` | Notificar Slack + tentar restart |
| Swap > 50% | `last(/Linux by Zabbix agent/system.swap.size[pfree]) < 50` | Alerta amarelo |

### Webhook Zabbix -> AWX

Quando o Zabbix detecta disco crítico, chama o webhook do AWX
para executar o playbook `disk_cleanup.yml` automaticamente:

```bash
#!/bin/bash
# /usr/lib/zabbix/alertscripts/awx-disk-cleanup.sh
# Executado pelo Zabbix quando disco > 85%

AWX_URL="https://awx.homelab.local/api/v2/job_templates/5/launch/"
AWX_TOKEN="TOKEN_AWX_SANITIZADO"
HOST=$1

curl -s -X POST "$AWX_URL" \
    -H "Authorization: Bearer $AWX_TOKEN" \
    -H "Content-Type: application/json" \
    -d "{
        \"inventory\": 1,
        \"limit\": \"$HOST\"
    }"
```

---

## CI/CD Pipelines

### Pipeline de validação de playbooks

```yaml
# .gitlab-ci.yml
stages:
  - lint
  - syntax
  - test
  - deploy

variables:
  ANSIBLE_HOST_KEY_CHECKING: "false"
  ANSIBLE_FORCE_COLOR: "true"

before_script:
  - apt-get update && apt-get install -y ansible-lint ansible
  - ansible-galaxy collection install -r collections/requirements.yml

lint:
  stage: lint
  script:
    - ansible-lint *.yml
    - ansible-lint roles/*/tasks/*.yml
  only:
    - merge_requests
    - main

syntax-check:
  stage: syntax
  script:
    - ansible-playbook --syntax-check -i inventory/staging.yml *.yml
  only:
    - main

test-staging:
  stage: test
  script:
    - ansible-playbook -i inventory/staging.yml check_apache_health.yml --check
    - ansible-playbook -i inventory/staging.yml disk_cleanup.yml --check
  environment:
    name: staging
  only:
    - main
  when: manual

deploy-production:
  stage: deploy
  script:
    - ansible-playbook -i inventory/production.yml backup_files.yml
  environment:
    name: production
  only:
    - tags
  when: manual
```

### Pipeline de deploy WordPress

```yaml
# .gitlab-ci.yml (WordPress)
stages:
  - build
  - deploy
  - verify

variables:
  CI_REGISTRY: registry.homelab.local
  CI_REGISTRY_USER: gitlab-ci-token
  CI_REGISTRY_PASSWORD: "${CI_JOB_TOKEN}"

build:
  stage: build
  script:
    - docker build -t $CI_REGISTRY/wordpress:$CI_COMMIT_SHORT_SHA .
    - docker push $CI_REGISTRY/wordpress:$CI_COMMIT_SHORT_SHA
  only:
    - main

deploy:
  stage: deploy
  script:
    - ansible-playbook deploy-wordpress.yml \
        -e "image_tag=$CI_COMMIT_SHORT_SHA"
  environment:
    name: wordpress
    url: https://blog.homelab.local
  only:
    - main

verify:
  stage: verify
  script:
    - curl -f https://blog.homelab.local/wp-json/
    - ansible -i inventory/homelab.yml webservers -m uri \
        -a "url=https://blog.homelab.local return_content=yes"
  only:
    - main
```

---

## Deploy Automatizado de Aplicações

### Deploy WordPress com Docker

Playbook inspirado no `playbook_wordpress_docker_gitlab.yml` do TJBA:

```yaml
# deploy-wordpress.yml
---
- name: Deploy WordPress com Docker
  hosts: webservers
  become: yes
  gather_facts: yes

  vars:
    wp_domain: blog.homelab.local
    wp_db_name: wordpress
    wp_db_user: wordpress
    wp_db_password: "{{ vault_wp_db_password }}"
    image_tag: "{{ image_tag | default('latest') }}"
    registry_url: "registry.homelab.local"

  tasks:
    - name: Garantir que diretorios existem
      ansible.builtin.file:
        path: "{{ item }}"
        state: directory
        mode: '0755'
      loop:
        - /opt/wordpress
        - /opt/wordpress/html

    - name: Deploy WordPress com Docker Compose
      ansible.builtin.template:
        src: docker-compose.wordpress.j2
        dest: /opt/wordpress/docker-compose.yml
        mode: '0644'

    - name: Executar Docker Compose
      ansible.builtin.shell: |
        cd /opt/wordpress && docker compose up -d
      args:
        creates: /opt/wordpress/.deployed

    - name: Marcar como deploy realizado
      ansible.builtin.file:
        path: /opt/wordpress/.deployed
        state: touch
        mode: '0644'

    - name: Aguardar WordPress ficar saudavel
      ansible.builtin.uri:
        url: "https://{{ wp_domain }}/wp-json/"
        return_content: yes
      register: wp_health
      retries: 10
      delay: 5
      until: wp_health.status == 200
```

### Pipeline de deploy de infraestrutura completa

Workflow AWX para provisionamento de novo servidor no homelab:

```
Workflow: "Provisionar Servidor Homelab"
  1. [Node] Bootstrap inicial
     Job: bootstrap.yml
     Hosts: <novo_servidor>
  2. [Node] Configuração padrao
     Job: configure.yml
     Hosts: <novo_servidor>
  3. [Node] Instalar Zabbix Agent
     Job: install-zabbix-agent.yml
     Hosts: <novo_servidor>
  4. [Node] Verificar registro no Zabbix
     Job: check-zabbix-registration.yml
     Hosts: localhost
  5. [Node] Notificar conclusao
     Job: notify-slack.yml
```

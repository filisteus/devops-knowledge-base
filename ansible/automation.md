# Automação com Ansible

Pipeline completo de automação: configuração, deploy e monitoramento.
Baseado na experiência real no TJBA e integracoes com GitLab CI/CD, Zabbix e Grafana.

## Sumário

1. [Pipeline de Automação Completa](#pipeline-de-automação-completa)
2. [Integração com GitLab CI/CD](#integração-com-gitlab-cicd)
3. [Ansible Vault para Secrets](#ansible-vault-para-secrets)
4. [Ansible Galaxy e Collections](#ansible-galaxy-e-collections)
5. [Execution Environments (EE)](#execution-environments-ee)
6. [Ansible Automation Platform (AAP)](#ansible-automation-platform-aap)
7. [Automação de Rede](#automação-de-rede)
8. [Integração com Monitoramento](#integração-com-monitoramento)
9. [Diagrama do Fluxo de Automação](#diagrama-do-fluxo-de-automação)

---

## Pipeline de Automação Completa

### Fluxo: Configuração -> Deploy -> Monitoramento

O pipeline completo de automação segue tres etapas principais:

1. **Configuração**: Playbook `playbook_configuracao_tjba.yaml` configura o servidor do zero
2. **Deploy**: Aplicações e serviços sao implantados apos configuração basica
3. **Monitoramento**: Agentes Zabbix sao instalados e configurados durante a configuração

### Exemplo real: Provisionamento de servidor RHEL

```mermaid
graph LR
    A[AWX dispara Job] --> B[Parte 1: Rede/Hosts]
    B --> C[Parte 2: RHSM + Pacotes]
    C --> D[Parte 2: htop via source]
    D --> E[Parte 2: Zabbix Agent 7.4.4]
    E --> F[Parte 2: Deep Security Agent]
    F --> G[Parte 3: Join AD + Sudo]
    G --> H[Zabbix confirma recebimento]
    H --> I[Grafana exibe métricas]
```

### Pipeline no GitLab CI/CD

```yaml
# .gitlab-ci.yml
stages:
  - validate
  - deploy
  - verify

validate-playbooks:
  stage: validate
  script:
    - ansible-lint playbook_configuracao_tjba.yaml
    - ansible-playbook --syntax-check playbook_configuracao_tjba.yaml
  only:
    - merge_requests
    - main

deploy-staging:
  stage: deploy
  script:
    - ansible-playbook -i inventory/staging.yml playbook_configuracao_tjba.yaml --check
    - ansible-playbook -i inventory/staging.yml playbook_configuracao_tjba.yaml
  environment:
    name: staging
  only:
    - main
  except:
    - tags

deploy-production:
  stage: deploy
  script:
    - ansible-playbook -i inventory/production.yml playbook_configuracao_tjba.yaml
  environment:
    name: production
  only:
    - tags
  when: manual

verify-deployment:
  stage: verify
  script:
    - ansible -i inventory/production.yml webservers -m ping
    - ansible -i inventory/production.yml webservers -m shell -a "systemctl status httpd"
  only:
    - tags
```

---

## Integração com GitLab CI/CD

### Runner configurado com Ansible

```toml
# config.toml (trecho)
[[runners]]
  name = "ansible-runner"
  url = "https://gitlab.tjba.jus.br/"
  token = "RUNNER_TOKEN"
  executor = "docker"
  [runners.custom_build_dir]
  [runners.docker]
    image = "registry.tjba.jus.br/ansible-ee:latest"
    privileged = true
    volumes = ["/cache", "/opt/ansible/keys:/keys:ro"]
```

### Variáveis de CI protegidas

No GitLab, as seguintes variáveis sao configuradas como protected:

- `RHSM_ACTIVATION_KEY` - Chave de ativação RHSM
- `RHSM_ORG` - ID da organização RHSM
- `AWS_ACCESS_KEY` - Chave de acesso AWS
- `AWS_SECRET_KEY` - Chave secreta AWS
- `ANSIBLE_VAULT_PASSWORD` - Senha do Ansible Vault

### Pipeline de deploy WordPress (real)

Baseado no playbook `playbook_wordpress_docker_gitlab.yml`:

```yaml
stages:
  - build
  - deploy
  - healthcheck

build-image:
  stage: build
  script:
    - docker build -t wordpress:$CI_COMMIT_SHORT_SHA .
    - docker tag wordpress:$CI_COMMIT_SHORT_SHA registry.tjba.jus.br/wordpress:latest
    - docker push registry.tjba.jus.br/wordpress:latest

deploy-wordpress:
  stage: deploy
  script:
    - ansible-playbook playbook_wordpress_docker_gitlab.yml
  environment:
    name: wordpress
    url: https://blog.tjba.jus.br

healthcheck:
  stage: healthcheck
  script:
    - curl -f https://blog.tjba.jus.br/wp-json/
```

---

## Ansible Vault para Secrets

### Criando um vault

```bash
# Criptografar string única
ansible-vault encrypt_string 'senha_segura' --name 'db_password'

# Criptografar arquivo inteiro
ansible-vault encrypt group_vars/all.yml

# Editar arquivo criptografado
ansible-vault edit group_vars/all.yml

# Visualizar
ansible-vault view group_vars/all.yml
```

### Estrutura de vault no TJBA

```
group_vars/
|-- all.yml                    # Variáveis nao sensiveis (thresholds, paths)
|-- vault.yml                  # Variáveis sensiveis criptografadas
```

**vault.yml** (criptografado):
```yaml
---
vault_rhsm_activation_key: "chave_aqui"
vault_rhsm_org: "org_id_aqui"
vault_db_password: "senha_banco_aqui"
vault_slack_webhook: "https://hooks.slack.com/services/T.../B.../..."
```

### Usando no playbook

```yaml
---
- name: Configurar servidor
  hosts: all
  vars_files:
    - group_vars/vault.yml

  tasks:
    - name: Usar senha do banco
      ansible.builtin.set_fact:
        db_connection_string: "postgresql://user:{{ vault_db_password }}@localhost:5432/db"
      no_log: true
```

### Integração com AWX

No AWX, o vault password pode ser armazenado como uma Credential do tipo
"Ansible Vault" e associada ao Job Template. Assim, nao e necessario
ter o arquivo de senha do vault em lugar nenhum.

### Usando lookup no playbook (alternativa)

```yaml
rhsm_activation_key: "{{ rhsm_activation_key | default(lookup('env','RHSM_ACTIVATION_KEY'), true) }}"
rhsm_password: "{{ rhsm_password | default(lookup('env','RHSM_PASSWORD'), true) }}"
```

Essa abordagem permite que o AWX injete as variáveis via environment do
Execution Environment, sem precisar de vault.

---

## Ansible Galaxy e Collections

### requirements.yml do TJBA

```yaml
---
collections:
  - name: community.general
  - name: amazon.aws
  - name: ansible.posix
  - name: community.zabbix
```

### Instalação

```bash
# Instalar collections do requirements.yml
ansible-galaxy collection install -r collections/requirements.yml

# Instalar collection especifica
ansible-galaxy collection install community.general

# Listar collections instaladas
ansible-galaxy collection list

# Instalar role do Galaxy
ansible-galaxy role install geerlingguy.apache
```

### Principais collections usadas

| Collection | Uso |
|------------|-----|
| `community.general` | `redhat_subscription`, módulo geral |
| `amazon.aws` | EC2 instance, VPC, S3 |
| `ansible.posix` | SELinux, mount, ACLs |
| `community.zabbix` | Integração com Zabbix API |
| `community.postgresql` | Gerenciamento PostgreSQL |

---

## Execution Environments (EE)

### Conceito

Execution Environments substituem os tradicionais virtualenvs do Ansible.
EEs sao imagens container que contem tudo necessario para executar playbooks:

- ansible-core e colecoes
- Python e dependencias de sistema
- Binarios e ferramentas (git, sshpass, etc.)

### Definindo um EE customizado

```yaml
# execution-environment.yml
---
version: 3

images:
  base_image: quay.io/ansible/ansible-runner:stable-2.16-latest

dependencies:
  galaxy: collections/requirements.yml
  python: |
    requests
    netaddr
    pywinrm
  system: |
    git-core [platform:rpm]
    sshpass [platform:rpm]
    python3-pip [platform:rpm]
    openssh-clients [platform:rpm]

options:
  package_manager_path: /usr/bin/microdnf
```

### Construindo e publicando

```bash
# Construir com ansible-builder
ansible-builder build -f execution-environment.yml -t ansible-ee-tjba:latest

# Publicar no registry
docker tag ansible-ee-tjba:latest registry.tjba.jus.br/ansible-ee:latest
docker push registry.tjba.jus.br/ansible-ee:latest
```

### Usando no AWX

No AWX, o EE e configurado no nível do Job Template ou no default da
organização. Basta apontar para a imagem no container registry.

---

## Ansible Automation Platform (AAP)

### Diferencas entre AWX e AAP

| Característica | AWX (upstream) | AAP (Red Hat) |
|---------------|----------------|---------------|
| Licenca | MIT Open Source | Red Hat Subscription |
| Suporte | Comunidade | Red Hat oficial |
| Suporte a EEs | Sim | Sim (nativo) |
| Analytics | Nao | Automation Analytics |
| Suporte a FIPS | Parcial | Completo |
| Lifecycle | Rolling releases | Enterprise (EUS) |

### Por que usar AWX no TJBA?

1. **Custo zero** - Sem necessidade de licenca Red Hat adicional
2. **Mesma base** - AAP e derivado do AWX, mesma API e funcionalidades core
3. **Atualizações frequentes** - AWX recebe features primeiro
4. **Comunidade ativa** - Issues resolvidas rapidamente

### Quando migrar para AAP?

1. Necessidade de suporte oficial Red Hat
2. Compliance FIPS obrigatorio
3. Automation Analytics para auditoria
4. Contratos enterprise com Red Hat

---

## Automação de Rede

### Conexão com dispositivos de rede

```yaml
---
- name: Configurar switches Cisco
  hosts: network_switches
  gather_facts: no
  connection: network_cli

  vars:
    ansible_network_os: ios
    ansible_user: admin
    ansible_password: "{{ vault_network_password }}"

  tasks:
    - name: Configurar VLAN
      cisco.ios.ios_vlans:
        config:
          - name: VLAN_SERVERS
            vlan_id: 100
            state: active

    - name: Configurar interface de acesso
      cisco.ios.ios_l2_interfaces:
        config:
          - name: GigabitEthernet0/1
            mode: access
            access:
              vlan: 100
```

### Automação de firewall

```yaml
---
- name: Configurar regras de firewall Fortinet
  hosts: fortigate
  connection: httpapi
  gather_facts: no

  vars:
    ansible_network_os: fortinet.fortios.fortios
    ansible_httpapi_use_ssl: yes
    ansible_httpapi_validate_certs: no

  tasks:
    - name: Criar regra de firewall
      fortinet.fortios.fortios_firewall_policy:
        state: present
        firewall_policy:
          policyid: 100
          name: "Acesso HTTP Servidores Web"
          srcintf: "port1"
          dstintf: "port2"
          srcaddr:
            - name: "rede_interna"
          dstaddr:
            - name: "servidores_web"
          service:
            - name: "HTTP"
            - name: "HTTPS"
          action: accept
          schedule: "always"
```

---

## Integração com Monitoramento

### Zabbix

A configuração do Zabbix Agent e feita automaticamente pelo playbook de configuração:

```yaml
- name: Configurar zabbix_agentd.conf
  ansible.builtin.blockinfile:
    path: /usr/local/etc/zabbix_agentd.conf
    state: present
    create: yes
    marker: "# {mark} ANSIBLE MANAGED BLOCK - ZABBIX"
    block: |
      Server=noc.tjba.jus.br
      ServerActive=noc.tjba.jus.br
      Hostname={{ ansible_fqdn }}
      LogFile=/var/log/zabbix/zabbix_agentd.log
```

### Registro automático no Zabbix

Usando a collection `community.zabbix`:

```yaml
- name: Registrar host no Zabbix
  community.zabbix.zabbix_host:
    server_url: "https://zabbix.tjba.jus.br"
    login_user: "{{ vault_zabbix_user }}"
    login_password: "{{ vault_zabbix_password }}"
    host_name: "{{ ansible_fqdn }}"
    visible_name: "{{ inventory_hostname }}"
    host_groups:
      - "Linux Servers"
      - "{{ group_names[0] }}"
    link_templates:
      - "Template OS Linux by Zabbix agent"
    status: enabled
    interfaces:
      - type: 1  # Zabbix agent
        main: 1
        useip: 1
        ip: "{{ ansible_default_ipv4.address }}"
        dns: ""
        port: 10050
    state: present
  delegate_to: localhost
```

### Grafana

Configuração de datasource e dashboards via Ansible:

```yaml
- name: Configurar datasource Zabbix no Grafana
  community.grafana.grafana_datasource:
    name: "Zabbix-TJBA"
    ds_type: "alexanderzobnin-zabbix-datasource"
    url: "https://zabbix.tjba.jus.br/api_jsonrpc.php"
    user: "{{ vault_grafana_user }}"
    password: "{{ vault_grafana_password }}"
    org_id: 1
    grafana_url: "https://grafana.tjba.jus.br"
    grafana_user: "admin"
    grafana_password: "{{ vault_grafana_admin_password }}"
    state: present
```

---

## Diagrama do Fluxo de Automação

```mermaid
graph TB
    subgraph "GitLab CI/CD"
        A[Commit/Push] --> B[.gitlab-ci.yml]
        B --> C[Validate Playbooks]
        C --> D[Deploy Staging]
        D --> E[Deploy Production]
    end

    subgraph "AWX / Ansible Tower"
        F[Job Template] --> G[Workflow Template]
        G --> H[Execution Environment]
        H --> I[ansible-playbook]
    end

    subgraph "Infraestrutura Alvo"
        J[RHEL 8/9 Servers]
        K[Ubuntu Servers]
        L[EC2 Instances]
        M[Rede - Switches/Firewalls]
    end

    subgraph "Monitoramento"
        N[Zabbix 7.4.4]
        O[Grafana 11.4]
        P[Prometheus]
    end

    E --> F
    I --> J
    I --> K
    I --> L
    I --> M
    J --> N
    K --> N
    L --> N
    N --> O
    O --> P

    subgraph "Secrets Management"
        Q[Ansible Vault]
        R[AWX Credentials]
        S[GitLab CI Variables]
    end

    Q -.- I
    R -.- F
    S -.- B
```

### Legenda do fluxo

1. Desenvolvedor faz commit no GitLab
2. GitLab CI valida sintaxe dos playbooks (ansible-lint)
3. CI executa deploy em staging automaticamente
4. Deploy em production e manual (aprovação via GitLab)
5. AWX/Tower executa os playbooks com Execution Environment
6. Playbooks configuram servidores, instalam agentes Zabbix
7. Zabbix detecta novos hosts e comeca a coletar métricas
8. Grafana exibe dashboards com dados do Zabbix e Prometheus
9. Secrets sao gerenciados por Vault + Credentials do AWX

### Automação de remediação

Quando o Zabbix detecta um problema (ex: disco > 90%), pode disparar um
webhook que executa um Job Template no AWX:

```yaml
# Zabbix Action -> Webhook -> AWX
# Payload enviado pelo Zabbix:
{
  "host": "web01.tjba.jus.br",
  "problem": "Disk space is critical (>90%)",
  "severity": "high",
  "trigger_id": "12345"
}

# AWX Job Template recebe o webhook
# e executa disk_cleanup.yml para o host problematico
```

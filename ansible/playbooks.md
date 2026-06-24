# Playbooks Ansible

Baseado nos playbooks reais do repositorio `/home/paulo/playbooks-monitoração/`,
utilizados no ambiente de produção do TJBA e no homelab do autor.

## Sumário

1. [Estrutura e Boas Práticas](#estrutura-e-boas-práticas)
2. [Playbooks de Monitoração](#playbooks-de-monitoração)
3. [Playbooks de Backup](#playbooks-de-backup)
4. [Playbooks de Configuração de Servidores](#playbooks-de-configuração-de-servidores)
5. [Playbooks de Limpeza e Manutenção](#playbooks-de-limpeza-e-manutenção)
6. [Tags, Variáveis e Handlers](#tags-variáveis-e-handlers)
7. [Uso de Roles](#uso-de-roles)
8. [Include vs Import](#include-vs-import)
9. [Exemplos Reais Sanitizados](#exemplos-reais-sanitizados)

---

## Estrutura e Boas Práticas

### Estrutura do repositorio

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
|-- pacotes/
    |-- rhel9/
    |-- rhel10/
```

### Configuração do ansible.cfg

```ini
[defaults]
inventory = inventory/production.yml
roles_path = roles
host_key_checking = False
retry_files_enabled = False
gathering = smart
fact_caching = jsonfile
fact_caching_connection = /tmp/ansible_facts
fact_caching_timeout = 3600
callback_whitelist = profile_tasks, timer
stdout_callback = yaml

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False

[ssh_connection]
ssh_args = -o ControlMaster=auto -o ControlPersist=60s
pipelining = True
control_path = /tmp/ansible-ssh-%%h-%%p-%%r
```

### Boas práticas adotadas

1. **Nomes descritivos** - Cada task comeca com um nome claro que descreve a ação
2. **Idempotencia** - Todas as tarefas sao idempotentes (executadas N vezes com mesmo resultado)
3. **Gather facts inteligente** - `gathering = smart` coleta facts apenas quando necessario
4. **Cache de facts** - `fact_caching = jsonfile` reduz tempo de execução em subsequentes runs
5. **Pipelining** - Reduz numero de conexões SSH, acelera execução
6. **ControlPersist** - Mantem conexões SSH abertas por 60s
7. **Callback yaml** - Output mais legivel que default
8. **Profile tasks** - Identifica gargalos de performance
9. **Variáveis com defaults seguros** - Sempre usar `| default()` para evitar erros
10. **no_log em dados sensiveis** - Senhas e chaves com `no_log: true`

---

## Playbooks de Monitoração

### check_apache_health.yml

Health check completo de servidores web Apache httpd.

Funcionalidades:
- Calculo de uso de memória (total, livre, percentual)
- Calculo de uso de swap (com tratamento de divisao por zero)
- Coleta de uso de disco via `df -h`
- Verificação do serviço httpd via systemd
- Teste de conectividade com hosts externos (google.com, github.com, serviços internos)
- Relatório resumido com emojis para facilitar leitura
- Log local em `/tmp/ansible_resource_log.txt`

```yaml
---
- name: Monitorar recursos e serviço Apache
  hosts: all
  gather_facts: yes
  become: yes

  vars:
    external_hosts:
      - google.com
      - github.com
      - www.tjba.jus.br

  tasks:
    - name: Calcular uso de memória
      set_fact:
        total_mem: "{{ ansible_facts.memtotal_mb | int }}"
        free_mem: "{{ ansible_facts.memfree_mb | int }}"
        used_mem_pct: "{{ ((ansible_facts.memtotal_mb | int - ansible_facts.memfree_mb | int) * 100 / (ansible_facts.memtotal_mb | int)) | round(2) }}"

    - name: Calcular uso de swap
      set_fact:
        total_swap: "{{ ansible_facts.swaptotal_mb | int }}"
        free_swap: "{{ ansible_facts.swapfree_mb | int }}"
        used_swap_pct: >-
          {% if (ansible_facts.swaptotal_mb | int) > 0 %}
          {{ ((ansible_facts.swaptotal_mb | int - ansible_facts.swapfree_mb | int) * 100 / (ansible_facts.swaptotal_mb | int)) | round(2) }}
          {% else %}
          0
          {% endif %}

    - name: Coletar uso de disco
      shell: df -h --output=target,pcent | tail -n +2
      register: disk_usage

    - name: Verificar status do serviço httpd
      ansible.builtin.systemd:
        name: httpd
        state: started
      register: httpd_status

    - name: Testar conectividade com hosts externos
      ansible.builtin.command: ping -c 1 -W 2 {{ item }}
      register: ping_test
      failed_when: false
      loop: "{{ external_hosts }}"
      changed_when: false

    - name: Processar resultados de conectividade
      set_fact:
        ping_results: |
          {% for r in ping_test.results %}
          {{ r.item }} - {% if r.rc == 0 %}OK{% else %}FALHOU{% endif %}
          {% endfor %}

    - name: Exibir relatório resumido
      debug:
        msg: |
          Servidor: {{ inventory_hostname }}
          Memória: {{ used_mem_pct }}%
          Swap: {{ used_swap_pct }}%
          httpd: {{ httpd_status.status.ActiveState }}
          Conectividade:
          {{ ping_results }}
          Disco:
          {{ disk_usage.stdout }}

    - name: Registrar dados no log local
      lineinfile:
        path: /tmp/ansible_resource_log.txt
        create: yes
        line: |
          {{ '%Y-%m-%d %H:%M:%S' | strftime }} - {{ inventory_hostname }} - Memória: {{ used_mem_pct }}% - Swap: {{ used_swap_pct }}% - httpd: {{ httpd_status.status.ActiveState }}
```

### check_database.yml

Health check de servidores de banco de dados (PostgreSQL e MySQL/MariaDB).

Funcionalidades:
- Verifica status dos serviços PostgreSQL e MySQL
- Obtem numero de conexões ativas em cada banco
- Adapta-se ao serviço presente em cada host via `service_facts`
- Tratamento de falhas silencioso (nao quebra se banco nao estiver presente)

```yaml
---
- name: Verificar saude de bancos de dados
  hosts: database_servers
  become: yes
  gather_facts: yes

  vars:
    postgres_service: "postgresql"
    mysql_service: "mysqld"

  tasks:
    - name: Obter informacoes dos serviços
      ansible.builtin.service_facts:

    - name: Verificar PostgreSQL
      block:
        - name: Status do PostgreSQL
          debug:
            msg: "PostgreSQL esta {{ 'ATIVO' if ansible_facts.services[postgres_service + '.service'].state == 'running' else 'INATIVO' }}"
          when: (postgres_service + '.service') in ansible_facts.services

        - name: Obter numero de conexões PostgreSQL
          shell: |
            sudo -u postgres psql -t -c "SELECT count(*) FROM pg_stat_activity WHERE state = 'active';"
          register: pg_connections
          changed_when: false
          failed_when: false
          when: (postgres_service + '.service') in ansible_facts.services

        - name: Exibir conexões PostgreSQL
          debug:
            msg: "Conexões ativas PostgreSQL: {{ pg_connections.stdout | trim }}"
          when: pg_connections.stdout is defined
```

---

## Playbooks de Backup

### backup_files.yml

Backup automatizado de arquivos críticos com compressão e retenção.

Funcionalidades:
- Cria diretorio de backup com data atual: `/backup/YYYY-MM-DD/`
- Compacta diretorios configurados em formato tar.gz
- Exclui padroes configurados (arquivos temporarios, logs, cache)
- Exibe tamanho de cada backup criado em MB
- Remove backups anteriores ao periodo de retenção
- Tratamento de erros com `ignore_errors` para diretorios que podem nao existir

```yaml
---
- name: Realizar backup de arquivos críticos
  hosts: all
  become: yes
  gather_facts: yes

  vars:
    backup_base_dir: "/backup"
    backup_retention_days: 30
    backup_paths:
      - /etc
      - /var/log
      - /opt/applications
    backup_exclude:
      - "*.tmp"
      - "*.log"
      - "cache/*"

  tasks:
    - name: Criar diretorio de backup
      ansible.builtin.file:
        path: "{{ backup_base_dir }}/{{ ansible_date_time.date }}"
        state: directory
        mode: '0755'

    - name: Realizar backup compactado
      ansible.builtin.archive:
        path: "{{ item }}"
        dest: "{{ backup_base_dir }}/{{ ansible_date_time.date }}/{{ item | basename }}_{{ ansible_date_time.epoch }}.tar.gz"
        format: gz
        exclude_path: "{{ backup_exclude }}"
      loop: "{{ backup_paths }}"
      when: item is exists
      ignore_errors: yes

    - name: Remover backups antigos
      ansible.builtin.find:
        paths: "{{ backup_base_dir }}"
        age: "{{ backup_retention_days }}d"
        recurse: yes
      register: old_backups

    - name: Deletar backups expirados
      ansible.builtin.file:
        path: "{{ item.path }}"
        state: absent
      loop: "{{ old_backups.files }}"
      when: old_backups.matched > 0
```

---

## Playbooks de Configuração de Servidores

### playbook_configuracao_tjba.yaml (674 linhas)

Playbook principal de configuração de servidores RHEL no TJBA. E dividido em tres partes:

**Parte 1 - Rede e Hosts**
- Validação via Survey (nmtui_confirm)
- Coleta de facts apos confirmação
- Configuração do /etc/hosts com blockinfile

**Parte 2 - RHSM, Updates e Pacotes**
- Registro no Red Hat Subscription Manager (via Activation Key ou Username/Password)
- Atualização de todos os pacotes com DNF
- Instalação de pacotes basicos (tmux, sysstat, tcpdump, curl, wget, iptraf-ng, iotop, dstat, mtr, open-vm-tools)
- Instalação do htop 3.4.1 via compilação do source (GitHub)
- Configuração de limits.conf (nofile 16384)
- Configuração de NTP com Chrony (pool ntp.tjba.jus.br)
- Desabilitação de SELinux
- Parada e desabilitação do firewalld
- Instalação do Deep Security Agent (Trend Micro)
- Instalação do Zabbix Agent 7.4.4 via compilação do source
- Configuração de log remoto no rsyslog
- Customização do /etc/profile (TMOUT, aliases, history, audit)
- Configuração do /etc/motd

**Parte 3 - AD, Sudo e Finalização**
- Instalação de pacotes de domínio (realmd, oddjob, sssd, adcli, samba, winbind)
- Join no domínio tj.ba.gov.br (SSSD ou SSSD_SAMBA)
- Configuração do sssd.conf
- Configuração do smb.conf para compartilhamento de arquivos
- Criação do usuario deployservice com chaves SSH
- Configuração de sudoers.d/tjba (deployservice NOPASSWD, grupo g-admlinux)
- Handlers para reinicio de serviços (chronyd, rsyslog, sssd, smb, winbind)

### rhel_register_update.yml

Playbook especifico para registro RHSM e atualização de pacotes.

```yaml
---
- name: Registrar no RHSM se necessario e atualizar pacotes
  hosts: all
  gather_facts: yes
  become: true

  vars:
    rhsm_activation_key: "{{ rhsm_activation_key | default(lookup('env','RHSM_ACTIVATION_KEY'), true) }}"
    rhsm_org: "{{ rhsm_org | default(lookup('env','RHSM_ORG'), true) }}"
    rhsm_username: "{{ rhsm_username | default(lookup('env','RHSM_USERNAME'), true) }}"
    rhsm_password: "{{ rhsm_password | default(lookup('env','RHSM_PASSWORD'), true) }}"

  pre_tasks:
    - name: Garantir que e Red Hat (RHEL)
      ansible.builtin.assert:
        that:
          - ansible_facts.os_family == 'RedHat'
        fail_msg: "Este playbook so se aplica a servidores Red Hat."

    - name: Verificar status de registro no RHSM
      ansible.builtin.command: subscription-manager identity
      register: sm_identity
      changed_when: false
      failed_when: false

    - name: Definir flag de registro
      ansible.builtin.set_fact:
        rhsm_registered: "{{ sm_identity.rc == 0 }}"

  tasks:
    - name: Registrar usando Activation Key/Org
      when:
        - not rhsm_registered
        - rhsm_activation_key | length > 0
        - rhsm_org | length > 0
      community.general.redhat_subscription:
        state: present
        activationkey: "{{ rhsm_activation_key }}"
        org_id: "{{ rhsm_org }}"
        auto_attach: true
      no_log: true
      tags: [register]

    - name: Registrar usando Username/Password
      when:
        - not rhsm_registered
        - (rhsm_activation_key | length == 0 or rhsm_org | length == 0)
        - rhsm_username | length > 0
        - rhsm_password | length > 0
      community.general.redhat_subscription:
        state: present
        username: "{{ rhsm_username }}"
        password: "{{ rhsm_password }}"
        auto_attach: true
      no_log: true
      tags: [register]

    - name: Falhar se nao ha credenciais RHSM disponiveis
      when:
        - not rhsm_registered
        - (rhsm_activation_key | length == 0 or rhsm_org | length == 0)
        - (rhsm_username | length == 0 or rhsm_password | length == 0)
      ansible.builtin.fail:
        msg: "Credenciais RHSM nao encontradas."

    - name: Atualizar todos os pacotes (DNF)
      when: ansible_facts.pkg_mgr == 'dnf'
      ansible.builtin.dnf:
        name: '*'
        state: latest
      register: update_result
      tags: [update]
```

### config_vmec2.yml

Configuração interna de instancia EC2 apos criação. Similar ao playbook_configuracao_tjba.yaml
mas adaptado para instancias que podem usar RHUI (Red Hat Update Infrastructure) em vez de RHSM.

Diferença chave: detecção de repositorios RHUI para evitar duplo registro.

```yaml
- name: Detectar se a instancia usa RHUI (AWS)
  ansible.builtin.find:
    paths: /etc/yum.repos.d
    patterns: "*rhui*.repo"
  register: rhui_repos

- name: Definir flag RHUI
  ansible.builtin.set_fact:
    is_rhui: "{{ (rhui_repos.matched | default(0)) | int > 0 }}"
```

### criar_vmec2.yml

Criação de instancia EC2 na AWS com provisionamento completo.

Funcionalidades:
- Cria instancia EC2 com parametros configurados (regiao, AMI, tipo, subnet, SG)
- Aguarda SSH estar disponivel (wait_for porta 22)
- Adiciona ao grupo de inventario dinâmico `created_ec2`
- Importa automaticamente `config_vmec2.yml` ao final

```yaml
---
- name: Criar instancia EC2 na AWS
  hosts: localhost
  connection: local
  gather_facts: no
  become: false

  vars:
    aws_region: sa-east-1
    instance_type: t3.micro
    # demais variáveis sanitizadas

  tasks:
    - name: Criar instancia EC2
      amazon.aws.ec2_instance:
        name: "{{ nomevmec2 }}"
        # ... configuração da instancia
      register: ec2_instance

    - name: Adicionar instancia ao inventario dinâmico
      add_host:
        name: "{{ connect_ip }}"
        groups: created_ec2
        ansible_user: ec2-user

- import_playbook: config_vmec2.yml
```

---

## Playbooks de Limpeza e Manutenção

### disk_cleanup.yml

Limpeza automatizada de espaco em disco.

Funcionalidades:
- Verifica uso de disco antes da limpeza
- Remove logs antigos (>30 dias) em /var/log
- Remove arquivos temporarios antigos (>7 dias) em /tmp e /var/tmp
- Limpa cache de pacotes (apt autoremove/autoclean ou yum clean all)
- Tratamento especifico por familia de SO (Debian vs RedHat)
- Exibe resumo comparativo (uso antes vs depois)

```yaml
---
- name: Limpeza automatizada de espaco em disco
  hosts: all
  become: yes
  gather_facts: yes

  vars:
    cleanup_log_days: 30
    cleanup_tmp_days: 7
    cleanup_cache: true

  tasks:
    - name: Verificar espaco em disco antes
      ansible.builtin.shell: df -h / | awk 'NR==2 {print $5}'
      register: disk_before
      changed_when: false

    - name: Limpar logs antigos
      ansible.builtin.find:
        paths:
          - /var/log
        age: "{{ cleanup_log_days }}d"
        recurse: yes
        patterns: "*.log,*.gz"
      register: old_logs

    - name: Remover logs antigos
      ansible.builtin.file:
        path: "{{ item.path }}"
        state: absent
      loop: "{{ old_logs.files }}"
      when: old_logs.matched > 0

    - name: Limpar cache de pacotes (RedHat)
      ansible.builtin.shell: yum clean all
      when:
        - ansible_facts.os_family == "RedHat"
        - cleanup_cache | bool
      changed_when: true

    - name: Verificar espaco em disco depois
      ansible.builtin.shell: df -h / | awk 'NR==2 {print $5}'
      register: disk_after
      changed_when: false
```

### system_updates.yml

Gerenciamento de atualizações de seguranca com geração de relatórios.

Funcionalidades:
- Coleta lista de atualizações disponiveis (apt, yum, dnf)
- Gera relatório individual por host
- Cria relatório consolidado via template
- Opcao de reboot automático (configuravel)

### check_updates.yml

Verificação de atualizações sem aplicar mudancas (modo dry-run).

```yaml
---
- name: Verificar atualizações disponiveis sem aplicar mudancas
  hosts: all
  gather_facts: yes
  become: false

  tasks:
    - name: Verificar atualizações (DNF)
      ansible.builtin.command: dnf -q check-update
      register: dnf_check
      changed_when: false
      failed_when: dnf_check.rc not in [0, 100]
      when: ansible_facts.pkg_mgr == 'dnf'

    - name: Exibir atualizações (DNF)
      ansible.builtin.debug:
        msg:
          - "{{ 'Atualizações disponiveis' if dnf_check.rc == 100 else 'Sem atualizações' }}"
          - "{{ dnf_check.stdout | default('') }}"
      when: ansible_facts.pkg_mgr == 'dnf'
```

---

## Tags, Variáveis e Handlers

### Tags

Usadas para executar partes especificas do playbook. Exemplo real:

```yaml
- name: Registrar usando Activation Key/Org
  community.general.redhat_subscription:
    ...
  tags: [register]

- name: Atualizar pacotes (DNF)
  ansible.builtin.dnf:
    name: '*'
    state: latest
  tags: [update]
```

Uso no Job Template do AWX:
- `--tags register` - Apenas registrar no RHSM
- `--tags update` - Apenas atualizar pacotes
- `--skip-tags register` - Pular registro (se ja registrado)

### Variáveis

**Group vars (all.yml)** - aplicam a todos os hosts:
```yaml
memory_alert_threshold: 85
disk_alert_threshold: 90
backup_base_dir: /backup
backup_retention_days: 30
backup_paths:
  - /etc
  - /var/log
  - /opt/applications
alert_email: equipe-linux@tjba.jus.br
timezone: America/Bahia
```

**Group vars (webservers.yml)** - especificas para servidores web:
```yaml
apache_service: httpd
apache_config_path: /etc/httpd/conf/httpd.conf
apache_log_path: /var/log/httpd
apache_document_root: /var/www/html
apache_modules:
  - mod_ssl
  - mod_rewrite
  - mod_proxy
  - mod_proxy_http
```

**Variáveis de ambiente** - injetadas pelo AWX via Credential custom:
```yaml
rhsm_activation_key: "{{ lookup('env','RHSM_ACTIVATION_KEY') }}"
```

### Handlers

Handlers sao tasks especiais executadas apenas quando notificadas. Exemplo real:

```yaml
handlers:
  - name: Reiniciar chronyd
    ansible.builtin.systemd:
      name: chronyd
      state: restarted

  - name: Reiniciar rsyslog
    ansible.builtin.systemd:
      name: rsyslog
      state: restarted

  - name: Reload systemd
    ansible.builtin.systemd:
      daemon_reload: yes

  - name: Reiniciar zabbix-agent
    ansible.builtin.systemd:
      name: zabbix-agent
      state: restarted
```

Uso com `notify`:
```yaml
- name: Configurar pool NTP do TJBA
  ansible.builtin.lineinfile:
    path: /etc/chrony.conf
    line: 'pool ntp.tjba.jus.br iburst'
    state: present
    backup: yes
  notify: Reiniciar chronyd
```

Handlers com `listen` (agrupamento):
```yaml
handlers:
  - name: Limpar cache sssd (seguro)
    ansible.builtin.command: sss_cache -E
    listen: Reiniciar sssd

  - name: Restaurar contextos SELinux SSSD
    ansible.builtin.command: restorecon -FRv /var/lib/sss /etc/sssd
    listen: Reiniciar sssd

  - name: Reiniciar sssd
    ansible.builtin.systemd:
      name: sssd
      state: restarted
    listen: Reiniciar sssd
```

---

## Uso de Roles

Role `common` utilizada nos playbooks do TJBA:

```
roles/common/
|-- tasks/main.yml
|-- handlers/main.yml
|-- defaults/main.yml
```

**tasks/main.yml**:
```yaml
---
- name: Garantir que pacotes essenciais estao instalados
  ansible.builtin.package:
    name:
      - curl
      - wget
      - vim
      - htop
      - net-tools
    state: present
  ignore_errors: yes

- name: Registrar execução do playbook
  ansible.builtin.lineinfile:
    path: /var/log/ansible-executions.log
    line: "[{{ ansible_date_time.iso8601 }}] Playbook executado: {{ ansible_playbook_name | default('unknown') }} por {{ ansible_user_id }}"
    create: yes
    mode: '0644'
```

**handlers/main.yml**:
```yaml
---
- name: restart apache
  ansible.builtin.service:
    name: "{{ apache_service | default('httpd') }}"
    state: restarted

- name: restart postgresql
  ansible.builtin.service:
    name: postgresql
    state: restarted
```

---

## Include vs Import

### include_tasks (dinâmico)

- Processado em tempo de execução
- Pode usar variáveis e loops
- Tarefas afetam a arvore de ansible-playbook --list-tasks
- Usar quando: condicoes dependem de facts coletados durante a execução

### import_tasks (estático)

- Processado em tempo de parse
- Não pode usar loops com variáveis complexas
- Melhor performance
- Usar quando: o conjunto de tarefas e fixo e conhecido antes da execução

### Dica prática

No TJBA, preferimos `include_tasks` dentro de blocos condicionais para
carregar tarefas especificas de SO:

```yaml
- name: Configuracoes especificas do SO
  include_tasks: "{{ ansible_facts.os_family }}_config.yml"
  when: ansible_facts.os_family in ['RedHat', 'Debian']
```

---

## Exemplos Reais Sanitizados

### Exemplo 1: check_apache_health.yml

Playbook completo de health check. [Ver seção acima](#checkapachehealthyml).

### Exemplo 2: disk_cleanup.yml

Limpeza de disco com uso de `find` para localizar arquivos antigos.
[Ver seção acima](#diskcleanupyml).

### Exemplo 3: backup_files.yml

Backup com módulo `archive` e retenção configurada. [Ver seção acima](#backupfilesyml).

### Exemplo 4: Instalação de software via source (padrao no TJBA)

Devido a politicas de seguranca, muitos softwares sao compilados do source em vez de usar repositorios:

```yaml
- name: Instalar htop via source
  when: htop_version_check.rc != 0 or htop_version_tag not in htop_version_check.stdout
  block:
    - name: Baixar e extrair htop
      ansible.builtin.unarchive:
        src: "https://github.com/htop-dev/htop/archive/refs/tags/{{ htop_version_tag }}.tar.gz"
        dest: /tmp/
        remote_src: yes
    - name: Executar autogen.sh
      ansible.builtin.command: ./autogen.sh
      args: { chdir: "{{ htop_source_dir }}" }
    - name: Executar configure
      ansible.builtin.command: ./configure
      args: { chdir: "{{ htop_source_dir }}" }
    - name: make
      ansible.builtin.command: make
      args: { chdir: "{{ htop_source_dir }}" }
    - name: make install
      ansible.builtin.command: make install
      args: { chdir: "{{ htop_source_dir }}" }
```

### Exemplo 5: Zabbix Agent via source

```yaml
- name: Compilar e instalar Zabbix Agent
  when: not zbx_bin.stat.exists
  block:
    - name: ./configure --enable-agent
      ansible.builtin.command: ./configure --enable-agent
      args: { chdir: "{{ zabbix_src_dir }}" }
    - name: make
      ansible.builtin.command: make -j"{{ ansible_facts.processor_vcpus | default(2) }}"
      args: { chdir: "{{ zabbix_src_dir }}" }
    - name: make install
      ansible.builtin.command: make install
      args: { chdir: "{{ zabbix_src_dir }}" }
```

# Hardening Linux - Segurança em Servidores Corporativos

> Guia prático de hardening para servidores Linux RHEL/CentOS em ambiente corporativo,
> baseado em experiência real no Tribunal de Justiça da Bahia (TJBA).

## Sumário

1. [Princípios Gerais](#princípios-gerais)
2. [Checklist de Segurança Pós-Instalação](#checklist-de-segurança-pós-instalação)
3. [Configuração de Firewalld/iptables](#configuração-de-firewalldiptables)
4. [SELinux: Políticas e Boas Práticas](#selinux-políticas-e-boas-práticas)
5. [SSH Hardening](#ssh-hardening)
6. [Auditoria com auditd](#auditoria-com-auditd)
7. [Configuração de Logs Centralizados](#configuração-de-logs-centralizados)
8. [Princípio do Menor Privilégio](#princípio-do-menor-privilégio)
9. [Hardening Específico para RHEL/CentOS](#hardening-específico-para-rhelcentos)

---

## Princípios Gerais

### 1. Menor Privilégio

Conceda apenas as permissões estritamente necessárias para cada usuário, processo ou serviço executar sua função.

### 2. Defesa em Profundidade

Múltiplas camadas de segurança: firewall + SELinux + auditoria + logs + autenticação.

### 3. Fail Secure

Quando algo falha, deve falhar de forma segura (negar acesso por padrão).

### 4. Simplicidade

Configurações complexas são mais propensas a erros e brechas de segurança.

### 5. Atualização Contínua

Manter o sistema atualizado é a medida de segurança mais importante e mais negligenciada.

---

## Checklist de Segurança Pós-Instalação

### Imediato (antes de colocar em produção)

```bash
# 1. Atualizar tudo
yum update -y

# 2. Criar usuario administrativo (NAO usar root diretamente)
useradd -m -G wheel admin
passwd admin

# 3. Configurar sudo sem senha para o grupo wheel
echo "%wheel ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/wheel

# 4. SSH hardening (ver sessao especifica)
sed -i 's/^#PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i 's/^#PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
systemctl restart sshd

# 5. Firewall mínimo
systemctl enable --now firewalld
firewall-cmd --set-default-zone=drop
firewall-cmd --permanent --add-service=ssh
firewall-cmd --reload

# 6. SELinux enforcing
sed -i 's/^SELINUX=.*/SELINUX=enforcing/' /etc/selinux/config
setenforce 1

# 7. Configurar NTP
yum install -y chrony
systemctl enable --now chronyd

# 8. Desabilitar serviços desnecessarios
systemctl disable --now postfix  # Se nao for servidor de email
systemctl disable --now cups     # Se nao tiver impressoras
systemctl disable --now avahi-daemon

# 9. Configurar auditd
yum install -y audit
systemctl enable --now auditd

# 10. Configurar logrotate
yum install -y logrotate
```

### Configurações de Kernel (/etc/sysctl.conf)

```bash
# /etc/sysctl.d/99-hardening.conf

# Proteção contra SYN flood
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_syn_retries = 5
net.ipv4.tcp_synack_retries = 2

# Proteção contra IP spoofing
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1

# Nao aceitar redirecionamentos ICMP
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0

# Nao enviar redirecionamentos ICMP
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0

# Desabilitar source routing
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0

# Log de pacotes marcianos
net.ipv4.conf.all.log_martians = 1
net.ipv4.conf.default.log_martians = 1

# Proteção contra time-wait assassination
net.ipv4.tcp_rfc1337 = 1

# Aumentar backlog SYN
net.ipv4.tcp_max_syn_backlog = 2048

# Desabilitar roteamento entre interfaces (se nao for router)
net.ipv4.ip_forward = 0
net.ipv6.conf.all.forwarding = 0

# Proteção contra ataques de ICMP
net.ipv4.icmp_echo_ignore_broadcasts = 1
net.ipv4.icmp_ignore_bogus_error_responses = 1
```

### Políticas de Senha (/etc/security/pwquality.conf)

```bash
# /etc/security/pwquality.conf
minlen = 14
dcredit = -1
ucredit = -1
ocredit = -1
lcredit = -1
minclass = 4
maxrepeat = 3
gecoscheck = 1
dictcheck = 1
usercheck = 1
enforce_for_root
```

### Contas de Usuário

```bash
# Bloquear contas de sistema sem login
usermod -s /sbin/nologin bin
usermod -s /sbin/nologin daemon
usermod -s /sbin/nologin adm
usermod -s /sbin/nologin lp
usermod -s /sbin/nologin sync
usermod -s /sbin/nologin shutdown
usermod -s /sbin/nologin halt
usermod -s /sbin/nologin news
usermod -s /sbin/nologin uucp
usermod -s /sbin/nologin operator
usermod -s /sbin/nologin games
usermod -s /sbin/nologin gopher

# Bloquear login por senha vazia
awk -F: '($2 == "") {print $1}' /etc/shadow

# Verificar UID 0 (so root deve ter)
awk -F: '($3 == 0) {print $1}' /etc/passwd
```

---

## Configuração de Firewalld/iptables

### Firewalld - Configuração Base

```bash
# Zona padrao como drop (negar tudo por padrao)
firewall-cmd --set-default-zone=drop

# Permitir SSH (management)
firewall-cmd --permanent --zone=drop --add-service=ssh

# Permitir HTTP/HTTPS (se for web server)
firewall-cmd --permanent --zone=drop --add-service=http
firewall-cmd --permanent --zone=drop --add-service=https

# Criar zona especifica para serviços internos
firewall-cmd --permanent --new-zone=internal-services
firewall-cmd --permanent --zone=internal-services --add-source=192.168.0.0/16
firewall-cmd --permanent --zone=internal-services --add-service=postgresql
firewall-cmd --permanent --zone=internal-services --add-service=mysql

# Recarregar
firewall-cmd --reload

# Verificar
firewall-cmd --list-all-zones
```

### Rich Rules (Regras Avançadas)

```bash
# Limitar acesso SSH a uma subrede especifica
firewall-cmd --permanent --zone=drop --add-rich-rule='
    rule family="ipv4"
    source address="10.0.0.0/8"
    service name="ssh"
    accept'

# Rate limiting para SSH (proteção contra brute force)
firewall-cmd --permanent --zone=drop --add-rich-rule='
    rule family="ipv4"
    service name="ssh"
    limit value="5/m"
    accept'

# Bloquear IP especifico
firewall-cmd --permanent --zone=drop --add-rich-rule='
    rule family="ipv4"
    source address="185.220.101.0/24"
    drop'

# Log de pacotes rejeitados
firewall-cmd --set-log-denied=all
```

### iptables - Alternativa para Configurações Complexas

```bash
#!/bin/bash
# firewall_hardened.sh - Script de firewall hardening
set -euo pipefail

IPT="/sbin/iptables"
IP6T="/sbin/ip6tables"

# Limpar regras existentes
${IPT} -F
${IPT} -X
${IPT} -t nat -F
${IPT} -t mangle -F

# Politica padrao: DROP tudo
${IPT} -P INPUT DROP
${IPT} -P FORWARD DROP
${IPT} -P OUTPUT ACCEPT

# Loopback
${IPT} -A INPUT -i lo -j ACCEPT
${IPT} -A INPUT -i lo -d 127.0.0.0/8 -j ACCEPT

# Conexões estabelecidas e relacionadas
${IPT} -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# SSH (porta customizada ou padrao)
${IPT} -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --set
${IPT} -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --update --seconds 60 --hitcount 4 -j DROP
${IPT} -A INPUT -p tcp --dport 22 -j ACCEPT

# Serviços web (se aplicavel)
${IPT} -A INPUT -p tcp --dport 80 -j ACCEPT
${IPT} -A INPUT -p tcp --dport 443 -j ACCEPT

# Ping (rate limited)
${IPT} -A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/second -j ACCEPT
${IPT} -A INPUT -p icmp --icmp-type echo-request -j DROP

# Proteção contra scans
${IPT} -A INPUT -p tcp --tcp-flags ALL NONE -j DROP
${IPT} -A INPUT -p tcp --tcp-flags SYN,FIN SYN,FIN -j DROP
${IPT} -A INPUT -p tcp --tcp-flags SYN,RST SYN,RST -j DROP
${IPT} -A INPUT -p tcp --tcp-flags ALL SYN,RST,ACK,FIN,URG -j DROP
${IPT} -A INPUT -p tcp --tcp-flags FIN,RST FIN,RST -j DROP
${IPT} -A INPUT -p tcp --tcp-flags ALL FIN,PSH,URG -j DROP

# Invalid packets
${IPT} -A INPUT -m conntrack --ctstate INVALID -j DROP

# Log de pacotes rejeitados
${IPT} -A INPUT -j LOG --log-prefix "FW_DROP: " --log-level 4

# IPv6 - bloquear tudo se nao for usado
${IP6T} -P INPUT DROP
${IP6T} -P FORWARD DROP
${IP6T} -P OUTPUT DROP
```

---

## SELinux: Políticas e Boas Práticas

### Configuração Inicial

```bash
# Verificar status
getenforce
sestatus

# Modo enforcing no boot
sed -i 's/^SELINUX=.*/SELINUX=enforcing/' /etc/selinux/config

# Em produção, NUNCA desabilitar SELinux
# Se precisar diagnosticar, use permissive mode TEMPORARIAMENTE:
setenforce 0
# ... diagnóstico ...
setenforce 1  # Voltar imediatamente
```

### Políticas Comuns para Serviços

```bash
# Apache
semanage boolean -l | grep httpd
setsebool -P httpd_can_network_connect on    # Se precisar de proxy reverso
setsebool -P httpd_can_sendmail on           # Se usar mail()
setsebool -P httpd_can_network_connect_db on # Conectar a banco

# PostgreSQL
# Contexto padrao ja funciona para /var/lib/pgsql
# Se mudar o diretorio:
semanage fcontext -a -t postgresql_db_t "/novo_dir(/.*)?"
restorecon -Rv /novo_dir

# NFS
setsebool -P use_nfs_home_dirs on
setsebool -P nfs_export_all_rw on
```

### Criando Políticas Customizadas

```bash
# Gerar politica a partir de logs AVC
ausearch -m avc -ts recent | audit2allow -M minha_app
semodule -i minha_app.pp

# Verificar módulos carregados
semodule -l | grep minha
semodule -r minha_app  # Remover se necessario
```

### Troubleshooting Rápido

```bash
# 1. Modo permissivo para teste
setenforce 0
# Testar a aplicação...
# Se funcionar em permissive, e SELinux

# 2. Verificar negações
ausearch -m avc -ts recent | tail -30

# 3. Gerar politica
ausearch -m avc -ts recent | audit2allow -a -M solução
semodule -i solução.pp

# 4. Voltar a enforcing
setenforce 1
```

### SELinux nos Playbooks de Monitoração

Nos playbooks do TJBA, usamos SELinux enforcing com políticas bem definidas. O Apache (httpd) opera com:

- `httpd_can_network_connect`: off (a menos que necessário para proxy reverso)
- `httpd_can_network_connect_db`: on (conexão com PostgreSQL)
- `httpd_can_sendmail`: off

---

## SSH Hardening

### Configuração /etc/ssh/sshd_config

```bash
# /etc/ssh/sshd_config - Configuracoes de hardening

# Desabilitar login root
PermitRootLogin no

# Autenticação por chave apenas
PasswordAuthentication no
ChallengeResponseAuthentication no
UsePAM no

# Chaves SSH
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys

# Protocolo
Protocol 2

# Versoes de protocolo
HostKeyAlgorithms ssh-ed25519,ssh-rsa
KexAlgorithms curve25519-sha256,diffie-hellman-group-exchange-sha256
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com

# Rate limiting (via iptables/firewalld ou SSH)
MaxAuthTries 3
MaxSessions 10
MaxStartups 10:30:60

# Timeouts
ClientAliveInterval 300
ClientAliveCountMax 2
LoginGraceTime 60

# Desabilitar forwarding desnecessario
AllowTcpForwarding no
X11Forwarding no
AllowAgentForwarding no
PermitTunnel no

# Restringir usuarios
AllowUsers admin deploy

# Log
LogLevel VERBOSE
SyslogFacility AUTH
```

### Gerando e Distribuindo Chaves

```bash
# Gerar chave Ed25519 (recomendado)
ssh-keygen -t ed25519 -a 100 -C "admin@servidor"

# Para compatibilidade (RSA 4096)
ssh-keygen -t rsa -b 4096 -C "admin@servidor"

# Distribuir chave
ssh-copy-id -i ~/.ssh/id_ed25519.pub admin@servidor

# Verificar fingerprint
ssh-keygen -l -f ~/.ssh/id_ed25519.pub
```

### Fail2ban para SSH

```bash
# Instalar
yum install -y epel-release
yum install -y fail2ban

# /etc/fail2ban/jail.local
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 3

[sshd]
enabled = true
port = ssh
logpath = %(sshd_log)s
backend = systemd

# Iniciar
systemctl enable --now fail2ban

# Verificar status
fail2ban-client status sshd
fail2ban-client set sshd banip 185.220.101.23
```

---

## Auditoria com auditd

### Configuração Base

```bash
# /etc/audit/rules.d/audit.rules

# Remover regras existentes
-D

# Buffer
-b 8192

# Falha no auditd = fail-safe
-f 1

# Monitorar autenticações
-w /var/log/faillog -p wa -k logins
-w /var/log/lastlog -p wa -k logins
-w /etc/shadow -p wa -k identity
-w /etc/security/opasswd -p wa -k identity

# Monitorar SSH
-w /etc/ssh/sshd_config -p wa -k sshd_config
-w /etc/ssh/ -p wa -k sshd

# Monitorar sudo
-w /etc/sudoers -p wa -k sudoers
-w /etc/sudoers.d/ -p wa -k sudoers
-w /var/log/sudo.log -p wa -k sudo_log

# Monitorar binarios importantes
-w /usr/bin/passwd -p x -k passwd_modification
-w /usr/bin/sudo -p x -k sudo_usage
-w /usr/bin/su -p x -k su_usage

# Monitorar alteracoes no sistema
-w /etc/passwd -p wa -k user_modification
-w /etc/group -p wa -k group_modification
-w /etc/hosts -p wa -k hosts_file
-w /etc/fstab -p wa -k fstab

# Monitorar SELinux
-w /etc/selinux/ -p wa -k selinux

# Monitorar módulos do kernel
-w /sbin/insmod -p x -k kernel_modules
-w /sbin/modprobe -p x -k kernel_modules
-w /sbin/rmmod -p x -k kernel_modules

# Monitorar时间内 adjustments
-a always,exit -F arch=b64 -S adjtimex -S settimeofday -S clock_settime -k time_change

# Monitorar alteracoes de permissoes
-a always,exit -F arch=b64 -S chmod -S fchmod -S fchmodat -F auid>=1000 -F auid!=-1 -k perm_mod
-a always,exit -F arch=b64 -S chown -S fchown -S fchownat -S lchown -F auid>=1000 -F auid!=-1 -k perm_mod

# Monitorar montagens
-w /bin/mount -p x -k mount
-w /bin/umount -p x -k mount
```

### Comandos de Auditoria

```bash
# Buscar eventos de autenticação
ausearch -m USER_LOGIN -i --start today

# Buscar falhas de login
ausearch -m USER_LOGIN --success no -i

# Buscar uso de sudo
ausearch -k sudo_usage -i

# Buscar alteracoes em arquivos
ausearch -k passwd_modification -i

# Gerar relatório
aureport --summary
aureport -l -i  # Login report
aureport -m     # Modifications

# Verificar status
auditctl -s
```

---

## Configuração de Logs Centralizados

### Rsyslog Local

```bash
# /etc/rsyslog.conf - Configuracoes de hardening

# Templates de log
$template TraditionalFormat,"%timegenerated% %HOSTNAME% %syslogtag%%msg%\n"

# Separar logs por tipo
auth,authpriv.*                 /var/log/secure
mail.*                          -/var/log/maillog
cron.*                          /var/log/cron
*.emerg                         :omusrmsg:*
uucp,news.crit                  /var/log/spooler
local7.*                        /var/log/boot.log

# Log de todas as mensagens (cuidado com volume)
# *.*                              /var/log/messages

# Proteger logs
$FileOwner root
$FileGroup adm
$FileCreateMode 0640
$DirCreateMode 0755
$Umask 0022
$PrivDropToUser syslog
$PrivDropToGroup syslog

# Forward para servidor central (descomentar e configurar)
# *.* @logserver.example.com:514
# *.* @@logserver.example.com:6514  # TLS
```

### Rsyslog com TLS

```bash
# /etc/rsyslog.d/tls.conf

# Carregar módulo TLS
$ModLoad imtcp
$DefaultNetstreamDriver gtls
$DefaultNetstreamDriverCAFile /etc/pki/rsyslog/ca.pem
$DefaultNetstreamDriverCertFile /etc/pki/rsyslog/client-cert.pem
$DefaultNetstreamDriverKeyFile /etc/pki/rsyslog/client-key.pem

$ActionSendStreamDriverAuthMode x509/name
$ActionSendStreamDriverPermittedPeers logserver.example.com
$ActionSendStreamDriverMode 1

*.* @@logserver.example.com:6514
```

### Prevenção contra Log Overflow

```bash
# /etc/logrotate.d/syslog
/var/log/cron
/var/log/maillog
/var/log/messages
/var/log/secure
/var/log/spooler
{
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    sharedscripts
    postrotate
        /bin/systemctl reload rsyslog > /dev/null 2>&1 || true
    endscript
}
```

---

## Princípio do Menor Privilégio

### Usuários e Grupos

```bash
# Criar usuario de serviço (sem shell, sem home)
useradd -r -s /sbin/nologin -M meu_servico

# Conceder acesso especifico via sudo
# /etc/sudoers.d/meu_servico
%meu_servico ALL=(ALL) /usr/bin/systemctl restart meu_servico
%meu_servico ALL=(ALL) /usr/bin/journalctl -u meu_servico

# Restringir comandos sudo
Cmnd_Alias SERVICO_CMDS = /usr/bin/systemctl status meu_servico, /usr/bin/journalctl -u meu_servico
%meu_servico ALL=(ALL) NOPASSWD: SERVICO_CMDS
```

### Permissões de Arquivos

```bash
# Configurar umask global
echo "umask 027" >> /etc/profile

# Permissoes minimas em diretorios críticos
chmod 755 /etc
chmod 750 /etc/ssh
chmod 600 /etc/ssh/sshd_config
chmod 700 /root
chmod 750 /var/log

# Diretorios de aplicação
chmod 755 /opt/applications
chmod 644 /opt/applications/config.properties
chmod 755 /opt/applications/bin/
```

### Capabilities (Alternativa ao root total)

```bash
# Conceder apenas a capability especifica em vez de sudo/setuid
setcap cap_net_bind_service=+ep /usr/bin/meu_servico  # Bind em portas < 1024
setcap cap_sys_ptrace=+ep /usr/bin/strace              # Apenas ptrace

# Verificar capabilities
getcap /usr/bin/meu_servico
getcap -r /usr/bin/
```

---

## Hardening Específico para RHEL/CentOS

### RHEL 8/9 Security Features

```bash
# 1. System-wide crypto policies
update-crypto-policies --set DEFAULT:NO-SHA1
update-crypto-policies --show

# 2. fapolicyd (File Access Policy)
systemctl enable --now fapolicyd
# /etc/fapolicyd/fapolicyd.rules
# allow perm=any uid=0 : all
# deny_audit perm=execute uid=0 : all

# 3. USBGuard (bloquear USB)
yum install -y usbguard
usbguard generate-policy > /etc/usbguard/rules.conf
systemctl enable --now usbguard

# 4. AIDE (File Integrity)
yum install -y aide
aide --init
mv /var/lib/aide/aide.db.new.gz /var/lib/aide/aide.db.gz
# Rodar periodicamente:
aide --check
```

### Network Hardening

```bash
# Desabilitar IPv6 se nao usado
echo "net.ipv6.conf.all.disable_ipv6 = 1" >> /etc/sysctl.d/99-disable-ipv6.conf
echo "net.ipv6.conf.default.disable_ipv6 = 1" >> /etc/sysctl.d/99-disable-ipv6.conf
sysctl -p /etc/sysctl.d/99-disable-ipv6.conf

# Proteger /etc/hosts
chattr +i /etc/hosts          # Imutavel
chattr +i /etc/resolv.conf    # Imutavel

# NetworkManager security
# /etc/NetworkManager/NetworkManager.conf
# [main]
# plugins=keyfile
# [keyfile]
# unmanaged-devices=interface-name:eth1
```

### Serviços Críticos

```bash
# Apache hardening
# /etc/httpd/conf/httpd.conf
ServerTokens Prod
ServerSignature Off
TraceEnable Off

# PostgreSQL hardening
# /etc/pgsql/data/pg_hba.conf
hostssl all all 10.0.0.0/8 scram-sha-256
hostnossl all all 0.0.0.0/0 reject

# MySQL/MariaDB hardening
mysql_secure_installation
```

### Monitoramento de Intrusão

```bash
# Instalar e configurar rkhunter
yum install -y epel-release
yum install -y rkhunter
rkhunter --propupd
rkhunter --check --skip-keypress

# Logwatch
yum install -y logwatch
# /etc/logwatch/conf/logwatch.conf
Output = mail
MailTo = admin@example.com
Detail = High
Range = yesterday
```

---

## Automação do Hardening via Ansible

```yaml
---
- name: Hardening basico do servidor
  hosts: all
  become: yes
  vars:
    ssh_port: 22
    admin_user: admin
    admin_key: "{{ lookup('file', '~/.ssh/id_ed25519.pub') }}"

  tasks:
    - name: Atualizar todos os pacotes
      ansible.builtin.yum:
        name: '*'
        state: latest
        exclude: kernel*

    - name: Criar usuario admin
      ansible.builtin.user:
        name: "{{ admin_user }}"
        groups: wheel
        shell: /bin/bash
        create_home: yes

    - name: Adicionar chave SSH
      ansible.builtin.authorized_key:
        user: "{{ admin_user }}"
        key: "{{ admin_key }}"

    - name: Configurar sshd
      ansible.builtin.template:
        src: sshd_config.j2
        dest: /etc/ssh/sshd_config
        mode: '0600'
      notify: restart sshd

    - name: Configurar sysctl
      ansible.posix.sysctl:
        name: "{{ item.name }}"
        value: "{{ item.value }}"
        state: present
      loop:
        - { name: "net.ipv4.tcp_syncookies", value: "1" }
        - { name: "net.ipv4.conf.all.rp_filter", value: "1" }

    - name: Configurar SELinux enforcing
      ansible.posix.selinux:
        policy: targeted
        state: enforcing

    - name: Configurar firewalld
      ansible.posix.firewalld:
        service: "{{ item }}"
        permanent: yes
        state: enabled
        zone: drop
      loop:
        - ssh
        - http
        - https

  handlers:
    - name: restart sshd
      ansible.builtin.systemd:
        name: sshd
        state: restarted
```

---

## Referências

- **CIS Benchmarks**: https://www.cisecurity.org/benchmark/red_hat_linux
- **Red Hat Security Guide**: https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/security_hardening/
- **NIST SP 800-123**: Guide to General Server Security
- **Blog do autor**: redesheterogeneas.blogspot.com

---

> **Autor:** Paulo Evaristo  
> **Baseado em:** Experiência real com RHEL/CentOS no TJBA  
> **Ambiente:** Servidores corporativos com Apache, PostgreSQL, Zabbix 7.4.4  
> **Playbooks associados:** /home/paulo/playbooks-monitoração/

# Troubleshooting Linux - Guia Prático

> Baseado em experiência real com servidores RHEL/CentOS em produção no Tribunal de Justiça da Bahia (TJBA).
> Ferramentas: RHEL 8/9, Zabbix 7.4.4, htop 3.4.1, RHSM Subscription Manager.

## Sumário

1. [Fluxo de Diagnóstico](#fluxo-de-diagnóstico)
2. [Problemas Comuns em RHEL/CentOS](#problemas-comuns-em-rhelcentos)
3. [RHSM/Subscription Manager Troubleshooting](#rhsmsubscription-manager-troubleshooting)
4. [Diagnóstico de Performance](#diagnóstico-de-performance)
5. [Análise de Logs do Sistema](#análise-de-logs-do-sistema)
6. [Problemas de Rede](#problemas-de-rede)
7. [SELinux Troubleshooting](#selinux-troubleshooting)
8. [Boot Problems e Recovery](#boot-problems-e-recovery)
9. [Filesystem Corruption e Repair](#filesystem-corruption-e-repair)
10. [Troubleshooting de NFS e Montagens](#troubleshooting-de-nfs-e-montagens)
11. [Comandos Essenciais e Boas Práticas](#comandos-essenciais-e-boas-práticas)

---

## Fluxo de Diagnóstico

```mermaid
flowchart TD
    A[Problema Reportado] --> B{Qual sintoma?}
    B -->|Servidor lento| C[Check Performance]
    B -->|Serviço indisponível| D[Check Logs + Status]
    B -->|Sem conectividade| E[Check Rede + Firewall]
    B -->|Erro de permissão| F[Check SELinux + FS]
    B -->|Nao boota| G[Check Boot/Recovery]

    C --> C1[CPU: htop, top, mpstat]
    C --> C2[Memória: free, vmstat]
    C --> C3[Swap: swapon -s]
    C --> C4[Disco: df -h, iostat]
    C1 --> C5{CPU > 80%?}
    C2 --> C6{Mem > 85%?}
    C3 --> C7{Swap > 50%?}
    C4 --> C8{Disk > 90%?}
    C5 -->|Sim| C9[Identificar processo top]
    C6 -->|Sim| C10[Verificar OOM killer + swap]
    C7 -->|Sim| C11[Memória insuficiente]
    C8 -->|Sim| C12[Limpeza emergencial]

    D --> D1[journalctl -xe]
    D --> D2[systemctl status serviço]
    D --> D3[/var/log/messages]
    D1 --> D4[Analisar mensagens de erro]

    E --> E1[ping/gateway]
    E --> E2[firewall-cmd --list-all]
    E --> E3[nmcli con show]
    E1 --> E5{Rota default?}

    F --> F1[getenforce]
    F --> F2[ausearch -m avc]
    F --> F3[dmesg | grep denied]
    F1 -->|Enforcing| F4[Analisar avcs]

    G --> G1[Check GRUB]
    G --> G2[Single user mode]
    G --> G3[Rescue mode]
```

---

## Problemas Comuns em RHEL/CentOS

### 1. Repositórios e Pacotes

**Problema:** `yum update` falha com erros de repo.

```bash
# Verificar repos habilitados
yum repolist all

# Limpar cache
yum clean all
rm -rf /var/cache/yum/*

# Reconstruir cache
yum makecache

# Se persistir, verificar conectividade com CDN
curl -I https://cdn.redhat.com
```

**Problema:** Dependências quebradas.

```bash
# Verificar dependências
yum check

# Corrigir automaticamente
yum update --skip-broken

# Forçar reinstalação de pacote problemático
yum reinstall <pacote>
```

### 2. Serviços Systemd

**Problema:** Serviço não inicia.

```bash
# Verificar status detalhado
systemctl status <serviço> -l --no-pager

# Verificar journal do serviço
journalctl -u <serviço> -n 50 --no-pager

# Verificar dependências
systemctl list-dependencies <serviço>

# Verificar se está masked
systemctl list-unit-files | grep <serviço>
```

### 3. Limite de Arquivos Abertos

**Problema:** "Too many open files" em aplicações.

```bash
# Verificar limites atuais
ulimit -n

# Verificar limite do processo
cat /proc/<PID>/limits | grep "open files"

# Alterar no systemd
systemctl edit <serviço>
# Adicionar:
# [Service]
# LimitNOFILE=65536

# Verificar globalmente
cat /etc/security/limits.conf
```

---

## RHSM/Subscription Manager Troubleshooting

### Problemas Comuns

**1. Certificado expirado ou inválido:**

```bash
# Verificar status da assinatura
subscription-manager status

# Verificar data de expiração
subscription-manager list --consumed

# Remover assinatura antiga
subscription-manager remove --all

# Registrar novamente
subscription-manager register --username=<user> --password=<pass>
subscription-manager attach --auto
```

**2. Conexão com CDN do Red Hat:**

```bash
# Testar conectividade
curl -v https://cdn.redhat.com

# Verificar proxy configurado
cat /etc/rhsm/rhsm.conf | grep proxy

# Verificar DNS
host cdn.redhat.com

# Forçar refresh
subscription-manager refresh
```

**3. Erro de SSL:**

```bash
# Verificar certificados CA
ls -la /etc/rhsm/ca/

# Reimportar certificado
subscription-manager clean
subscription-manager register --force
```

### Comandos Úteis

```bash
# Listar produtos instalados
subscription-manager list --installed

# Listar assinaturas disponíveis
subscription-manager list --available

# Ver historico de registro
subscription-manager facts --list

# Verificar versão do RHSM
subscription-manager version
```

---

## Diagnóstico de Performance

### CPU

**Threshold:** CPU > 80% aciona alerta nos playbooks.

```bash
# Visão geral em tempo real
htop
top

# Uso por core
mpstat -P ALL 2 5

# Processos mais intensivos
ps aux --sort=-%cpu | head -20

# Média de carga vs CPUs
cat /proc/loadavg
nproc

# Identificar CPU steal (VM)
top -b -n1 | grep "%steal"
```

**Sinais de alerta:**
- Load average consistentemente acima do número de cores
- Alto percentual de I/O wait (indicando problema de disco)
- Alto steal time (ambiente virtualizado sobrecarregado)
- Zombie processes acumulados

### Memória

**Threshold:** Memória > 85% aciona alerta nos playbooks.

```bash
# Visão geral
free -h
free -m

# Detalhado
cat /proc/meminfo

# Top consumidores
ps aux --sort=-%mem | head -20

# Verificar OOM killer
dmesg | grep -i "out of memory"
journalctl -k | grep -i "oom"

# Slab memory (kernel)
slabtop -s c
```

**Sinais de alerta:**
- Uso persistente acima de 85%
- Swap crescente mesmo com memória disponível
- OOM killer ativando (verificar dmesg)
- Processos sendo mortos pelo kernel

### Swap

**Threshold:** Swap > 50% aciona alerta nos playbooks.

```bash
# Verificar uso de swap
swapon --show
free -h

# Prioridade de swap
cat /proc/sys/vm/swappiness

# Processos usando swap
for file in /proc/*/status ; do 
    awk '/VmSwap|Name/{printf $2 " " $3}END{ print ""}' $file 2>/dev/null
done | sort -k2 -n -r | head -10

# Cache page inspection
vfs_cache_pressure
cat /proc/sys/vm/vfs_cache_pressure
```

**Interpretação:**
- Swap > 50% indica que a memória RAM está severamente pressionada
- Swappiness alto em servidores de banco de dados pode causar swap prematuro
- Para servidores de banco, considere swappiness=1 ou 10

### Disco

**Threshold:** Disco > 90% aciona alerta nos playbooks.

```bash
# Uso de disco
df -h
df -h --output=target,pcent | tail -n +2

# I/O por dispositivo
iostat -xz 2 5

# I/O por processo
iotop -oP

# Identificar arquivos grandes
du -sh /* 2>/dev/null | sort -rh | head -20
find / -type f -size +1G -exec ls -lh {} \; 2>/dev/null

# Inodes
df -i

# Verificar arquivos abertos (deletados mas não liberados)
lsof +L1
```

**Sinais de alerta:**
- Utilização > 90% (threshold crítico)
- I/O wait alto no mpstat
- Inodes esgotados (df -i)
- Arquivos deletados mas retidos por processos (lsof +L1)

---

## Análise de Logs do Sistema

### Journalctl

```bash
# Últimas entradas do sistema
journalctl -n 100 --no-pager

# Seguir log em tempo real
journalctl -f

# Logs do boot atual
journalctl -b

# Logs do boot anterior
journalctl -b -1

# Por serviço
journalctl -u httpd -n 50 --no-pager

# Por prioridade
journalctl -p err -b

# Por intervalo de tempo
journalctl --since "2024-01-01 00:00:00" --until "2024-01-02 00:00:00"

# Filtrar por PID
journalctl _PID=1234

# Exportar para análise
journalctl -b --no-pager > /tmp/logs_boot_atual.txt
```

### /var/log

```bash
# Principais logs
ls -la /var/log/messages*
ls -la /var/log/secure*
ls -la /var/log/cron*
ls -la /var/log/dmesg*

# Log de autenticação
grep "Failed password" /var/log/secure | tail -20

# Log de sudo
grep "sudo" /var/log/secure | tail -20

# Log de kernel
dmesg | tail -50
dmesg --level=err,warn
```

---

## Problemas de Rede

### Connectivity Check

```bash
# Teste básico de conectividade
ping -c 4 8.8.8.8
ping -c 4 google.com

# Rota padrão
ip route show default
route -n

# Verificar interfaces
ip addr show
nmcli device status

# DNS resolution
host google.com
nslookup google.com
dig google.com

# Portas abertas
ss -tulpn
netstat -tulpn
```

### Firewalld

```bash
# Status
firewall-cmd --state
systemctl status firewalld

# Zonas
firewall-cmd --get-active-zones
firewall-cmd --list-all
firewall-cmd --zone=public --list-all

# Regras
firewall-cmd --list-rich-rules

# Adicionar porta/serviço
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --reload

# Logging de pacotes rejeitados
firewall-cmd --set-log-denied=all
journalctl -k -f | grep -i DENIED

# Troubleshooting de conectividade bloqueada
# 1. Desabilitar firewall temporariamente (nunca em produção)
# 2. Verificar regras rich
# 3. Verificar logs de deny
```

### nmtui/nmcli

```bash
# Interface interativa
nmtui

# Gerenciar conexões
nmcli connection show
nmcli device status

# Modificar conexão via CLI
nmcli connection modify eth0 ipv4.addresses 192.168.1.100/24
nmcli connection modify eth0 ipv4.gateway 192.168.1.1
nmcli connection modify eth0 ipv4.dns 8.8.8.8
nmcli connection modify eth0 ipv4.method manual
nmcli connection up eth0

# Troubleshooting NetworkManager
systemctl status NetworkManager
journalctl -u NetworkManager -n 50 --no-pager
```

---

## SELinux Troubleshooting

### Diagnóstico Rápido

```bash
# Status
getenforce
sestatus

# Modos
setenforce 0  # Permissive (apenas log)
setenforce 1  # Enforcing (bloqueia)

# Log de negações
ausearch -m avc -ts recent
ausearch -m avc --start today

# Log no audit.log
grep denied /var/log/audit/audit.log | tail -20

# Usar journalctl para AVC
journalctl -k | grep denied
journalctl -k | grep AVC
```

### Resolução de Problemas

```bash
# 1. Identificar o contexto incorreto
ls -Z /caminho/do/arquivo

# 2. Verificar contexto esperado
seinfo -t | grep httpd
semanage fcontext -l | grep /var/www

# 3. Corrigir contexto
restorecon -Rv /caminho/
chcon -t httpd_sys_content_t /caminho/arquivo

# 4. Gerar política a partir do log
audit2allow -w -a
audit2allow -a -M meu_politica
semodule -i meu_politica.pp

# 5. Booleans (mais seguro que desabilitar SELinux)
getsebool -a | grep httpd
setsebool -P httpd_can_network_connect on
```

### Boas Práticas

- **NUNCA** desabilite SELinux em produção
- Use `semanage boolean` antes de criar módulos customizados
- Prefira `restorecon` a `chcon` (muda contexto de forma persistente)
- Documente qualquer política customizada adicionada
- No TJBA, usamos SELinux enforcing com políticas bem definidas para Apache e PostgreSQL

---

## Boot Problems e Recovery

### GRUB Recovery

```bash
# No boot, entrar no GRUB e editar entrada:
# 1. Pressionar 'e' na entrada do kernel
# 2. Adicionar ao final da linha linux:
#    systemd.unit=rescue.target
#    ou
#    1 (runlevel 1 - single user)
# 3. Ctrl+X para bootar

# Single user mode com senha de root
# Adicionar: rd.break enforcing=0
# Montar / em rw:
# mount -o remount,rw /sysroot
# chroot /sysroot
```

### Rescue Mode via ISO/DVD

```bash
# Bootar com RHEL ISO
# Selecionar "Troubleshooting" -> "Rescue a Red Hat Enterprise Linux system"
# 1. chroot /mnt/sysimage
# 2. Reinstalar GRUB
grub2-install /dev/sda
grub2-mkconfig -o /boot/grub2/grub.cfg
# 3. Reconstruir initramfs
dracut -f
```

### Problemas Comuns de Boot

```bash
# Kernel panic - verificar hardware ou módulo
# Boot com init=/bin/bash
mount -o remount,rw /
# Verificar /etc/fstab
# Comentar entradas problemáticas

# Filesystem check no boot
# Forçar fsck na próxima reboot
touch /forcefsck

# Verificar logs do boot anterior
journalctl -b -1
```

---

## Filesystem Corruption e Repair

### Diagnóstico

```bash
# Verificar erros no syslog
grep -i error /var/log/messages | grep -i filesystem

# Verificar mount options
mount | grep -E "ext4|xfs"

# SMART status do disco
smartctl -a /dev/sda
smartctl -H /dev/sda

# Bad blocks (read-only)
badblocks -sv /dev/sda1
```

### Reparo

```bash
# XFS (recomendado para RHEL 8+)
# Reparo requer filesystem desmontado
umount /dev/sda1
xfs_repair -n /dev/sda1  # Modo dry-run
xfs_repair /dev/sda1     # Reparo real

# ext4
umount /dev/sda1
fsck.ext4 -n /dev/sda1   # Modo dry-run
fsck.ext4 -y /dev/sda1   # Reparo automático

# Forçar fsck na inicialização
# Para ext4:
tune2fs -c 1 /dev/sda1
# Remover depois:
tune2fs -c -1 /dev/sda1
```

### Prevenção

- Monitorar SMART com Zabbix (playbooks de monitoração)
- Log rotate configurado para evitar /var/log cheio
- Threshold de disco a 90% para alerta preventivo
- Backup regular de /etc e dados críticos

---

## Troubleshooting de NFS e Montagens

### Diagnóstico

```bash
# Verificar montagens NFS
mount -t nfs,nfs4
showmount -e <server_nfs>

# Performance NFS
nfsstat -s  # Server
nfsstat -c  # Client

# Latência de rede
ping -c 10 <server_nfs>

# Verificar se NFS está respondendo
rpcinfo -p <server_nfs>
```

### Problemas Comuns

```bash
# 1. Montagem travando (hard mount)
# Sintoma: ls trava no diretório montado
# Solução: usar soft mount ou intr
mount -t nfs -o soft,intr,timeo=30,retrans=3 server:/path /mnt

# 2. Permissão negada
# Verificar /etc/exports no server
# Verificar squash (root_squash, no_root_squash)
# Reexportar:
exportfs -ra

# 3. Mount pendurado (stale NFS handle)
# Matar processos usando o mount
fuser -km /mnt/nfs
umount -f /mnt/nfs

# 4. NFS versão incompatível
mount -t nfs -o vers=4.2 server:/path /mnt
mount -t nfs -o vers=3 server:/path /mnt
```

### Troubleshooting de Montagens Locais

```bash
# Verificar /etc/fstab
cat /etc/fstab

# Montar baseado no fstab
mount -a

# Verificar UUID dos dispositivos
blkid
lsblk -f

# Montagem com opções específicas
mount -o noexec,nosuid,nodev /dev/sda1 /mnt
```

---

## Comandos Essenciais e Boas Práticas

### Kit de Sobrevivência RHEL

```bash
# Diagnóstico inicial
systemctl list-units --failed
journalctl -p 3 -b
df -h | grep -v tmpfs
free -h
uptime
dmesg --level=err,warn

# Análise de processos
ps auxf
pstree
lsof
strace -p <PID>

# Ferramentas de rede
ss -tulpn
nmap localhost
tcpdump -i any port 80

# Ferramentas de disco
du -sh /*
df -i
lsof +L1
```

### Boas Práticas

1. **Documente tudo**: Cada troubleshooting deve gerar um registro
2. **Mude uma coisa por vez**: Evite alterar múltiplas variáveis simultaneamente
3. **Tenha um rollback**: Sempre saiba como voltar atrás
4. **Use screen/tmux**: Sessões persistem mesmo com queda de conexão
5. **Log de tudo**: scripts com output para /var/log/meuscript.log
6. **Automatize diagnósticos comuns**: scripts reutilizáveis (veja shellscripts.md)

### Thresholds dos Playbooks de Monitoração

| Recurso   | Threshold Crítico | Ação |
|-----------|-------------------|------|
| Memória   | > 85%             | Alerta, verificar OOM |
| Swap      | > 50%             | Alerta, verificar memória |
| Disco     | > 90%             | Limpeza emergencial |
| CPU       | > 80%             | Identificar processo |

### Referência Rápida de Logs

| Log                | Conteúdo                          | Comando Rápido              |
|--------------------|-----------------------------------|-----------------------------|
| /var/log/messages  | Mensagens gerais do sistema       | tail -f /var/log/messages   |
| /var/log/secure    | Autenticações e sudo              | grep -i "failed" /var/log/secure |
| /var/log/audit/audit.log | SELinux e auditoria         | ausearch -m avc             |
| /var/log/dmesg     | Mensagens do kernel               | dmesg --level=err           |
| /var/log/httpd/    | Logs do Apache                    | tail -f /var/log/httpd/error_log |
| /var/log/maillog   | Logs de email                     | tail -f /var/log/maillog    |
| journalctl         | Logs centralizados (systemd)      | journalctl -u serviço -f    |

---

> **Autor:** Paulo Evaristo  
> **Baseado em:** Experiência real com RHEL/CentOS no TJBA  
> **Blog:** redesheterogeneas.blogspot.com  
> **Playbooks de referência:** /home/paulo/playbooks-monitoração/

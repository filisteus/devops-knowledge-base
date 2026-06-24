# Shell Scripting para Automação Linux

> Técnicas, padrões e exemplos práticos de automação com shell script,
> baseados em playbooks Ansible reais utilizados em produção no TJBA.

## Sumário

1. [Padrões e Boas Práticas](#padrões-e-boas-práticas)
2. [Scripts de Monitoramento](#scripts-de-monitoramento)
3. [Scripts de Backup](#scripts-de-backup)
4. [Scripts de Limpeza de Disco](#scripts-de-limpeza-de-disco)
5. [Health Checks](#health-checks)
6. [Log Rotation](#log-rotation)
7. [Integração com Ansible](#integração-com-ansible)
8. [Integração com Cron](#integração-com-cron)
9. [Hardening de Scripts](#hardening-de-scripts)

---

## Padrões e Boas Práticas

### Estrutura Padrão de Script

```bash
#!/usr/bin/env bash
#
# Nome: check_server.sh
# Descrição: Coleta métricas do servidor e registra log
# Autor: Paulo Evaristo <paulo@example.com>
# Data: 2024-01-01
# Uso: ./check_server.sh [--verbose] [--output <arquivo>]
#
# Variáveis de ambiente esperadas:
#   LOG_DIR - diretorio de logs (default: /var/log/scripts)
#   THRESHOLD_MEM - threshold de memória (default: 85)
#   THRESHOLD_DISK - threshold de disco (default: 90)

set -euo pipefail
IFS=$'\n\t'

# === CONSTANTES ===
readonly SCRIPT_NAME=$(basename "$0")
readonly SCRIPT_DIR=$(dirname "$(readlink -f "$0")")
readonly VERSION="1.0.0"
readonly LOG_DIR="${LOG_DIR:-/var/log/scripts}"
readonly THRESHOLD_MEM="${THRESHOLD_MEM:-85}"
readonly THRESHOLD_DISK="${THRESHOLD_DISK:-90}"
readonly THRESHOLD_SWAP="${THRESHOLD_SWAP:-50}"
readonly THRESHOLD_CPU="${THRESHOLD_CPU:-80}"

# === FUNCOES ===

# Log com timestamp
log() {
    local level="$1"
    shift
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [${level}] ${*}" | tee -a "${LOG_FILE}"
}

# Tratamento de erros
error_handler() {
    local line=$1
    local cmd=$2
    log "ERROR" "Falha na linha ${line}: ${cmd}"
    exit 1
}

trap 'error_handler ${LINENO} "$BASH_COMMAND"' ERR

# === MAIN ===
main() {
    # Inicialização
    mkdir -p "${LOG_DIR}"
    readonly LOG_FILE="${LOG_DIR}/${SCRIPT_NAME%.sh}_$(date +%Y%m%d).log"
    
    log "INFO" "Iniciando ${SCRIPT_NAME} v${VERSION}"
    
    # ... lógica principal ...
    
    log "INFO" "Script finalizado com sucesso"
}

main "$@"
```

### Padrões Usados nos Playbooks Ansible

Os playbooks da pasta `playbooks-monitoração` seguem estes padrões:

1. **Variáveis sempre com default**: Uso de `{{ variável | default(valor) }}`
2. **Facts do Ansible**: Uso de `ansible_facts.memtotal_mb` em vez de comandos shell
3. **Registro em arquivo local**: `lineinfile` para persistir dados
4. **Thresholds consistentes**: Memória 85%, Swap 50%, Disco 90%, CPU 80%
5. **Relatório formatado**: Output claro com emojis para status visual
6. **Idempotência**: Scripts e playbooks podem rodar múltiplas vezes sem efeito colateral

```bash
# Exemplo: Função que imita o padrao de coleta do playbook check_apache_health.yml
collect_metrics() {
    # Memória
    local total_mem=$(free -m | awk '/^Mem:/{print $2}')
    local free_mem=$(free -m | awk '/^Mem:/{print $4}')
    local used_mem_pct=$(echo "scale=2; (${total_mem} - ${free_mem}) * 100 / ${total_mem}" | bc)
    
    # Swap (com tratamento para swap = 0)
    local total_swap=$(free -m | awk '/^Swap:/{print $2}')
    local free_swap=$(free -m | awk '/^Swap:/{print $4}')
    local used_swap_pct=0
    if [ "${total_swap}" -gt 0 ]; then
        used_swap_pct=$(echo "scale=2; (${total_swap} - ${free_swap}) * 100 / ${total_swap}" | bc)
    fi
    
    # Disco
    local disk_usage=$(df -h / | awk 'NR==2 {print $5}' | tr -d '%')
    
    # Relatório
    echo "=== RELATORIO DO SERVIDOR $(hostname) ==="
    echo "Data: $(date '+%Y-%m-%d %H:%M:%S')"
    echo ""
    
    if (( $(echo "${used_mem_pct} > ${THRESHOLD_MEM}" | bc -l) )); then
        echo "MEMÓRIA: ${used_mem_pct}% - ALERTA (threshold: ${THRESHOLD_MEM}%)"
    else
        echo "MEMÓRIA: ${used_mem_pct}% - OK"
    fi
    
    if (( $(echo "${used_swap_pct} > ${THRESHOLD_SWAP}" | bc -l) )); then
        echo "SWAP: ${used_swap_pct}% - ALERTA (threshold: ${THRESHOLD_SWAP}%)"
    else
        echo "SWAP: ${used_swap_pct}% - OK"
    fi
    
    if [ "${disk_usage}" -gt "${THRESHOLD_DISK}" ]; then
        echo "DISCO: ${disk_usage}% - ALERTA (threshold: ${THRESHOLD_DISK}%)"
    else
        echo "DISCO: ${disk_usage}% - OK"
    fi
}
```

---

## Scripts de Monitoramento

### Coleta de Métricas do Servidor

```bash
#!/usr/bin/env bash
# collect_metrics.sh - Coleta métricas do servidor e registra em log
set -euo pipefail

readonly LOG_DIR="${LOG_DIR:-/var/log/metrics}"
readonly THRESHOLD_MEM=85
readonly THRESHOLD_SWAP=50
readonly THRESHOLD_DISK=90
readonly THRESHOLD_CPU=80

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

check_memory() {
    local total=$(free -m | awk '/^Mem:/{print $2}')
    local used=$(free -m | awk '/^Mem:/{print $3}')
    local pct=$(( used * 100 / total ))
    echo "MEM:${pct}"
    [ "${pct}" -gt "${THRESHOLD_MEM}" ] && return 1 || return 0
}

check_swap() {
    local total=$(free -m | awk '/^Swap:/{print $2}')
    if [ "${total}" -eq 0 ]; then
        echo "SWAP:0"
        return 0
    fi
    local used=$(free -m | awk '/^Swap:/{print $3}')
    local pct=$(( used * 100 / total ))
    echo "SWAP:${pct}"
    [ "${pct}" -gt "${THRESHOLD_SWAP}" ] && return 1 || return 0
}

check_disk() {
    local pct=$(df -h / | awk 'NR==2 {print $5}' | tr -d '%')
    echo "DISK:${pct}"
    [ "${pct}" -gt "${THRESHOLD_DISK}" ] && return 1 || return 0
}

check_cpu() {
    local idle=$(top -bn1 | grep "Cpu(s)" | awk '{print $8}' | cut -d. -f1)
    local used=$(( 100 - idle ))
    echo "CPU:${used}"
    [ "${used}" -gt "${THRESHOLD_CPU}" ] && return 1 || return 0
}

check_httpd() {
    if systemctl is-active --quiet httpd; then
        echo "HTTPD:active"
        return 0
    else
        echo "HTTPD:inactive"
        return 1
    fi
}

check_connectivity() {
    local targets=("google.com" "github.com")
    local results=""
    for target in "${targets[@]}"; do
        if ping -c 1 -W 2 "${target}" &>/dev/null; then
            results+="${target}:OK "
        else
            results+="${target}:FAIL "
        fi
    done
    echo "NET:${results}"
}

main() {
    mkdir -p "${LOG_DIR}"
    local logfile="${LOG_DIR}/metrics_$(hostname -s)_$(date +%Y%m%d).log"
    
    log "INFO: Iniciando coleta de métricas" >> "${logfile}"
    
    local status=0
    
    check_memory >> "${logfile}"  2>&1 || status=1
    check_swap >> "${logfile}"    2>&1 || status=1
    check_disk >> "${logfile}"    2>&1 || status=1
    check_cpu >> "${logfile}"     2>&1 || status=1
    check_httpd >> "${logfile}"   2>&1 || status=1
    check_connectivity >> "${logfile}" 2>&1
    
    log "INFO: Coleta finalizada (status=${status})" >> "${logfile}"
    
    # Se houve alertas, registrar no log do sistema
    if [ "${status}" -ne 0 ]; then
        logger -t "collect_metrics" "ALERTA: Threshold excedido em $(hostname)"
    fi
    
    return ${status}
}

main "$@"
```

### Monitoramento de Serviço Apache (baseado em check_apache_health.yml)

```bash
#!/usr/bin/env bash
# check_apache.sh - Health check do Apache (padrao playbook)
set -euo pipefail

readonly LOG_FILE="/var/log/apache_health.log"
readonly URL="http://localhost/server-status?auto"
readonly THRESHOLD_CPU_PER_CHILD=5  # % CPU por processo filho

check_apache_status() {
    if ! systemctl is-active --quiet httpd; then
        echo "$(date) - CRITICAL: httpd nao esta rodando" >> "${LOG_FILE}"
        systemctl restart httpd 2>/dev/null && echo "$(date) - INFO: httpd reiniciado" >> "${LOG_FILE}"
        return 1
    fi
    
    # Verificar se esta respondendo
    if curl -sf -o /dev/null "http://localhost/"; then
        echo "$(date) - OK: Apache respondendo na porta 80" >> "${LOG_FILE}"
    else
        echo "$(date) - WARN: Apache nao responde na porta 80" >> "${LOG_FILE}"
    fi
    
    # Metrics do mod_status
    if curl -sf "${URL}" > /tmp/apache_status.tmp; then
        local total_accesses=$(grep "Total Accesses:" /tmp/apache_status.tmp | awk '{print $3}')
        local total_kb=$(grep "Total kBytes:" /tmp/apache_status.tmp | awk '{print $3}')
        local cpu_load=$(grep "CPULoad:" /tmp/apache_status.tmp | awk '{print $2}')
        local uptime=$(grep "Uptime:" /tmp/apache_status.tmp | awk '{print $2}')
        
        echo "$(date) - METRICS: Accesses=${total_accesses}, KB=${total_kb}, CPU=${cpu_load}, Uptime=${uptime}s" >> "${LOG_FILE}"
    fi
}

check_process_count() {
    local proc_count=$(pgrep -c httpd)
    local max_clients=$(grep -c "^ServerLimit\|^MaxRequestWorkers\|^MaxClients" /etc/httpd/conf/httpd.conf 2>/dev/null | head -1 || echo 256)
    
    echo "$(date) - PROCESSOS: ${proc_count} ativos de ${max_clients} max" >> "${LOG_FILE}"
    
    if [ "${proc_count}" -gt "$(( max_clients * 90 / 100 ))" ]; then
        echo "$(date) - ALERTA: Atingindo limite de processos Apache (${proc_count}/${max_clients})" >> "${LOG_FILE}"
        return 1
    fi
}

main() {
    check_apache_status
    check_process_count
}

main "$@"
```

---

## Scripts de Backup

### Backup de Arquivos Críticos (baseado em backup_files.yml)

```bash
#!/usr/bin/env bash
# backup_critical.sh - Backup de arquivos críticos
set -euo pipefail

readonly BACKUP_BASE="/backup"
readonly RETENTION_DAYS=30
readonly PATHS=("/etc" "/var/log" "/opt/applications")
readonly EXCLUDE=("*.tmp" "*.log" "cache/*")

create_backup() {
    local date_dir="${BACKUP_BASE}/$(date +%Y%m%d)"
    mkdir -p "${date_dir}"
    
    for path in "${PATHS[@]}"; do
        if [ ! -d "${path}" ]; then
            echo "AVISO: ${path} nao existe, pulando"
            continue
        fi
        
        local basename=$(basename "${path}")
        local archive="${date_dir}/${basename}_$(date +%s).tar.gz"
        
        # Construir exclude pattern
        local exclude_args=()
        for pattern in "${EXCLUDE[@]}"; do
            exclude_args+=(--exclude="${pattern}")
        done
        
        echo "Compactando ${path} -> ${archive}"
        tar -czf "${archive}" "${exclude_args[@]}" -C "$(dirname "${path}")" "${basename}" 2>/dev/null
        
        local size=$(du -h "${archive}" | cut -f1)
        echo "Backup criado: ${archive} (${size})"
    done
}

cleanup_old_backups() {
    echo "Removendo backups com mais de ${RETENTION_DAYS} dias..."
    find "${BACKUP_BASE}" -type f -name "*.tar.gz" -mtime +"${RETENTION_DAYS}" -delete
    find "${BACKUP_BASE}" -type d -empty -delete 2>/dev/null
}

main() {
    echo "=== INICIO DO BACKUP: $(date) ==="
    create_backup
    cleanup_old_backups
    echo "=== BACKUP FINALIZADO: $(date) ==="
}

main "$@"
```

### Backup com Rotação e Notificação

```bash
#!/usr/bin/env bash
# backup_rotate.sh - Backup com rotação e notificação por email
set -euo pipefail

readonly BACKUP_DIR="/backup"
readonly DB_NAME="meu_banco"
readonly DB_USER="postgres"
readonly RETENTION_DAYS=30
readonly ALERT_EMAIL="admin@example.com"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

notify() {
    local subject="$1"
    local body="$2"
    echo "${body}" | mail -s "${subject}" "${ALERT_EMAIL}" 2>/dev/null || true
}

backup_postgres() {
    local dump_file="${BACKUP_DIR}/postgres_${DB_NAME}_$(date +%Y%m%d_%H%M%S).sql.gz"
    
    pg_dump -U "${DB_USER}" "${DB_NAME}" 2>/dev/null | gzip > "${dump_file}"
    local size=$(du -h "${dump_file}" | cut -f1)
    
    log "Backup PostgreSQL: ${dump_file} (${size})"
    echo "${dump_file}"
}

backup_directory() {
    local src="$1"
    local dest="${BACKUP_DIR}/$(basename "${src}")_$(date +%Y%m%d_%H%M%S).tar.gz"
    
    tar -czf "${dest}" -C "$(dirname "${src}")" "$(basename "${src}")" 2>/dev/null
    local size=$(du -h "${dest}" | cut -f1)
    
    log "Backup diretorio: ${dest} (${size})"
    echo "${dest}"
}

rotate_backups() {
    local deleted=$(find "${BACKUP_DIR}" -name "*.gz" -o -name "*.tar.gz" -mtime +"${RETENTION_DAYS}" | wc -l)
    find "${BACKUP_DIR}" -name "*.gz" -o -name "*.tar.gz" -mtime +"${RETENTION_DAYS}" -delete
    log "Backups removidos: ${deleted} arquivos com mais de ${RETENTION_DAYS} dias"
}

main() {
    log "Iniciando rotina de backup"
    
    backup_postgres
    backup_directory "/etc"
    backup_directory "/opt/applications"
    rotate_backups
    
    log "Rotina de backup concluida"
}

main "$@"
```

---

## Scripts de Limpeza de Disco

### Limpeza Automatizada (baseado em disk_cleanup.yml)

```bash
#!/usr/bin/env bash
# disk_cleanup.sh - Limpeza de espaco em disco
set -euo pipefail

readonly LOG_DAYS=30
readonly TMP_DAYS=7
readonly LOG_FILE="/var/log/disk_cleanup.log"
readonly THRESHOLD_ALERT=90

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" | tee -a "${LOG_FILE}"
}

get_disk_usage() {
    df -h / | awk 'NR==2 {print $5}' | tr -d '%'
}

clean_old_logs() {
    log "Removendo logs com mais de ${LOG_DAYS} dias em /var/log..."
    local count=0
    
    # Logs rotacionados (.gz, .1, .2, etc)
    count=$(find /var/log -type f \( -name "*.log.*" -o -name "*.gz" \) -mtime +"${LOG_DAYS}" | wc -l)
    find /var/log -type f \( -name "*.log.*" -o -name "*.gz" \) -mtime +"${LOG_DAYS}" -delete 2>/dev/null
    
    log "Logs removidos: ${count}"
    return "${count}"
}

clean_temp_files() {
    log "Removendo arquivos temporarios com mais de ${TMP_DAYS} dias..."
    
    local count=0
    for dir in /tmp /var/tmp; do
        count=$(( count + $(find "${dir}" -type f -mtime +"${TMP_DAYS}" | wc -l) ))
        find "${dir}" -type f -mtime +"${TMP_DAYS}" -delete 2>/dev/null
    done
    
    log "Arquivos temp removidos: ${count}"
    return "${count}"
}

clean_package_cache() {
    if command -v yum &>/dev/null; then
        log "Limpando cache yum..."
        yum clean all 2>/dev/null
    fi
    
    if command -v apt-get &>/dev/null; then
        log "Limpando cache apt..."
        apt-get autoclean -y 2>/dev/null
        apt-get autoremove -y 2>/dev/null
    fi
}

clean_journal() {
    log "Limpando journalctl com mais de ${LOG_DAYS} dias..."
    journalctl --vacuum-time="${LOG_DAYS}d" 2>/dev/null
}

main() {
    local before=$(get_disk_usage)
    log "Uso de disco ANTES: ${before}%"
    
    if [ "${before}" -lt "${THRESHOLD_ALERT}" ]; then
        log "Uso normal (${before}%), limpeza preventiva prosseguindo"
    else
        log "ALERTA: Uso acima de ${THRESHOLD_ALERT}%, acionando limpeza emergencial"
    fi
    
    clean_old_logs
    clean_temp_files
    clean_package_cache
    clean_journal
    
    local after=$(get_disk_usage)
    log "Uso de disco DEPOIS: ${after}%"
    
    if [ "${after}" -gt "${THRESHOLD_ALERT}" ]; then
        log "CRITICO: Mesmo apos limpeza, uso ainda esta em ${after}%"
        log "Sugestao: Verificar arquivos grandes com: find / -type f -size +1G"
    fi
    
    log "Limpeza concluida (${before}% -> ${after}%)"
}

main "$@"
```

### Identificador de Arquivos Grandes

```bash
#!/usr/bin/env bash
# find_large_files.sh - Encontra arquivos e diretorios grandes
set -euo pipefail

readonly SIZE_THRESHOLD="${1:-1G}"

echo "=== Top 20 Diretorios ==="
du -h /* 2>/dev/null | sort -rh | head -20

echo ""
echo "=== Top 20 Arquivos > ${SIZE_THRESHOLD} ==="
find / -xdev -type f -size "+${SIZE_THRESHOLD}" -exec ls -lh {} \; 2>/dev/null | sort -rh -k5 | head -20

echo ""
echo "=== Arquivos Deletados Mas Retidos por Processos ==="
lsof +L1 2>/dev/null | awk '{print $1, $2, $7, $8, $9, $10}' | sort -k4 -rh | head -10

echo ""
echo "=== Inodes em / ==="
df -i /
```

---

## Health Checks

### Health Check Completo do Servidor

```bash
#!/usr/bin/env bash
# health_check.sh - Health check completo
set -euo pipefail

readonly RED='\033[0;31m'
readonly GREEN='\033[0;32m'
readonly YELLOW='\033[1;33m'
readonly NC='\033[0m'

check() {
    local name="$1"
    local result="$2"
    local status="$3"
    
    if [ "${status}" -eq 0 ]; then
        echo -e "${GREEN}[OK]${NC} ${name}: ${result}"
    elif [ "${status}" -eq 1 ]; then
        echo -e "${YELLOW}[WARN]${NC} ${name}: ${result}"
    else
        echo -e "${RED}[FAIL]${NC} ${name}: ${result}"
    fi
}

# Uptime
uptime_seconds=$(awk '{print $1}' /proc/uptime | cut -d. -f1)
days=$(( uptime_seconds / 86400 ))
uptime_msg="${days} dias"
[ "${days}" -gt 30 ] && check "Uptime" "${uptime_msg}" 1 || check "Uptime" "${uptime_msg}" 0

# CPU Load
load=$(awk '{print $1}' /proc/loadavg)
cpus=$(nproc)
check "CPU Load" "load=${load}, cpus=${cpus}" $(echo "${load} > ${cpus} * 0.8" | bc -l 2>/dev/null && echo 1 || echo 0)

# Memória
mem_used=$(free -m | awk '/^Mem:/{printf "%.0f", $3/$2*100}')
[ "${mem_used}" -gt 85 ] && status=2 || [ "${mem_used}" -gt 70 ] && status=1 || status=0
check "Memória" "${mem_used}%" "${status}"

# Disco
disk_used=$(df -h / | awk 'NR==2 {print $5}' | tr -d '%')
[ "${disk_used}" -gt 90 ] && status=2 || [ "${disk_used}" -gt 80 ] && status=1 || status=0
check "Disco /" "${disk_used}%" "${status}"

# Serviços críticos
for service in httpd postgresql sshd; do
    if systemctl is-active --quiet "${service}" 2>/dev/null; then
        check "${service}" "rodando" 0
    else
        check "${service}" "parado" 2
    fi
done

# Conectividade
for host in google.com; do
    if ping -c 1 -W 2 "${host}" &>/dev/null; then
        check "Rede (${host})" "acessivel" 0
    else
        check "Rede (${host})" "INACESSIVEL" 2
    fi
done

# SELinux
selinux_mode=$(getenforce 2>/dev/null || echo "Disabled")
if [ "${selinux_mode}" = "Enforcing" ]; then
    check "SELinux" "${selinux_mode}" 0
elif [ "${selinux_mode}" = "Permissive" ]; then
    check "SELinux" "${selinux_mode} (modo permissivo!)" 1
else
    check "SELinux" "${selinux_mode}" 1
fi
```

---

## Log Rotation

### Script de Log Rotation Customizado

```bash
#!/usr/bin/env bash
# custom_logrotate.sh - Log rotation com compressão e retenção
set -euo pipefail

readonly LOG_DIR="${1:-/var/log/myapp}"
readonly RETENTION_DAYS="${2:-30}"
readonly MAX_SIZE="${3:-100M}"

rotate_logs() {
    local logfile="$1"
    
    if [ ! -f "${logfile}" ]; then
        return 0
    fi
    
    local size=$(stat -c%s "${logfile}" 2>/dev/null || echo 0)
    local max_bytes=$(echo "${MAX_SIZE}" | sed 's/M/*1024*1024/;s/G/*1024*1024*1024/' | bc)
    
    if [ "${size}" -lt "${max_bytes}" ]; then
        return 0
    fi
    
    local timestamp=$(date +%Y%m%d_%H%M%S)
    local rotated="${logfile}.${timestamp}"
    
    cp "${logfile}" "${rotated}"
    : > "${logfile}"  # Truncar o arquivo original
    
    gzip -f "${rotated}"
    
    echo "$(date): Rotacionado: ${logfile} -> ${rotated}.gz"
}

main() {
    if [ ! -d "${LOG_DIR}" ]; then
        echo "Erro: Diretorio ${LOG_DIR} nao existe"
        exit 1
    fi
    
    # Rotacionar todos os .log no diretorio
    find "${LOG_DIR}" -name "*.log" -type f | while read -r logfile; do
        rotate_logs "${logfile}"
    done
    
    # Limpar logs antigos
    find "${LOG_DIR}" -name "*.gz" -mtime +"${RETENTION_DAYS}" -delete
    
    echo "Log rotation concluido em ${LOG_DIR}"
}

main "$@"
```

### Configuração logrotate

```ini
# /etc/logrotate.d/myapp
/var/log/myapp/*.log {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
    sharedscripts
    postrotate
        systemctl reload myapp 2>/dev/null || true
    endscript
}
```

---

## Integração com Ansible

### Executando Scripts via Ansible

```yaml
---
- name: Executar script de coleta de métricas
  hosts: all
  become: yes
  tasks:
    - name: Copiar script para o servidor
      ansible.builtin.copy:
        src: collect_metrics.sh
        dest: /usr/local/bin/collect_metrics.sh
        mode: '0755'
        owner: root
        group: root

    - name: Executar script
      ansible.builtin.command: /usr/local/bin/collect_metrics.sh
      register: script_output
      changed_when: false
      failed_when: script_output.rc != 0 and script_output.rc != 1

    - name: Exibir output do script
      ansible.builtin.debug:
        var: script_output.stdout_lines
```

### Template de Script para Ansible

```bash
#!/usr/bin/env bash
# Template para scripts usados com Ansible
# Variáveis sao injetadas via template Jinja2

set -euo pipefail

# Variáveis do Ansible template
LOG_DIR="{{ log_dir | default('/var/log/scripts') }}"
THRESHOLD_MEM="{{ threshold_mem | default(85) }}"
THRESHOLD_DISK="{{ threshold_disk | default(90) }}"

# Variáveis do inventario
HOSTNAME="{{ inventory_hostname }}"
ENVIRONMENT="{{ environment | default('production') }}"

# Logging com formato consistente
log() {
    local level="$1"
    shift
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [${HOSTNAME}] [${level}] $*"
}
```

---

## Integração com Cron

### Instalação via Ansible

```yaml
---
- name: Configurar scripts no cron
  hosts: all
  become: yes
  vars:
    cron_jobs:
      - name: "Coleta de métricas"
        job: "/usr/local/bin/collect_metrics.sh"
        minute: "*/5"
        hour: "*"
      - name: "Limpeza de disco"
        job: "/usr/local/bin/disk_cleanup.sh"
        minute: "0"
        hour: "2"
      - name: "Backup diario"
        job: "/usr/local/bin/backup_critical.sh"
        minute: "0"
        hour: "3"

  tasks:
    - name: Copiar scripts
      ansible.builtin.copy:
        src: "{{ item.job | basename }}"
        dest: "{{ item.job }}"
        mode: '0755'
      loop: "{{ cron_jobs }}"

    - name: Adicionar ao crontab
      ansible.builtin.cron:
        name: "{{ item.name }}"
        job: "{{ item.job }} >> /var/log/{{ item.job | basename }}.log 2>&1"
        minute: "{{ item.minute }}"
        hour: "{{ item.hour }}"
        user: root
      loop: "{{ cron_jobs }}"
```

### Exemplo de Crontab Manual

```bash
# /etc/crontab
# MIN HOUR DOM MON DOW USER  COMMAND

# Coleta de métricas a cada 5 minutos
*/5 * * * * root /usr/local/bin/collect_metrics.sh >> /var/log/collect_metrics.log 2>&1

# Limpeza de disco as 2h da manha
0 2 * * * root /usr/local/bin/disk_cleanup.sh >> /var/log/disk_cleanup.log 2>&1

# Backup diario as 3h da manha
0 3 * * * root /usr/local/bin/backup_critical.sh >> /var/log/backup_critical.log 2>&1

# Health check a cada hora
0 * * * * root /usr/local/bin/health_check.sh | mail -s "Health Check Report" admin@example.com
```

---

## Hardening de Scripts

### Checklist de Segurança

```bash
# 1. Shebang explicito
#!/usr/bin/env bash  # Bom (portavel)
#!/bin/bash            # Aceitavel

# 2. Modo rigoroso
set -euo pipefail
IFS=$'\n\t'

# 3. Variáveis sempre com aspas
# RUIM:
rm -rf $USER_DIR
# BOM:
rm -rf "${USER_DIR}"

# 4. Validar parametros
if [ $# -lt 1 ]; then
    echo "Uso: ${0} <diretorio>"
    exit 1
fi

# 5. Sanitizar entrada
input="$1"
case "${input}" in
    *[!a-zA-Z0-9/_\-]*)
        echo "Caractere invalido no parametro"
        exit 1
        ;;
esac

# 6. Evitar eval
# RUIM:
eval "result=\$$var_name"
# BOM:
result="${!var_name}"

# 7. Caminhos absolutos para comandos
readonly LS="/usr/bin/ls"
readonly RM="/usr/bin/rm"

# 8. Trap para limpeza
cleanup() {
    rm -f /tmp/meu_arquivo_temporario_*
}
trap cleanup EXIT

# 9. Permissoes minimas
# Diretorios: 755
# Arquivos: 644
# Scripts: 755
umask 022

# 10. Nao usar sudo dentro de scripts
# Ruim: sudo systemctl restart httpd
# Bom: documentar que o script precisa de root
if [ "$(id -u)" -ne 0 ]; then
    echo "Este script precisa ser executado como root"
    exit 1
fi
```

### Verificação de Integridade dos Scripts

```bash
#!/usr/bin/env bash
# verify_scripts.sh - Verifica integridade e seguranca dos scripts
set -euo pipefail

check_script() {
    local script="$1"
    local issues=0
    
    echo "Verificando: ${script}"
    
    # Verificar shebang
    if ! head -1 "${script}" | grep -q "^#!/"; then
        echo "  [ISSUE] Sem shebang"
        issues=$((issues + 1))
    fi
    
    # Verificar modo rigoroso
    if ! head -20 "${script}" | grep -q "set -e"; then
        echo "  [ISSUE] Sem 'set -e'"
        issues=$((issues + 1))
    fi
    
    # Verificar uso de eval
    if grep -n "eval " "${script}" 2>/dev/null; then
        echo "  [ISSUE] Uso de eval (potencialmente perigoso)"
        issues=$((issues + 1))
    fi
    
    # Verificar shellcheck (se disponivel)
    if command -v shellcheck &>/dev/null; then
        local shellcheck_issues=$(shellcheck --severity=error "${script}" 2>&1 | wc -l)
        if [ "${shellcheck_issues}" -gt 0 ]; then
            echo "  [ISSUE] ${shellcheck_issues} problemas no shellcheck"
            issues=$((issues + 1))
        fi
    fi
    
    if [ "${issues}" -eq 0 ]; then
        echo "  [OK] Script parece seguro"
    fi
    echo ""
}

main() {
    local dir="${1:-/usr/local/bin}"
    
    find "${dir}" -type f -executable | while read -r script; do
        if file "${script}" | grep -q "shell script"; then
            check_script "${script}"
        fi
    done
}

main "$@"
```

---

> **Autor:** Paulo Evaristo  
> **Baseado em:** Playbooks reais em /home/paulo/playbooks-monitoração/  
> **Ferramentas:** RHEL 8/9, Ansible, Zabbix 7.4.4  
> **Blog:** redesheterogeneas.blogspot.com

# WordPress com GitLab CI

## Visão Geral

Pipeline automatizada para deploy de WordPress usando Docker Compose, com build, deploy, backup e restauração automatizados. Baseado nos artigos do blog [redesheterogeneas.blogspot.com](https://redesheterogeneas.blogspot.com) sobre Docker + WordPress e na experiência real de automação de deploys.

## Pipeline Completo de Deploy WordPress com Docker Compose

### Estrutura do Projeto

```
wordpress-gitlab-ci/
├── .gitlab-ci.yml
├── docker-compose.yml
├── docker-compose.prod.yml
├── Dockerfile
├── nginx/
│   └── default.conf
├── php/
│   ├── uploads.ini
│   └── wp-config-docker.php
├── scripts/
│   ├── backup.sh
│   └── restore.sh
├── themes/
│   └── custom-theme/
├── plugins/
│   └── custom-plugin/
└── README.md
```

### .gitlab-ci.yml

```yaml
# .gitlab-ci.yml
# Pipeline de deploy WordPress com Docker Compose
# Inspirado nos artigos do blog redesheterogeneas.blogspot.com

stages:
  - validate
  - build
  - deploy-dev
  - deploy-prod
  - backup

variables:
  # Docker
  DOCKER_HOST: tcp://docker:2375
  DOCKER_TLS_CERTDIR: ""
  CI_REGISTRY_IMAGE: ${CI_REGISTRY}/wordpress/site
  
  # WordPress
  WP_TITLE: "Meu Site"
  WP_URL: "https://example.com"
  WP_ADMIN_USER: "admin"
  WP_ADMIN_EMAIL: "admin@example.com"
  
  # Docker Compose
  COMPOSE_PROJECT_NAME: "wordpress-site"
  COMPOSE_FILE: "docker-compose.yml"
  
  # Backup
  BACKUP_RETENTION_DAYS: "30"
  BACKUP_S3_BUCKET: "s3://wordpress-backups"

cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - themes/node_modules/
    - plugins/vendor/

before_script:
  - echo "Pipeline WordPress iniciado para ${CI_COMMIT_REF_NAME}"

# ============================================
# STAGE: Validate
# ============================================

validate-docker-compose:
  stage: validate
  image:
    name: docker/compose:latest
    entrypoint: [""]
  script:
    - docker-compose config
    - docker-compose -f docker-compose.prod.yml config
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop" || $CI_COMMIT_BRANCH == "main"'

validate-wordpress:
  stage: validate
  image: php:8.2-cli
  script:
    # Validar sintaxe PHP dos temas/plugins customizados
    - find themes/ plugins/ -name "*.php" -exec php -l {} \;
    # Verificar se wp-config tem as constantes obrigatorias
    - grep -q "WP_HOME" php/wp-config-docker.php
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop" || $CI_COMMIT_BRANCH == "main"'

# ============================================
# STAGE: Build
# ============================================

build-docker:
  stage: build
  image: docker:latest
  services:
    - docker:dind
  script:
    - docker login -u ${CI_REGISTRY_USER} -p ${CI_REGISTRY_PASSWORD} ${CI_REGISTRY}
    - docker build -t ${CI_REGISTRY_IMAGE}:${CI_COMMIT_SHORT_SHA} .
    - docker tag ${CI_REGISTRY_IMAGE}:${CI_COMMIT_SHORT_SHA} ${CI_REGISTRY_IMAGE}:latest
    - docker push ${CI_REGISTRY_IMAGE}:${CI_COMMIT_SHORT_SHA}
    - docker push ${CI_REGISTRY_IMAGE}:latest
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop" || $CI_COMMIT_BRANCH == "main"'

# ============================================
# STAGE: Deploy - Desenvolvimento
# ============================================

deploy-dev:
  stage: deploy-dev
  image: alpine:latest
  before_script:
    - apk add --no-cache openssh-client docker-compose
    - eval $(ssh-agent -s)
    - echo "${SSH_PRIVATE_KEY_DEV}" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh && chmod 700 ~/.ssh
  script:
    - ssh -o StrictHostKeyChecking=no user@dev-server "
        cd /opt/wordpress &&
        docker login -u ${CI_REGISTRY_USER} -p ${CI_REGISTRY_PASSWORD} ${CI_REGISTRY} &&
        docker-compose pull &&
        docker-compose up -d --remove-orphans &&
        docker system prune -f
      "
  environment:
    name: dev
    url: https://dev.example.com
  only:
    - develop
  needs: ["build-docker", "validate-wordpress"]

# ============================================
# STAGE: Deploy - Produção
# ============================================

deploy-prod:
  stage: deploy-prod
  image: alpine:latest
  before_script:
    - apk add --no-cache openssh-client docker-compose
    - eval $(ssh-agent -s)
    - echo "${SSH_PRIVATE_KEY_PROD}" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh && chmod 700 ~/.ssh
  script:
    # Backup automático antes do deploy
    - scp scripts/backup.sh user@prod-server:/tmp/
    - ssh user@prod-server "bash /tmp/backup.sh pre-deploy"
    
    # Deploy
    - ssh -o StrictHostKeyChecking=no user@prod-server "
        cd /opt/wordpress &&
        docker login -u ${CI_REGISTRY_USER} -p ${CI_REGISTRY_PASSWORD} ${CI_REGISTRY} &&
        docker-compose -f docker-compose.yml -f docker-compose.prod.yml pull &&
        docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d --remove-orphans &&
        docker system prune -f
      "
    
    # Health check
    - sleep 10
    - curl -f https://example.com/wp-json/ || exit 1
  environment:
    name: production
    url: https://example.com
  when: manual
  only:
    - main
  needs: ["build-docker"]

# ============================================
# STAGE: Backup
# ============================================

backup-automático:
  stage: backup
  image:
    name: amazon/aws-cli:latest
    entrypoint: [""]
  before_script:
    - apk add --no-cache openssh-client mysql-client
    - eval $(ssh-agent -s)
    - echo "${SSH_PRIVATE_KEY_PROD}" | tr -d '\r' | ssh-add -
  script:
    # Backup do banco de dados
    - ssh user@prod-server "
        docker exec \$(docker ps -f name=db -q) mysqldump \
          --single-transaction \
          -u \${DB_USER} -p\${DB_PASSWORD} wordpress > /tmp/wordpress-db.sql
      "
    
    # Backup dos arquivos (uploads + plugins + themes)
    - ssh user@prod-server "
        tar -czf /tmp/wordpress-files-\$(date +%Y%m%d_%H%M%S).tar.gz \
          -C /opt/wordpress/wp-content uploads/ plugins/ themes/
      "
    
    # Enviar para S3
    - scp user@prod-server:/tmp/wordpress-db.sql /tmp/
    - aws s3 cp /tmp/wordpress-db.sql ${BACKUP_S3_BUCKET}/db/wordpress-$(date +%Y%m%d_%H%M%S).sql
    - aws s3 cp /tmp/wordpress-files-*.tar.gz ${BACKUP_S3_BUCKET}/files/
    
    # Limpeza local
    - ssh user@prod-server "rm -f /tmp/wordpress-db.sql /tmp/wordpress-files-*.tar.gz"
    - rm -f /tmp/wordpress-db.sql /tmp/wordpress-files-*.tar.gz
    
    # Rotação de backups (remover backups mais antigos que RETENTION_DAYS)
    - aws s3 ls ${BACKUP_S3_BUCKET}/db/ | while read -r line; do
        date=\$(echo \$line | awk '{print \$1" "\$2}');
        days=\$(( (\$(date +%s) - \$(date -d "\$date" +%s)) / 86400 ));
        if [ \$days -gt ${BACKUP_RETENTION_DAYS} ]; then
          file=\$(echo \$line | awk '{print \$4}');
          aws s3 rm ${BACKUP_S3_BUCKET}/db/\$file;
        fi;
      done
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
    - if: '$CI_PIPELINE_SOURCE == "schedule"'  # Backup agendado
  when: always
```

## Docker Compose para WordPress

### docker-compose.yml

```yaml
version: '3.8'

services:
  wordpress:
    image: wordpress:6.4-php8.2-apache
    container_name: wordpress
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: ${DB_USER:-wordpress}
      WORDPRESS_DB_PASSWORD: ${DB_PASSWORD:-senha_segura}
      WORDPRESS_DB_NAME: wordpress
      WORDPRESS_TABLE_PREFIX: wp_
      WORDPRESS_CONFIG_EXTRA: |
        define('WP_HOME', '${WP_URL}');
        define('WP_SITEURL', '${WP_URL}');
        define('WP_DEBUG', false);
        define('WP_POST_REVISIONS', 3);
        define('DISABLE_WP_CRON', true);
        define('WP_MEMORY_LIMIT', '256M');
        define('WP_MAX_MEMORY_LIMIT', '512M');
        define('FORCE_SSL_ADMIN', true);
    volumes:
      - wp-content:/var/www/html/wp-content
      - ./php/uploads.ini:/usr/local/etc/php/conf.d/uploads.ini
      - ./themes:/var/www/html/wp-content/themes:ro
      - ./plugins:/var/www/html/wp-content/plugins:ro
    depends_on:
      - db
    networks:
      - wordpress-net
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/wp-json/"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  db:
    image: mariadb:10.11
    container_name: wordpress-db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-root_senha_segura}
      MYSQL_DATABASE: wordpress
      MYSQL_USER: ${DB_USER:-wordpress}
      MYSQL_PASSWORD: ${DB_PASSWORD:-senha_segura}
    volumes:
      - db-data:/var/lib/mysql
      - ./scripts/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - wordpress-net
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  nginx:
    image: nginx:alpine
    container_name: wordpress-nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
      - wp-content:/var/www/html/wp-content:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - wordpress
    networks:
      - wordpress-net

  redis:
    image: redis:7-alpine
    container_name: wordpress-redis
    restart: unless-stopped
    command: redis-server --requirepass ${REDIS_PASSWORD:-redis_senha}
    volumes:
      - redis-data:/data
    networks:
      - wordpress-net

volumes:
  wp-content:
  db-data:
  redis-data:

networks:
  wordpress-net:
    driver: bridge
```

### docker-compose.prod.yml (Sobrescrita para Produção)

```yaml
version: '3.8'

services:
  wordpress:
    restart: always
    ports:
      - "127.0.0.1:8080:80"  # Apenas localhost, Nginx faz proxy
    environment:
      WORDPRESS_CONFIG_EXTRA: |
        define('WP_HOME', '${WP_URL}');
        define('WP_SITEURL', '${WP_URL}');
        define('WP_DEBUG', false);
        define('WP_DEBUG_LOG', false);
        define('WP_DEBUG_DISPLAY', false);
        define('WP_POST_REVISIONS', 2);
        define('DISABLE_WP_CRON', true);
        define('WP_MEMORY_LIMIT', '512M');
        define('FORCE_SSL_ADMIN', true);
        define('DISALLOW_FILE_EDIT', true);
        define('AUTOMATIC_UPDATER_DISABLED', true);
        define('WP_AUTO_UPDATE_CORE', false);
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  db:
    restart: always
    deploy:
      resources:
        limits:
          memory: 2G
        reservations:
          memory: 1G
    volumes:
      - /data/wordpress/mysql:/var/lib/mysql
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  nginx:
    restart: always
    volumes:
      - /data/wordpress/wp-content:/var/www/html/wp-content:ro
      - /etc/letsencrypt:/etc/nginx/ssl:ro
```

### nginx/default.conf

```nginx
upstream wordpress_backend {
    server wordpress:80;
    keepalive 32;
}

server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name example.com www.example.com;

    ssl_certificate /etc/nginx/ssl/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/live/example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    root /var/www/html;
    index index.php;

    # Cache de arquivos estáticos
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|svg|woff|woff2)$ {
        expires 30d;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # Proxy para WordPress
    location / {
        proxy_pass http://wordpress_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_buffering on;
        proxy_buffer_size 4k;
        proxy_buffers 8 4k;
    }

    # Admin com proteção extra
    location /wp-admin {
        proxy_pass http://wordpress_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Rate limiting
        limit_req zone=admin burst=5 nodelay;
        limit_conn admin_per_ip 3;
    }

    # XML-RPC (bloqueado para seguranca)
    location /xmlrpc.php {
        deny all;
        return 403;
    }

    access_log /var/log/nginx/wordpress_access.log;
    error_log /var/log/nginx/wordpress_error.log;
}
```

## Configuração de Banco de Dados

### scripts/init.sql

```sql
-- Configuração inicial do banco WordPress
CREATE DATABASE IF NOT EXISTS wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Usuario com acesso apenas do container WordPress
CREATE USER IF NOT EXISTS 'wordpress'@'%' IDENTIFIED BY 'senha_segura';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'%';
FLUSH PRIVILEGES;

-- Performance tuning
SET GLOBAL innodb_buffer_pool_size = 1G;
SET GLOBAL innodb_log_file_size = 256M;
SET GLOBAL innodb_flush_log_at_trx_commit = 2;
SET GLOBAL max_allowed_packet = 64M;
SET GLOBAL query_cache_size = 0;
SET GLOBAL query_cache_type = 0;
```

### php/uploads.ini

```ini
upload_max_filesize = 64M
post_max_size = 64M
max_execution_time = 300
max_input_time = 300
memory_limit = 256M
```

## Backup e Restauração Automatizados

### scripts/backup.sh

```bash
#!/bin/bash
# Script de backup automatizado para WordPress Docker Compose
# Compatível com CI/CD e execução manual

set -euo pipefail

# Configurações
BACKUP_DIR="/backup/wordpress"
RETENTION_DAYS="${BACKUP_RETENTION_DAYS:-30}"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
LOG_FILE="${BACKUP_DIR}/backup_${TIMESTAMP}.log"

# Cores para output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

log() {
    echo -e "${GREEN}[$(date '+%Y-%m-%d %H:%M:%S')]${NC} $1" | tee -a "$LOG_FILE"
}

error() {
    echo -e "${RED}[ERROR]${NC} $1" | tee -a "$LOG_FILE"
    exit 1
}

warning() {
    echo -e "${YELLOW}[WARN]${NC} $1" | tee -a "$LOG_FILE"
}

# Criar diretórios
mkdir -p "${BACKUP_DIR}"/{db,files,logs}

log "Iniciando backup WordPress..."

# 1. Backup do Banco de Dados
log "Realizando dump do banco de dados..."
DB_CONTAINER=$(docker ps -q -f name=db)

if [ -z "$DB_CONTAINER" ]; then
    error "Container do banco de dados nao encontrado"
fi

DB_USER="${DB_USER:-wordpress}"
DB_PASSWORD="${DB_PASSWORD:-senha_segura}"
DB_NAME="wordpress"

docker exec "$DB_CONTAINER" mysqldump \
    --single-transaction \
    --quick \
    --lock-tables=false \
    -u "$DB_USER" \
    -p"$DB_PASSWORD" \
    "$DB_NAME" | gzip > "${BACKUP_DIR}/db/wordpress_db_${TIMESTAMP}.sql.gz"

if [ $? -eq 0 ]; then
    log "Backup do banco concluido: wordpress_db_${TIMESTAMP}.sql.gz"
else
    error "Falha no backup do banco de dados"
fi

# 2. Backup dos Arquivos (uploads, plugins, themes)
log "Realizando backup dos arquivos..."
WP_VOLUME=$(docker volume inspect wordpress_wp-content -f '{{.Mountpoint}}')

if [ -d "$WP_VOLUME" ]; then
    tar -czf "${BACKUP_DIR}/files/wordpress_files_${TIMESTAMP}.tar.gz" \
        -C "$WP_VOLUME" \
        uploads/ plugins/ themes/
    log "Backup de arquivos concluido: wordpress_files_${TIMESTAMP}.tar.gz"
else
    warning "Volume wp-content nao encontrado, pulando backup de arquivos"
fi

# 3. Backup da Configuração
log "Realizando backup das configurações..."
tar -czf "${BACKUP_DIR}/files/wordpress_config_${TIMESTAMP}.tar.gz" \
    docker-compose.yml \
    docker-compose.prod.yml \
    nginx/ \
    php/ \
    scripts/

# 4. Verificar integridade do backup
log "Verificando integridade dos backups..."
for file in "${BACKUP_DIR}/db/"*.sql.gz "${BACKUP_DIR}/files/"*.tar.gz; do
    if [ -f "$file" ]; then
        gunzip -t "$file" 2>/dev/null || tar -tzf "$file" > /dev/null 2>&1
        if [ $? -eq 0 ]; then
            log "Integridade OK: $(basename $file)"
        else
            warning "Falha na verificação de integridade: $(basename $file)"
        fi
    fi
done

# 5. Rotação (remover backups antigos)
log "Removendo backups com mais de ${RETENTION_DAYS} dias..."
find "${BACKUP_DIR}/db/" -name "*.sql.gz" -mtime +${RETENTION_DAYS} -delete
find "${BACKUP_DIR}/files/" -name "*.tar.gz" -mtime +${RETENTION_DAYS} -delete

# 6. Criar symlink para o último backup
ln -sf "wordpress_db_${TIMESTAMP}.sql.gz" "${BACKUP_DIR}/db/latest.sql.gz"
ln -sf "wordpress_files_${TIMESTAMP}.tar.gz" "${BACKUP_DIR}/files/latest.tar.gz"

log "Backup concluido com sucesso!"
log "Tamanho total: $(du -sh ${BACKUP_DIR} | cut -f1)"
```

### scripts/restore.sh

```bash
#!/bin/bash
# Script de restauração WordPress Docker Compose
set -euo pipefail

RESTORE_DIR="${1:-/backup/wordpress}"
TIMESTAMP="${2:-latest}"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1"
}

log "Iniciando restauração do WordPress..."
log "Diretorio: ${RESTORE_DIR}"
log "Timestamp: ${TIMESTAMP}"

# 1. Desligar serviços
log "Parando containers..."
docker-compose down

# 2. Restaurar banco de dados
log "Restaurando banco de dados..."
if [ "$TIMESTAMP" = "latest" ]; then
    DB_BACKUP="${RESTORE_DIR}/db/latest.sql.gz"
else
    DB_BACKUP="${RESTORE_DIR}/db/wordpress_db_${TIMESTAMP}.sql.gz"
fi

gunzip < "$DB_BACKUP" | docker exec -i $(docker ps -q -f name=db) mysql \
    -u "${DB_USER}" -p"${DB_PASSWORD}" wordpress

# 3. Restaurar arquivos
log "Restaurando arquivos..."
if [ "$TIMESTAMP" = "latest" ]; then
    FILES_BACKUP="${RESTORE_DIR}/files/latest.tar.gz"
else
    FILES_BACKUP="${RESTORE_DIR}/files/wordpress_files_${TIMESTAMP}.tar.gz"
fi

WP_VOLUME=$(docker volume inspect wordpress_wp-content -f '{{.Mountpoint}}')
tar -xzf "$FILES_BACKUP" -C "$WP_VOLUME"

# 4. Reiniciar serviços
log "Iniciando containers..."
docker-compose up -d

# 5. Health check
sleep 10
curl -f http://localhost/wp-json/ && log "Restauração concluida com sucesso!" || log "Aguardando WordPress inicializar..."
```

## Otimizações de Performance

### Redis Cache para WordPress

Adicione estas constantes no `wp-config.php`:

```php
// wp-config.php (adicionar apos as constantes padrao)
define('WP_REDIS_HOST', 'redis');
define('WP_REDIS_PORT', 6379);
define('WP_REDIS_PASSWORD', 'redis_senha');
define('WP_REDIS_DATABASE', 0);
define('WP_REDIS_TIMEOUT', 1);
define('WP_REDIS_READ_TIMEOUT', 1);
define('WP_CACHE', true);
```

### Otimização de Imagens

```yaml
# Adicionar ao docker-compose.yml
services:
  # ... outros serviços
  smush:
    image: webserver:latest
    container_name: wordpress-smush
    command: wp smush directory /var/www/html/wp-content/uploads/
    volumes:
      - wp-content:/var/www/html/wp-content:ro
    deploy:
      replicas: 0  # Executar manualmente quando necessario
```

## Segurança

### .gitlab-ci.yml - Segurança Extra

```yaml
seguranca-scan:
  stage: test
  image: aquasec/trivy:latest
  script:
    # Escanear imagem Docker
    - trivy image ${CI_REGISTRY_IMAGE}:${CI_COMMIT_SHORT_SHA}
    
    # Escanear dependencias PHP
    - trivy fs --severity HIGH,CRITICAL .
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

### Recomendações de Segurança

1. **Forçar SSL**: Configuração HTTPS no Nginx com Let's Encrypt
2. **Bloquear xmlrpc.php**: Evita ataques de força bruta
3. **Limitar tentativas de login**: Plugin Limit Login Attempts ou waf
4. **Desabilitar edição de arquivos**: `DISALLOW_FILE_EDIT = true`
5. **Atualizações automáticas desabilitadas**: Controlar via CI/CD
6. **Firewall**: Configurar no docker-compose.prod.yml apenas portas necessárias
7. **Backup criptografado**: Usar GPG ou S3 Server-Side Encryption

## Referências

- Blog: [redesheterogeneas.blogspot.com](https://redesheterogeneas.blogspot.com) - Artigos sobre Docker + WordPress
- Documentação oficial WordPress Docker: https://hub.docker.com/_/wordpress
- GitLab CI/CD para WordPress: https://docs.gitlab.com/ee/ci/examples/

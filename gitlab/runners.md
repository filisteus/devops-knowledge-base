# GitLab Runners

## Visão Geral

GitLab Runner é um agente leve que executa jobs de CI/CD. Ele pode ser instalado em diversos ambientes e configurado com diferentes executors para atender às necessidades do pipeline.

Baseado na experiência real de operação de runners no Tribunal de Justiça da Bahia (TJBA), onde gerenciamos uma frota de runners compartilhados e específicos para projetos de monitoração, automação e infraestrutura.

## Instalação

### Linux (Ubuntu/Debian)

```bash
# Adicionar repositório oficial
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash

# Instalar
sudo apt-get install -y gitlab-runner

# Verificar versão
sudo gitlab-runner --version
```

### Linux (RHEL/CentOS/Rocky)

```bash
# Adicionar repositório
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.rpm.sh" | sudo bash

# Instalar
sudo dnf install -y gitlab-runner

# Habilitar e iniciar serviço
sudo systemctl enable gitlab-runner
sudo systemctl start gitlab-runner
```

### Docker

```bash
# Executar runner em container Docker
docker run -d --name gitlab-runner \
  --restart always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /srv/gitlab-runner/config:/etc/gitlab-runner \
  gitlab/gitlab-runner:latest
```

### Kubernetes (Helm)

```bash
helm repo add gitlab https://charts.gitlab.io
helm repo update

helm upgrade --install gitlab-runner gitlab/gitlab-runner \
  --namespace gitlab-runner --create-namespace \
  --set gitlabUrl=https://gitlab.com \
  --set runnerRegistrationToken=REGISTRATION_TOKEN \
  --set runners.executor=kubernetes \
  --set rbac.create=true
```

## Tipos de Runners

### 1. Shared Runners (Compartilhados)

Disponíveis para todos os projetos do grupo ou instância.

```bash
# Registrar runner compartilhado na instância
sudo gitlab-runner register \
  --non-interactive \
  --url "https://gitlab.tjba.gov.br" \
  --registration-token "TOKEN_GLOBAL" \
  --executor "docker" \
  --docker-image "alpine:latest" \
  --description "Shared Runner - Docker" \
  --tag-list "shared,docker,linux" \
  --run-untagged="true" \
  --locked="false"
```

**Uso no TJBA**: Runners compartilhados para pipelines de projetos de monitoração que não exigem ambientes específicos.

### 2. Specific Runners (Específicos)

Vinculados a um projeto específico.

```bash
# Registrar runner específico para um projeto
sudo gitlab-runner register \
  --non-interactive \
  --url "https://gitlab.tjba.gov.br" \
  --registration-token "TOKEN_DO_PROJETO" \
  --executor "shell" \
  --description "Runner Específico - Deploy WP" \
  --tag-list "specific,deploy,wordpress" \
  --locked="true"
```

**Uso no TJBA**: Runners específicos para jobs de deploy que precisam acessar servidores específicos ou ambientes com credenciais restritas.

### 3. Group Runners (Grupo)

Disponíveis para todos os projetos dentro de um grupo.

```bash
# Registrar runner de grupo
sudo gitlab-runner register \
  --non-interactive \
  --url "https://gitlab.com" \
  --registration-token "TOKEN_DO_GRUPO" \
  --executor "docker" \
  --docker-image "ubuntu:22.04" \
  --description "Group Runner - DevOps" \
  --tag-list "group,devops,linux"
```

## Executors

### 1. Shell Executor

Executa jobs diretamente no shell do sistema operacional.

```yaml
# config.toml
[[runners]]
  name = "shell-runner"
  url = "https://gitlab.example.com"
  token = "TOKEN"
  executor = "shell"
  [runners.custom_build_dir]
  [runners.shell]
    # Comandos executados no bash da máquina host
```

**Vantagens**: Maior performance, sem overhead de container.
**Desvantagens**: Ambientes não isolados.

```bash
# Registro
sudo gitlab-runner register \
  --non-interactive \
  --url "https://gitlab.internal" \
  --registration-token "TOKEN" \
  --executor "shell" \
  --description "Shell Runner" \
  --tag-list "shell,ansible,terraform"
```

### 2. Docker Executor

Executa jobs em containers Docker. O executor mais comum e recomendado.

```yaml
[[runners]]
  name = "docker-runner"
  url = "https://gitlab.example.com"
  token = "TOKEN"
  executor = "docker"
  [runners.docker]
    image = "alpine:latest"
    privileged = true
    volumes = ["/cache", "/var/run/docker.sock:/var/run/docker.sock"]
    shm_size = 0
    allowed_images = ["alpine:*", "ubuntu:*", "centos:*"]
```

**Vantagens**: Isolamento completo, ambientes reproduzíveis.
**Desvantagens**: Overhead de inicialização do container.

```yaml
# .gitlab-ci.yml usando Docker executor
build:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker build -t myapp .
    - docker push myapp
```

### 3. Kubernetes Executor

Executa jobs como pods no Kubernetes. Ideal para auto-scaling.

```yaml
[[runners]]
  name = "k8s-runner"
  url = "https://gitlab.example.com"
  token = "TOKEN"
  executor = "kubernetes"
  [runners.kubernetes]
    host = "https://k8s-api.example.com:6443"
    namespace = "gitlab-runner"
    service_account = "gitlab-runner"
    namespace_overwrite_allowed = "ci-*"
    bearer_token = "BEARER_TOKEN"
    ca_file = "/etc/ssl/certs/k8s-ca.crt"
    [[runners.kubernetes.volumes]]
      name = "docker-socket"
      host_path = "/var/run/docker.sock"
      mount_path = "/var/run/docker.sock"
```

**Vantagens**: Auto-scaling nativo, isolamento, sem gerenciamento de VMs.
**Desvantagens**: Latência de inicialização do pod.

## Configuração de Runners para CI/CD

### config.toml Completo

```toml
concurrent = 4  # Número máximo de jobs simultâneos
check_interval = 3

[[runners]]
  name = "tjba-docker-runner"
  url = "https://gitlab.tjba.gov.br"
  token = "TOKEN_AQUI"
  executor = "docker"
  limit = 4
  output_limit = 4096
  environment = ["DOCKER_HOST=tcp://docker:2375"]
  pre_clone_script = "echo 'Runner ready'"
  pre_build_script = "apt-get update -qq"
  post_build_script = "echo 'Cleanup done'"
  
  [runners.docker]
    image = "ubuntu:22.04"
    privileged = true
    volumes = [
      "/cache",
      "/var/run/docker.sock:/var/run/docker.sock",
      "/builds:/builds:rw"
    ]
    shm_size = 2147483648  # 2GB
    allowed_images = ["*"]
    allowed_services = ["*"]
    pull_policy = "if-not-present"
    
  [runners.cache]
    Type = "s3"
    Path = "runner-cache"
    Shared = true
    [runners.cache.s3]
      ServerAddress = "s3.amazonaws.com"
      AccessKey = "AWS_ACCESS_KEY"
      SecretKey = "AWS_SECRET_KEY"
      BucketName = "gitlab-runner-cache"
      Insecure = false
```

### Tags e Automação

```yaml
# .gitlab-ci.yml usando tags para selecionar runners
stages:
  - build
  - test
  - deploy

build-job:
  stage: build
  tags:
    - docker
    - linux
  script:
    - echo "Building..."

deploy-prod:
  stage: deploy
  tags:
    - shell
    - production
  only:
    - main
  script:
    - ansible-playbook deploy.yml
```

## Integração com Kubernetes para Auto-Scaling

### Configuração Helm com Auto-Scaling

```yaml
# values.yaml para Helm Chart do GitLab Runner
gitlabUrl: https://gitlab.internal
runnerRegistrationToken: "REG_TOKEN"
rbac:
  create: true
  serviceAccountName: gitlab-runner

runners:
  config: |
    [[runners]]
      executor = "kubernetes"
      [runners.kubernetes]
        namespace = "{{.Release.Namespace}}"
        image = "ubuntu:22.04"
        cpu_limit = "1"
        cpu_request = "500m"
        memory_limit = "2Gi"
        memory_request = "1Gi"
        service_account = "gitlab-runner"
        poll_timeout = 600
        helper_image = "gitlab/gitlab-runner-helper:x86_64-latest"

metrics:
  enabled: true
  port: 9252
  serviceMonitor:
    enabled: true
    namespace: monitoring

nodeSelector:
  role: ci-runner

tolerations:
  - key: "ci-only"
    operator: "Exists"
    effect: "NoSchedule"
```

### Kubernetes Runner com Auto-Scaling Baseado em Fila

```yaml
# values.yaml com auto-scaling
gitlabUrl: https://gitlab.com
runnerRegistrationToken: "TOKEN"

runner:
  config: |
    [[runners]]
      executor = "kubernetes"
      [runners.kubernetes]
        namespace = "gitlab-runner"
        poll_timeout = 600
        [runners.kubernetes.resource_requests]
          memory = "1Gi"
          cpu = "500m"
        [runners.kubernetes.resource_limits]
          memory = "2Gi"
          cpu = "1"

  # Auto-scaling baseado no número de jobs na fila
  maximum: 10
  minimum: 0
  idleScaleDownSeconds: 120

# HPA para escalar o Runner pod
autoscaling:
  enabled: true
  minReplicas: 1
  maxReplicas: 5
  targetMemoryUtilizationPercentage: 80
  targetCPUUtilizationPercentage: 75
```

## Troubleshooting de Runners

### Problemas Comuns

#### 1. Runner não aparece no GitLab

```bash
# Verificar se o runner está rodando
sudo gitlab-runner status

# Verificar status do serviço
sudo systemctl status gitlab-runner

# Verificar logs
sudo journalctl -u gitlab-runner -f

# Tentar reiniciar
sudo gitlab-runner restart
```

#### 2. Job fica pendente (stuck)

```yaml
# Causas comuns:
# - Runner sem tags compatíveis com o job
# - Runner registrado mas não ativo
# - Runner excedeu o limite de jobs simultâneos

# Soluções:
# 1. Verificar tags no .gitlab-ci.yml e no runner
# 2. Verificar concurrent no config.toml
# 3. Habilitar run-untagged se aplicável

# Verificar jobs em execução
sudo gitlab-runner verify
```

#### 3. Erro de permissão Docker (docker.sock)

```bash
# Verificar permissão do socket Docker
ls -la /var/run/docker.sock
# Deve ser: srw-rw---- root:docker

# Adicionar usuário gitlab-runner ao grupo docker
sudo usermod -aG docker gitlab-runner

# Verificar grupo
id gitlab-runner
```

#### 4. Container OOMKilled

```yaml
# config.toml - Aumentar shm_size
[[runners.docker]]
  shm_size = 268435456  # 256MB mínimo

# No .gitlab-ci.yml
variables:
  FF_USE_LEGACY_K8S_EXECUTOR_PLATFORM: "true"
```

#### 5. Runner com certificado SSL expirado

```bash
# Verificar data do certificado
echo | openssl s_client -connect gitlab.internal:443 2>/dev/null | openssl x509 -noout -dates

# Atualizar certificados
sudo update-ca-certificates

# Especificar CA file no config.toml
[[runners]]
  environment = ["GIT_SSL_CAINFO=/etc/gitlab-runner/certs/ca.crt"]
```

### Comandos de Diagnóstico

```bash
# Listar todos os runners registrados
sudo gitlab-runner list

# Verificar conectividade com GitLab
sudo gitlab-runner verify

# Ver logs em tempo real
sudo gitlab-runner --debug run-single \
  --url https://gitlab.internal \
  --token TOKEN

# Limpar cache do runner
sudo gitlab-runner unregister --name "runner-name"
sudo gitlab-runner register ...

# Verificar espaço em disco
df -h /var/lib/docker/
du -sh /var/lib/gitlab-runner/
```

### Monitoramento de Runners

```yaml
# Prometheus metrics (habilitar no config.toml)
[[runners]]
  environment = ["GITLAB_RUNNER_METRICS_SERVER=:9252"]
```

```bash
# Verificar métricas
curl http://localhost:9252/metrics | grep gitlab_runner

# Alertas comuns no Prometheus
# - gitlab_runner_jobs_running > max_concurrent * 0.8
# - gitlab_runner_jobs_stuck > 0 por mais de 5 minutos
# - gitlab_runner_errors_total > 0
```

## Boas Práticas TJBA

Baseado na operação real no TJBA:

1. **Runner dedicado para cada tipo de workload**: Shell para Ansible/Terraform, Docker para builds, Kubernetes para auto-scaling
2. **Tags bem definidas**: Padrão `tipo-ambiente` (ex: `shell-prod`, `docker-dev`)
3. **Cache S3 compartilhado**: Reduz tempo de build em 40%
4. **Health checks periódicos**: Script automatizado verifica conectividade e disco
5. **Logs centralizados**: Todos os logs de runners enviados para ELK
6. **Rotação de tokens**: Troca de tokens a cada 90 dias
7. **Runner específico para deploy de produção**: Acesso SSH restrito, aprovado por maintainers

# GitLab CI/CD

## Visão Geral

GitLab CI/CD é uma ferramenta de integração contínua e entrega contínua integrada ao GitLab. Permite automatizar build, teste e deploy de aplicações através de pipelines definidas em código (`.gitlab-ci.yml`).

Baseado na experiência real no Tribunal de Justiça da Bahia (TJBA), onde automatizamos deploys de sistemas críticos de monitoração, infraestrutura como código e aplicações web.

## Estrutura do Pipeline (.gitlab-ci.yml)

### Anatomia Básica

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - deploy

variables:
  APP_NAME: "myapp"
  DOCKER_IMAGE: ${CI_REGISTRY_IMAGE}:${CI_COMMIT_SHORT_SHA}

cache:
  key: "${CI_COMMIT_REF_SLUG}"
  paths:
    - node_modules/
    - .m2/repository/

before_script:
  - echo "Iniciando pipeline para ${CI_COMMIT_REF_NAME}"

build-job:
  stage: build
  image: node:18-alpine
  script:
    - npm install
    - npm run build
  artifacts:
    paths:
      - dist/
    expire_in: 1 hour

test-job:
  stage: test
  image: node:18-alpine
  script:
    - npm test
  needs: ["build-job"]
  coverage: '/Coverage: \d+\.\d+%/'

deploy-dev:
  stage: deploy
  image: alpine:latest
  script:
    - apk add --no-cache rsync
    - rsync -avz dist/ user@server:/var/www/dev/
  environment:
    name: dev
    url: https://dev.example.com
  only:
    - develop
```

## Stages, Jobs e Artifacts

### Stages

Definem a ordem de execução. Jobs do mesmo stage rodam em paralelo.

```yaml
stages:
  - lint
  - test
  - build
  - deploy

# Jobs em paralelo (mesmo stage)
lint-eslint:
  stage: lint
  script: npm run lint

lint-prettier:
  stage: lint
  script: npm run format:check

# Jobs sequenciais (stages diferentes)
unit-test:
  stage: test
  script: npm run test:unit

integration-test:
  stage: test
  script: npm run test:integration
  needs: ["unit-test"]  # Roda depois do unit-test
```

### Jobs Condicionais

```yaml
deploy-prod:
  stage: deploy
  script:
    - ansible-playbook deploy-prod.yml
  only:
    - main
  except:
    - tags
  when: manual
  allow_failure: false
```

**Regras avançadas (rules)**:

```yaml
deploy-prod:
  stage: deploy
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
      allow_failure: false
    - if: '$CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/'
      when: on_success
    - when: never
  script:
    - echo "Deploy em produção"
```

### Artifacts

Arquivos gerados por jobs e passados para jobs posteriores.

```yaml
build-app:
  stage: build
  script:
    - mvn clean package
  artifacts:
    paths:
      - target/*.jar
    expire_in: 1 week
    reports:
      junit: target/test-results/*.xml

# Download de artifacts entre pipelines (multi-project)
deploy-app:
  stage: deploy
  script:
    - echo "Usando artefato do pipeline anterior"
  needs:
    - project: devops/tools
      job: build-artifact
      ref: main
      artifacts: true
```

## Caching e Otimização

### Cache vs Artifacts

| Característica | Cache | Artifact |
|---------------|-------|----------|
| Persistência | Entre pipelines | Entre jobs do mesmo pipeline |
| Propósito | Dependências (npm, maven) | Resultados de build |
| Expiração | Configurável (default unlimited) | Configurável |
| Compartilhamento | Multi-projeto (se configurado) | Apenas mesmo projeto |

### Cache Eficiente

```yaml
variables:
  # Chave de cache baseada no branch e no lock file
  CACHE_KEY: "${CI_COMMIT_REF_SLUG}-${CI_COMMIT_SHORT_SHA}"
  PIP_CACHE_DIR: "${CI_PROJECT_DIR}/.cache/pip"

cache:
  key:
    files:
      - package-lock.json
      - yarn.lock
    prefix: ${CI_COMMIT_REF_SLUG}
  paths:
    - .npm/
    - node_modules/
    - .cache/pip/
  policy: pull-push

# Para jobs que só consomem cache
install-deps:
  stage: build
  cache:
    policy: pull-push  # Baixa e salva
  script:
    - npm ci --prefer-offline

test-job:
  stage: test
  cache:
    policy: pull  # Só baixa
  script:
    - npm test
```

### Otimizações de Performance

```yaml
# Parallelismo inteligente
variables:
  MAVEN_OPTS: "-Dmaven.repo.local=${CI_PROJECT_DIR}/.m2/repository -Xmx2g"
  GRADLE_OPTS: "-Dorg.gradle.daemon=false -Dorg.gradle.jvmargs=-Xmx2g"

test-parallel:
  stage: test
  parallel: 4
  script:
    - npm test -- --shard=${CI_NODE_INDEX}/${CI_NODE_TOTAL}

# Usar needs para DAG (grafo acíclico direcionado)
build-api:
  stage: build
  script: make build-api

build-web:
  stage: build
  script: make build-web

test-integration:
  stage: test
  needs: ["build-api", "build-web"]  # Paraleliza mesmo estando em stages diferentes
```

## Deploy em Ambientes Multi-Stage

### Ambientes e Deployments

```yaml
stages:
  - build
  - test
  - deploy-dev
  - deploy-staging
  - deploy-prod

deploy-dev:
  stage: deploy-dev
  environment:
    name: dev
    url: https://dev.myapp.com
    deployment_tier: development
  script:
    - ansible-playbook deploy.yml -e env=dev
  only:
    - develop

deploy-staging:
  stage: deploy-staging
  environment:
    name: staging
    url: https://staging.myapp.com
    deployment_tier: staging
  script:
    - ansible-playbook deploy.yml -e env=staging
  only:
    - main
  needs: ["build-app", "unit-test", "integration-test"]

deploy-prod:
  stage: deploy-prod
  environment:
    name: production
    url: https://myapp.com
    deployment_tier: production
  script:
    - ansible-playbook deploy.yml -e env=production
  only:
    - main
  when: manual
  needs: ["deploy-staging"]
```

### Rollback

```yaml
rollback-prod:
  stage: deploy-prod
  script:
    - ansible-playbook rollback.yml -e env=production
  environment:
    name: production
    action: rollback
  when: manual
  only:
    - main
```

## CI/CD para IaC (Terraform, Ansible)

### Terraform Pipeline

```yaml
stages:
  - validate
  - plan
  - apply

variables:
  TF_ROOT: ${CI_PROJECT_DIR}/terraform/environments/dev
  TF_VERSION: "1.6.0"

terraform-validate:
  stage: validate
  image:
    name: hashicorp/terraform:${TF_VERSION}
    entrypoint: [""]
  script:
    - cd ${TF_ROOT}
    - terraform init -backend=false
    - terraform validate
    - terraform fmt -check -diff

terraform-plan:
  stage: plan
  image:
    name: hashicorp/terraform:${TF_VERSION}
    entrypoint: [""]
  script:
    - cd ${TF_ROOT}
    - terraform init
    - terraform workspace select dev || terraform workspace new dev
    - terraform plan -out=plan.tfplan
  artifacts:
    paths:
      - ${TF_ROOT}/plan.tfplan
    expire_in: 1 day
  environment:
    name: dev
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == "main"'

terraform-apply:
  stage: apply
  image:
    name: hashicorp/terraform:${TF_VERSION}
    entrypoint: [""]
  script:
    - cd ${TF_ROOT}
    - terraform init
    - terraform workspace select dev
    - terraform apply "plan.tfplan"
  when: manual
  environment:
    name: dev
    action: apply
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

### Ansible Pipeline

```yaml
ansible-lint:
  stage: lint
  image:
    name: ansible/ansible-lint:latest
    entrypoint: [""]
  script:
    - ansible-lint playbooks/*.yml
    - yamllint playbooks/

ansible-deploy:
  stage: deploy
  image:
    name: alpine/ansible:latest
    entrypoint: [""]
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - chmod 700 ~/.ssh
  script:
    - ansible-playbook -i inventory/${ENVIRONMENT}/ playbooks/deploy.yml
  variables:
    ENVIRONMENT: "dev"
  environment:
    name: ${ENVIRONMENT}
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop"'
      variables:
        ENVIRONMENT: "dev"
    - if: '$CI_COMMIT_BRANCH == "main"'
      variables:
        ENVIRONMENT: "production"
```

## Segurança em Pipelines (Secret Variables)

### Protegendo Credenciais

```yaml
# Configurar no GitLab CI/CD Settings:
# Settings > CI/CD > Variables

# Tipos de variáveis:
# - Variable: padrão
# - File: carregado como arquivo temporário
# - Masked: ocultado em logs (máx 50 chars)
# - Protected: disponível apenas em branches protegidas
```

**Uso no pipeline**:

```yaml
variables:
  # Variável mascarada - não aparece nos logs
  DOCKER_PASSWORD: ${DOCKER_REGISTRY_PASSWORD}
  
  # Variável protegida - só em branches protegidas
  PROD_SSH_KEY: ${PRODUCTION_SSH_PRIVATE_KEY}

deploy-prod:
  stage: deploy
  variables:
    # Escopo por job
    ENVIRONMENT: production
  script:
    # Variável mascarada
    - docker login -u ${DOCKER_USER} -p ${DOCKER_PASSWORD}
    
    # Arquivo montado a partir de variável tipo File
    - cat $KUBE_CONFIG > ~/.kube/config
    
    # Usar token de acesso ao GitLab
    - curl --header "PRIVATE-TOKEN: ${CI_JOB_TOKEN}" ${CI_API_V4_URL}/projects
```

### Boas Práticas de Segurança

```yaml
# 1. Nunca hardcodar credenciais
# 2. Usar variáveis protegidas para produção
# 3. Limitar escopo das variáveis por ambiente
# 4. Rotacionar tokens periodicamente
# 5. Usar CI_JOB_TOKEN em vez de tokens pessoais

# Exemplo com multi-ambiente seguro
deploy:
  stage: deploy
  variables:
    # Mascarado: não aparece em logs
    DB_PASSWORD: ${DB_PASSWORD_DEV}
    API_KEY: ${API_KEY_DEV}
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      variables:
        DB_PASSWORD: ${DB_PASSWORD_PROD}  # Protected
        API_KEY: ${API_KEY_PROD}           # Protected
```

## Exemplo Prático: Pipeline Completo

Baseado nos jobs reais de CI/CD do TJBA, incluindo automação de infraestrutura, aplicação e monitoração.

```yaml
# .gitlab-ci.yml - Pipeline Completo
# Baseado na automação de monitoração e infraestrutura do TJBA

stages:
  - security
  - lint
  - test
  - build
  - deploy-dev
  - deploy-homolog
  - deploy-prod
  - post-deploy

variables:
  # Globais
  APP_NAME: "monitoração-tjba"
  DOCKER_REGISTRY: "${CI_REGISTRY}"
  DOCKER_IMAGE: "${DOCKER_REGISTRY}/tjba/${APP_NAME}:${CI_COMMIT_SHORT_SHA}"
  DOCKER_IMAGE_LATEST: "${DOCKER_REGISTRY}/tjba/${APP_NAME}:latest"
  
  # Ansible
  ANSIBLE_HOST_KEY_CHECKING: "false"
  ANSIBLE_FORCE_COLOR: "true"
  
  # Terraform
  TF_ROOT: "terraform/environments"
  TF_VERSION: "1.6.0"

cache:
  key: "${CI_COMMIT_REF_SLUG}"
  paths:
    - .cache/pip/
    - node_modules/
    - .terraform/plugins/

before_script:
  - echo "Pipeline iniciado por ${GITLAB_USER_NAME}"
  - echo "Branch: ${CI_COMMIT_REF_NAME}"
  - echo "Commit: ${CI_COMMIT_SHORT_SHA}"

# ============================================
# STAGE: Security
# ============================================

secret-detection:
  stage: security
  image: alpine:latest
  script:
    - apk add --no-cache git
    - git clone https://github.com/awslabs/git-secrets.git
    - cd git-secrets && make install
    - cd ${CI_PROJECT_DIR}
    - git secrets --scan -r . || true
  allow_failure: true

# ============================================
# STAGE: Lint
# ============================================

ansible-lint:
  stage: lint
  image:
    name: ansible/ansible-lint:latest
    entrypoint: [""]
  script:
    - ansible-lint playbooks/*.yml
    - yamllint playbooks/

terraform-fmt:
  stage: lint
  image:
    name: hashicorp/terraform:${TF_VERSION}
    entrypoint: [""]
  script:
    - cd ${CI_PROJECT_DIR}
    - terraform fmt -check -recursive

# ============================================
# STAGE: Test
# ============================================

terraform-validate-dev:
  stage: test
  image:
    name: hashicorp/terraform:${TF_VERSION}
    entrypoint: [""]
  script:
    - cd ${TF_ROOT}/dev
    - terraform init -backend=false
    - terraform validate
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop" || $CI_COMMIT_BRANCH == "main"'

unit-test:
  stage: test
  image: python:3.11-slim
  script:
    - pip install -r requirements.txt
    - python -m pytest tests/ -v --junitxml=report.xml
  artifacts:
    reports:
      junit: report.xml
    when: always

# ============================================
# STAGE: Build
# ============================================

build-docker:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  variables:
    DOCKER_HOST: tcp://docker:2375
    DOCKER_TLS_CERTDIR: ""
  script:
    - docker login -u ${CI_REGISTRY_USER} -p ${CI_REGISTRY_PASSWORD} ${CI_REGISTRY}
    - docker build -t ${DOCKER_IMAGE} .
    - docker tag ${DOCKER_IMAGE} ${DOCKER_IMAGE_LATEST}
    - docker push ${DOCKER_IMAGE}
    - docker push ${DOCKER_IMAGE_LATEST}
  rules:
    - if: '$CI_COMMIT_BRANCH == "develop" || $CI_COMMIT_BRANCH == "main"'

# ============================================
# STAGE: Deploy - Dev
# ============================================

terraform-apply-dev:
  stage: deploy-dev
  image:
    name: hashicorp/terraform:${TF_VERSION}
    entrypoint: [""]
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "${TF_VAR_ssh_private_key}" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - chmod 700 ~/.ssh
  script:
    - cd ${TF_ROOT}/dev
    - terraform init
    - terraform workspace select dev || terraform workspace new dev
    - terraform apply -auto-approve
  environment:
    name: dev
    action: apply
  variables:
    TF_VAR_environment: "dev"
  only:
    - develop

ansible-deploy-dev:
  stage: deploy-dev
  image: alpine/ansible:latest
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "${ANSIBLE_SSH_PRIVATE_KEY}" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - chmod 700 ~/.ssh
  script:
    - ansible-playbook -i inventory/dev playbooks/deploy-monitoração.yml
  environment:
    name: dev
  needs: ["terraform-apply-dev"]
  only:
    - develop

# ============================================
# STAGE: Deploy - Production
# ============================================

terraform-plan-prod:
  stage: deploy-homolog
  image:
    name: hashicorp/terraform:${TF_VERSION}
    entrypoint: [""]
  script:
    - cd ${TF_ROOT}/production
    - terraform init
    - terraform workspace select production || terraform workspace new production
    - terraform plan -out=plan_prod.tfplan
  artifacts:
    paths:
      - ${TF_ROOT}/production/plan_prod.tfplan
    expire_in: 7 days
  environment:
    name: production
    action: prepare
  only:
    - main

terraform-apply-prod:
  stage: deploy-prod
  image:
    name: hashicorp/terraform:${TF_VERSION}
    entrypoint: [""]
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "${TF_VAR_ssh_private_key}" | tr -d '\r' | ssh-add -
  script:
    - cd ${TF_ROOT}/production
    - terraform init
    - terraform workspace select production
    - terraform apply "plan_prod.tfplan"
  environment:
    name: production
    action: apply
  when: manual
  needs: ["terraform-plan-prod", "build-docker"]
  only:
    - main

ansible-deploy-prod:
  stage: deploy-prod
  image: alpine/ansible:latest
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "${ANSIBLE_SSH_PRIVATE_KEY_PROD}" | tr -d '\r' | ssh-add -
    - mkdir -p ~/.ssh
    - chmod 700 ~/.ssh
  script:
    - ansible-playbook -i inventory/production playbooks/deploy-monitoração.yml
  environment:
    name: production
  when: manual
  needs: ["terraform-apply-prod"]
  only:
    - main

# ============================================
# STAGE: Post-Deploy
# ============================================

health-check:
  stage: post-deploy
  image: alpine:latest
  script:
    - apk add --no-cache curl
    - curl -f http://${APP_URL}/health || exit 1
    - echo "Health check passou com sucesso"
  variables:
    APP_URL: "${CI_ENVIRONMENT_URL}"
  environment:
    name: production
  needs: ["ansible-deploy-prod"]
  only:
    - main

notify:
  stage: post-deploy
  image: alpine:latest
  script:
    - apk add --no-cache curl
    - |
      curl -X POST -H "Content-Type: application/json" \
        -d '{
          "text": "Deploy concluido: *${APP_NAME}* para ${CI_ENVIRONMENT_NAME}\nCommit: ${CI_COMMIT_SHORT_SHA}\nAutor: ${GITLAB_USER_NAME}\nPipeline: ${CI_PIPELINE_URL}"
        }' \
        ${SLACK_WEBHOOK_URL}
  when: always
  only:
    - main
```

## GitLab CI Templates Reutilizáveis

```yaml
# .gitlab/ci/terraform.yml - Template Terraform
.terraform-init: &terraform-init
  before_script:
    - cd ${TF_ROOT}
    - terraform init -input=false

.terraform-validate: &terraform-validate
  stage: validate
  image: hashicorp/terraform:${TF_VERSION}
  script:
    - terraform validate
    - terraform fmt -check

# .gitlab/ci/ansible.yml - Template Ansible
.ansible-deploy: &ansible-deploy
  image: alpine/ansible:latest
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "${ANSIBLE_SSH_KEY}" | tr -d '\r' | ssh-add -
  script:
    - ansible-playbook -i inventory/${ENVIRONMENT} ${PLAYBOOK}

# Incluir templates no .gitlab-ci.yml
include:
  - local: '.gitlab/ci/terraform.yml'
  - local: '.gitlab/ci/ansible.yml'
  - local: '.gitlab/ci/docker.yml'
  - template: 'SAST.gitlab-ci.yml'  # Template oficial de segurança
```

## Dicas Finais (Baseado na Experiência TJBA)

1. **Sempre usar `needs`** para paralelizar jobs independentes e reduzir tempo de pipeline
2. **Cache eficiente**: Use cache com base em lockfile (package-lock.json, requirements.txt)
3. **Proteção de branches**: Main e production sempre protegidas com aprovação para deploy
4. **Variáveis de ambiente**: Protegidas para produção, mascaradas para credenciais
5. **Cleanup**: Artefatos configurados com `expire_in` para evitar acumular espaço
6. **Secrets**: Use `CI_JOB_TOKEN` para autenticação entre projetos no mesmo GitLab
7. **Monitoração**: Alertas de falha de pipeline no Slack/Teams
8. **Multi-projeto**: Use `needs:project:` para pipelines entre projetos (cross-project pipelines)

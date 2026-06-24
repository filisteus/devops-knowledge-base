# Helm - Gerenciamento de Pacotes Kubernetes

> Guia completo de Helm: conceitos, criação de charts, CI/CD, boas práticas
> e troubleshooting para ambientes Kubernetes e K3s.

## Sumário

1. [Conceitos Fundamentais](#conceitos-fundamentais)
2. [Instalação e Configuração](#instalação-e-configuração)
3. [Criação de Charts Personalizados](#criação-de-charts-personalizados)
4. [Gerenciamento de Dependências](#gerenciamento-de-dependências)
5. [CI/CD com Helm](#cicd-com-helm)
6. [Boas Práticas de Empacotamento](#boas-práticas-de-empacotamento)
7. [Troubleshooting Comum](#troubleshooting-comum)

---

## Conceitos Fundamentais

### O que é Helm?

Helm é o gerenciador de pacotes do Kubernetes. Ele permite:

- **Empacotar** aplicações Kubernetes em charts reutilizáveis
- **Versionar** deployments com releases
- **Gerenciar** dependências entre componentes
- **Parametrizar** configurações via values
- **Fazer upgrade/rollback** de aplicações

### Componentes

| Componente   | Descrição |
|--------------|-----------|
| **Chart**    | Pacote Helm com templates Kubernetes e metadados |
| **Repository** | Servidor HTTP onde charts são armazenados |
| **Release**  | Instância de um chart rodando no cluster |
| **Values**   | Parâmetros de configuração do chart |
| **Templates** | Arquivos YAML com variáveis Go template |
| **Dependencies** | Charts dos quais o seu chart depende |

### Estrutura de um Chart

```
meu-chart/
├── Chart.yaml          # Metadados (nome, versão, descrição)
├── values.yaml         # Valores padrao de configuração
├── values.schema.json  # Schema JSON para validação (opcional)
├── charts/             # Dependencias locais (opcional)
├── crds/               # Custom Resource Definitions (opcional)
├── templates/          # Templates Kubernetes
│   ├── _helpers.tpl    # Funcoes auxiliares (reutilizaveis)
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   ├── serviceaccount.yaml
│   ├── configmap.yaml
│   └── tests/
│       └── test-connection.yaml
└── README.md           # Documentação
```

---

## Instalação e Configuração

### Instalação do Helm CLI

```bash
# Linux (script oficial)
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Ou via package manager
# RHEL/CentOS
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Ubuntu/Debian
curl https://baltocdn.com/helm/signing.asc | gpg --dearmor | tee /usr/share/keyrings/helm.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/helm.gpg] https://baltocdn.com/helm/stable/debian/ all main" | tee /etc/apt/sources.list.d/helm-stable-debian.list
apt-get update && apt-get install helm

# Verificar
helm version
```

### Configuração de Repositórios

```bash
# Adicionar repositorios populares
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add stable https://charts.helm.sh/stable
helm repo add jetstack https://charts.jetstack.io
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts

# Atualizar indices
helm repo update

# Listar repositorios
helm repo list

# Buscar charts
helm search repo nginx
helm search repo bitnami/postgresql
```

### Comandos Essenciais

```bash
# Instalar um chart
helm install my-release bitnami/nginx

# Instalar com valores customizados
helm install my-release bitnami/nginx --values meu-values.yaml
helm install my-release bitnami/nginx --set image.tag=latest,replicaCount=3

# Listar releases
helm list
helm list --all-namespaces

# Ver status
helm status my-release

# Atualizar release
helm upgrade my-release bitnami/nginx -f novo-values.yaml

# Rollback
helm rollback my-release 1

# Desinstalar
helm uninstall my-release

# Fazer upgrade com historico
helm upgrade --install my-release bitnami/nginx --history-max=5
```

---

## Criação de Charts Personalizados

### Scaffold de um Chart

```bash
# Criar estrutura basica
helm create minha-app

# Arvore gerada:
# minha-app/
# ├── Chart.yaml
# ├── values.yaml
# ├── charts/
# └── templates/
#     ├── _helpers.tpl
#     ├── deployment.yaml
#     ├── service.yaml
#     ├── ingress.yaml
#     ├── hpa.yaml
#     ├── serviceaccount.yaml
#     ├── configmap.yaml
#     └── tests/
#         └── test-connection.yaml
```

### Chart.yaml

```yaml
apiVersion: v2
name: minha-app
description: Aplicação web exemplo para deploy no K3s
type: application
version: 1.0.0
appVersion: "1.16.0"

keywords:
  - web
  - nginx
  - exemplo

home: https://github.com/paulo/minha-app
sources:
  - https://github.com/paulo/minha-app

maintainers:
  - name: Paulo Evaristo
    email: paulo@example.com
    url: https://redesheterogeneas.blogspot.com

# Dependencias
dependencies:
  - name: postgresql
    version: "~12.0.0"
    repository: https://charts.bitnami.com/bitnami
    condition: postgresql.enabled
    alias: db
```

### values.yaml

```yaml
# @section Parametros globais
global:
  environment: production
  labels: {}

# @section Configuração da aplicação
replicaCount: 2

image:
  repository: nginx
  tag: alpine
  pullPolicy: IfNotPresent

nameOverride: ""
fullnameOverride: ""

serviceAccount:
  create: true
  name: ""

podAnnotations: {}

podSecurityContext: {}
  # fsGroup: 2000

securityContext: {}
  # capabilities:
  #   drop:
  #   - ALL
  # runAsNonRoot: true
  # runAsUser: 1000

service:
  type: ClusterIP
  port: 80
  targetPort: 8080

ingress:
  enabled: false
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
  hosts:
    - host: app.meudominio.local
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: app-tls
      hosts:
        - app.meudominio.local

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 100m
    memory: 128Mi

autoscaling:
  enabled: false
  minReplicas: 1
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80

probes:
  liveness:
    path: /health
    initialDelaySeconds: 30
    periodSeconds: 10
  readiness:
    path: /ready
    initialDelaySeconds: 5
    periodSeconds: 5

nodeSelector: {}

tolerations: []

affinity: {}

# @section Configuração do banco
postgresql:
  enabled: false
  image:
    tag: 16-alpine
  auth:
    database: minha_app
    username: app_user
  primary:
    persistence:
      size: 10Gi

# @section Configuracoes de configmap
config:
  APP_ENV: production
  LOG_LEVEL: info

# @section Variáveis de ambiente via secret
secrets:
  DATABASE_URL: ""
  API_KEY: ""
```

### Deployment Template (templates/deployment.yaml)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "minha-app.fullname" . }}
  labels:
    {{- include "minha-app.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "minha-app.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      {{- with .Values.podAnnotations }}
      annotations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      labels:
        {{- include "minha-app.selectorLabels" . | nindent 8 }}
    spec:
      {{- with .Values.imagePullSecrets }}
      imagePullSecrets:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      serviceAccountName: {{ include "minha-app.serviceAccountName" . }}
      securityContext:
        {{- toYaml .Values.podSecurityContext | nindent 8 }}
      containers:
        - name: {{ .Chart.Name }}
          securityContext:
            {{- toYaml .Values.securityContext | nindent 12 }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          env:
            {{- range $key, $value := .Values.config }}
            - name: {{ $key }}
              value: {{ $value | quote }}
            {{- end }}
            {{- if .Values.secrets }}
            {{- range $key, $value := .Values.secrets }}
            - name: {{ $key }}
              valueFrom:
                secretKeyRef:
                  name: {{ include "minha-app.fullname" $ }}
                  key: {{ $key | lower }}
            {{- end }}
            {{- end }}
          ports:
            - name: http
              containerPort: {{ .Values.service.targetPort }}
              protocol: TCP
          livenessProbe:
            httpGet:
              path: {{ .Values.probes.liveness.path }}
              port: http
            initialDelaySeconds: {{ .Values.probes.liveness.initialDelaySeconds }}
            periodSeconds: {{ .Values.probes.liveness.periodSeconds }}
          readinessProbe:
            httpGet:
              path: {{ .Values.probes.readiness.path }}
              port: http
            initialDelaySeconds: {{ .Values.probes.readiness.initialDelaySeconds }}
            periodSeconds: {{ .Values.probes.readiness.periodSeconds }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
      {{- with .Values.nodeSelector }}
      nodeSelector:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.affinity }}
      affinity:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.tolerations }}
      tolerations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
```

### _helpers.tpl (Funções Reutilizáveis)

```yaml
{{/*
Expand the name of the chart.
*/}}
{{- define "minha-app.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Create a default fully qualified app name.
*/}}
{{- define "minha-app.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{/*
Create chart name and version as used by the chart label.
*/}}
{{- define "minha-app.chart" -}}
{{- printf "%s-%s" .Chart.Name .Chart.Version | replace "+" "_" | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/*
Common labels
*/}}
{{- define "minha-app.labels" -}}
helm.sh/chart: {{ include "minha-app.chart" . }}
{{ include "minha-app.selectorLabels" . }}
{{- if .Chart.AppVersion }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
{{- end }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{/*
Selector labels
*/}}
{{- define "minha-app.selectorLabels" -}}
app.kubernetes.io/name: {{ include "minha-app.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{/*
Create the name of the service account to use
*/}}
{{- define "minha-app.serviceAccountName" -}}
{{- if .Values.serviceAccount.create }}
{{- default (include "minha-app.fullname" .) .Values.serviceAccount.name }}
{{- else }}
{{- default "default" .Values.serviceAccount.name }}
{{- end }}
{{- end }}
```

---

## Gerenciamento de Dependências

### Adicionando Dependências

No **Chart.yaml**:

```yaml
dependencies:
  - name: postgresql
    version: "~12.0.0"
    repository: https://charts.bitnami.com/bitnami
    condition: postgresql.enabled
    alias: db
    tags:
      - database

  - name: redis
    version: "~18.0.0"
    repository: https://charts.bitnami.com/bitnami
    condition: redis.enabled
```

### Gerenciando Dependências

```bash
# Atualizar dependencias (baixar charts para charts/)
helm dependency update

# Construir dependencias
helm dependency build

# Verificar dependencias
helm dependency list

# Estrutura apos dependency update:
# minha-app/
# ├── Chart.lock          # Lock file com versoes exatas
# ├── charts/
# │   ├── postgresql-12.0.1.tgz
# │   └── redis-18.0.2.tgz
```

### Valores para Dependências

```yaml
# values.yaml - Configurando dependencias
postgresql:
  enabled: true
  fullnameOverride: minha-app-db
  auth:
    database: minha_app
    username: app_user
    password: "senha_segura_aqui"
  primary:
    persistence:
      size: 10Gi
    resources:
      requests:
        memory: 256Mi
        cpu: 100m

redis:
  enabled: false  # Desabilitado por padrao
```

---

## CI/CD com Helm

### GitLab CI/CD Pipeline

```yaml
# .gitlab-ci.yml
image: alpine/helm:latest

stages:
  - lint
  - package
  - deploy

variables:
  HELM_RELEASE: minha-app
  KUBE_NAMESPACE: production
  CHART_DIR: ./chart

before_script:
  - apk add --no-cache curl bash
  - helm repo add bitnami https://charts.bitnami.com/bitnami
  - helm dependency build ${CHART_DIR}

lint:
  stage: lint
  script:
    - helm lint ${CHART_DIR}
    - helm template ${CHART_DIR} > /dev/null  # Validar templates
  only:
    - merge_requests
    - main

package:
  stage: package
  script:
    - helm package ${CHART_DIR} -d ./packages
  artifacts:
    paths:
      - packages/
    expire_in: 30 days
  only:
    - main

deploy:
  stage: deploy
  script:
    - kubectl config use-context k3s-context
    
    # Deploy ou upgrade
    - helm upgrade --install ${HELM_RELEASE} ${CHART_DIR} \
        --namespace ${KUBE_NAMESPACE} \
        --create-namespace \
        --values ${CHART_DIR}/values.yaml \
        --set image.tag=${CI_COMMIT_SHORT_SHA} \
        --set global.environment=production \
        --history-max=5 \
        --atomic \
        --timeout 5m
    
    # Verificar deploy
    - helm status ${HELM_RELEASE} -n ${KUBE_NAMESPACE}
  environment:
    name: production
    url: https://app.meudominio.local
  only:
    - main
```

### Atualização Automática com CI/CD

```yaml
deploy:
  script:
    # Usar yq para modificar values.yaml antes do deploy
    - apk add --no-cache yq
    - yq eval ".image.tag = \"${CI_COMMIT_SHORT_SHA}\"" -i ${CHART_DIR}/values.yaml
    
    # Deploy
    - helm upgrade --install ${HELM_RELEASE} ${CHART_DIR} \
        -n ${KUBE_NAMESPACE} --create-namespace \
        --values ${CHART_DIR}/values.yaml \
        --atomic --timeout 5m
```

### Rollback Automático

```yaml
deploy:
  script:
    - helm upgrade --install ${HELM_RELEASE} ${CHART_DIR} \
        -n ${KUBE_NAMESPACE} \
        --atomic \
        --timeout 3m || {
          echo "Deploy falhou! Fazendo rollback..."
          helm rollback ${HELM_RELEASE} 0 -n ${KUBE_NAMESPACE}
          exit 1
        }
```

---

## Boas Práticas de Empacotamento

### 1. Estrutura e Organização

```
charts/
└── minha-app/
    ├── Chart.yaml
    ├── values.yaml
    ├── values.schema.json    # Validação de valores
    ├── README.md
    ├── templates/
    │   ├── _helpers.tpl      # Funcoes auxiliares
    │   ├── NOTES.txt         # Instrucoes pos-instalação
    │   ├── deployment.yaml
    │   ├── service.yaml
    │   ├── ingress.yaml
    │   ├── hpa.yaml
    │   ├── serviceaccount.yaml
    │   ├── configmap.yaml
    │   ├── secret.yaml       # Template de secret
    │   ├── pvc.yaml          # Persistência
    │   └── tests/
    │       └── test-connection.yaml
    └── crds/
        └── my-crd.yaml
```

### 2. Nomenclatura e Labels

```yaml
# Sempre usar helpers consistentes
{{ include "minha-app.fullname" . }}
{{ include "minha-app.labels" . }}
{{ include "minha-app.selectorLabels" . }}

# Labels padrao do Kubernetes
app.kubernetes.io/name
app.kubernetes.io/instance
app.kubernetes.io/version
app.kubernetes.io/managed-by  # Sempre "Helm"
helm.sh/chart
```

### 3. Values Organizados

```yaml
# @section Global
global:
  environment: production

# @section Application
replicaCount: 3

image:
  repository: nginx
  tag: alpine

# @section Service
service:
  type: ClusterIP
  port: 80

# @section Ingress
ingress:
  enabled: true
  className: nginx
```

### 4. Versionamento Semântico

```yaml
# Chart.yaml - Sempre usar SemVer
version: 1.2.3           # Versão do chart
appVersion: "2.1.0"     # Versão da aplicação

# Mudancas:
# MAJOR: Breaking changes (1.0.0 -> 2.0.0)
# MINOR: Novas features (1.0.0 -> 1.1.0)
# PATCH: Bug fixes (1.0.0 -> 1.0.1)
```

### 5. Documentação com NOTES.txt

```
# templates/NOTES.txt
Thank you for installing {{ .Chart.Name }}.

Your release is named {{ .Release.Name }}.

To access the application:

  export POD_NAME=$(kubectl get pods --namespace {{ .Release.Namespace }} -l "app.kubernetes.io/name={{ include "minha-app.name" . }},app.kubernetes.io/instance={{ .Release.Name }}" -o jsonpath="{.items[0].metadata.name}")
  
  kubectl --namespace {{ .Release.Namespace }} port-forward $POD_NAME 8080:{{ .Values.service.targetPort }}

  URL: http://127.0.0.1:8080

{{- if .Values.ingress.enabled }}
  Ingress URL: https://{{ (index .Values.ingress.hosts 0).host }}
{{- end }}
```

### 6. Testes de Chart

```yaml
# templates/tests/test-connection.yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "minha-app.fullname" . }}-test-connection"
  labels:
    {{- include "minha-app.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": test
spec:
  containers:
    - name: wget
      image: busybox
      command: ['wget']
      args: ['{{ include "minha-app.fullname" . }}:{{ .Values.service.port }}']
  restartPolicy: Never
```

---

## Troubleshooting Comum

### 1. Helm install/upgrade falha

```bash
# Verificar erro detalhado
helm status my-release
helm get hooks my-release

# Debug com dry-run
helm install my-release ./chart --dry-run --debug

# Validar templates
helm template ./chart --debug

# Verificar se o namespace existe
kubectl get namespace my-namespace
```

### 2. Dependências não resolvidas

```bash
# Verificar Chart.lock
cat Chart.lock

# Reconstruir dependencias
rm -rf charts/ Chart.lock
helm dependency update

# Verificar versoes
helm dependency list

# Se usar repositorio privado, verificar autenticação
helm repo list
helm repo update
```

### 3. Values não são aplicados

```bash
# Verificar valores efetivos
helm get values my-release

# Verificar se o values.yaml esta correto
helm template ./chart --values meu-values.yaml

# Debug de template especifico
helm template ./chart --show-only templates/deployment.yaml

# Verificar hierarquia de values
helm get values my-release --all
```

### 4. Erro de template

```bash
# Sintaxe Go template
# {{ .Values.caminho.com.ponto }} - estrutura aninhada
# {{ default "default" .Values.variável }} - valor padrao
# {{ required "Campo obrigatorio" .Values.campo }} - validação

# Debug de template
helm template ./chart --debug 2>&1 | grep -A5 "FAILED"

# Erro comum: esquecer de escapar
# {{- .Values.name }} com hyphen remove whitespace

# Testar função especifica
helm template ./chart --debug --set "debug=true"
```

### 5. Rollback não funciona

```bash
# Verificar historico
helm history my-release

# Ver revisão especifica
helm get values my-release --revision 1

# Rollback forcado
helm rollback my-release 1 --force

# Se o release esta com problema:
helm upgrade my-release ./chart -f values-fix.yaml --force
```

### 6. Conflito de recursos

```bash
# Erro: "already exists" - recurso criado fora do Helm
# Solução: adotar o recurso ou deletar

# Verificar ownership
kubectl get deployment my-app -o yaml | grep helm
kubectl get deployment my-app -o yaml | grep app.kubernetes.io/managed-by

# Se for gerenciado externamente:
kubectl label deployment my-app app.kubernetes.io/managed-by=Helm --overwrite
```

---

## Comandos Rápidos

```bash
# Instalar chart do repositorio
helm install release-name repo/chart

# Instalar chart local com values customizados
helm install release-name ./chart -f prod-values.yaml

# Upgrade com valores adicionais
helm upgrade release-name ./chart --set replicaCount=5

# Rollback para revisão anterior
helm rollback release-name

# Listar releases com filtros
helm list --filter "my-app" --all-namespaces

# Informacoes detalhadas
helm get manifest release-name  # YAML aplicado
helm get notes release-name     # Instrucoes
helm get hooks release-name     # Hooks
helm get values release-name    # Valores atuais

# Testar chart
helm test release-name

# Empacotar chart
helm package ./chart

# Instalar chart empacotado
helm install release-name ./chart-1.0.0.tgz
```

---

> **Autor:** Paulo Evaristo  
> **Baseado em:** Experiência prática com Helm 3 em clusters K3s e Kubernetes  
> **Blog:** redesheterogeneas.blogspot.com  
> **Ambiente:** Deployments GitLab CI/CD, charts customizados para ambientes on-premise

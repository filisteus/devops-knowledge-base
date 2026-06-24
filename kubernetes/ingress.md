# Ingress Kubernetes - Configuração e Troubleshooting

> Guia completo de configuração de Ingress Controllers, TLS/SSL com cert-manager,
> regras de roteamento e troubleshooting para clusters Kubernetes e K3s.

## Sumário

1. [Conceitos Fundamentais](#conceitos-fundamentais)
2. [Ingress Controllers](#ingress-controllers)
3. [Configuração de Ingress com Nginx](#configuração-de-ingress-com-nginx)
4. [Configuração de Ingress com Traefik (K3s)](#configuração-de-ingress-com-traefik-k3s)
5. [TLS/SSL com cert-manager](#tlsssl-com-cert-manager)
6. [Regras de Roteamento Avançadas](#regras-de-roteamento-avançadas)
7. [Exposição de Serviços](#exposição-de-serviços)
8. [Troubleshooting de Ingress](#troubleshooting-de-ingress)
9. [Integração com GitLab e Deployments](#integração-com-gitlab-e-deployments)

---

## Conceitos Fundamentais

### O que é Ingress?

Ingress é um recurso do Kubernetes que gerencia o acesso externo aos serviços do cluster, tipicamente HTTP/HTTPS. Ele oferece:

- Balanceamento de carga
- Terminação TLS/SSL
- Roteamento baseado em nome de host e path
- Virtual hosting (múltiplos domínios no mesmo IP)

### Arquitetura

```mermaid
flowchart LR
    User -->|HTTP/HTTPS| LB[Load Balancer<br/>ou NodePort]
    LB --> IC[Ingress Controller<br/>Nginx/Traefik]
    IC -->|Roteamento| S1[Service A]
    IC -->|Roteamento| S2[Service B]
    S1 --> P1[Pod A1]
    S1 --> P2[Pod A2]
    S2 --> P3[Pod B1]
    
    CM[cert-manager] -->|Certificados TLS| IC
```

### Componentes

1. **Ingress Controller**: O pod que implementa as regras de ingress (Nginx, Traefik, HAProxy)
2. **Ingress Resource**: O objeto YAML que define as regras de roteamento
3. **cert-manager**: Gerenciador de certificados TLS (Let's Encrypt, CA interna)

---

## Ingress Controllers

### Nginx Ingress Controller

**Padrão da indústria, mais flexível e com mais recursos.**

```bash
# Instalação bare-metal
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/baremetal/deploy.yaml

# Verificar instalação
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx

# Acessar via NodePort (se nao tiver LB)
kubectl patch svc ingress-nginx-controller -n ingress-nginx -p '{
  "spec": {
    "type": "NodePort",
    "ports": [
      {"name": "http", "port": 80, "nodePort": 30080},
      {"name": "https", "port": 443, "nodePort": 30443}
    ]
  }
}'
```

### Traefik Ingress Controller

**Padrão do K3s, mais leve e com integração automática.**

```bash
# Ja incluso no K3s (kube-system)
kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik

# Dashboard do Traefik (habilitar se necessario)
kubectl apply -f - <<EOF
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: traefik-dashboard
  namespace: kube-system
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: web
spec:
  rules:
  - host: traefik.meudominio.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: traefik
            port:
              number: 9000
EOF
```

---

## Configuração de Ingress com Nginx

### Ingress Básico

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-basica
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: app.meudominio.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: minha-app
            port:
              number: 80
```

### Múltiplos Hosts

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: multi-host
  namespace: production
spec:
  ingressClassName: nginx
  rules:
  - host: api.meudominio.local
    http:
      paths:
      - path: /v1
        pathType: Prefix
        backend:
          service:
            name: api-v1
            port:
              number: 8080
      - path: /v2
        pathType: Prefix
        backend:
          service:
            name: api-v2
            port:
              number: 8080
  - host: frontend.meudominio.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 80
  - host: admin.meudominio.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: admin
            port:
              number: 3000
```

### Annotations Importantes do Nginx

```yaml
metadata:
  annotations:
    # Tamanho máximo do body (para uploads)
    nginx.ingress.kubernetes.io/proxy-body-size: 10m
    
    # Timeouts
    nginx.ingress.kubernetes.io/proxy-read-timeout: "60"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "60"
    
    # CORS
    nginx.ingress.kubernetes.io/enable-cors: "true"
    nginx.ingress.kubernetes.io/cors-allow-methods: "GET, POST, PUT, DELETE, OPTIONS"
    nginx.ingress.kubernetes.io/cors-allow-origin: "https://app.meudominio.local"
    
    # Rate limiting
    nginx.ingress.kubernetes.io/limit-rps: "100"
    
    # Whitelist de IPs
    nginx.ingress.kubernetes.io/whitelist-source-range: "10.0.0.0/8,192.168.0.0/16"
    
    # Autenticação basica
    nginx.ingress.kubernetes.io/auth-type: basic
    nginx.ingress.kubernetes.io/auth-secret: basic-auth
    
    # SSL backend
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
    
    # Rewrite
    nginx.ingress.kubernetes.io/rewrite-target: /$2
    nginx.ingress.kubernetes.io/use-regex: "true"
```

---

## Configuração de Ingress com Traefik (K3s)

### Ingress Básico com Traefik

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-traefik
  namespace: production
  annotations:
    traefik.ingress.kubernetes.io/router.entrypoints: web,websecure
    traefik.ingress.kubernetes.io/router.tls: "true"
spec:
  rules:
  - host: app.meudominio.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: minha-app
            port:
              number: 80
```

### Annotations do Traefik

```yaml
metadata:
  annotations:
    # Entrypoints
    traefik.ingress.kubernetes.io/router.entrypoints: web,websecure
    
    # TLS
    traefik.ingress.kubernetes.io/router.tls: "true"
    
    # Middleware
    traefik.ingress.kubernetes.io/router.middlewares: 
      production-rate-limit@kubernetescrd,production-auth@kubernetescrd
    
    # Prioridade (default: 0)
    traefik.ingress.kubernetes.io/router.priority: "10"
    
    # Path stripping
    traefik.ingress.kubernetes.io/rewrite-target: "/"
```

### Middleware Traefik (Rate Limit + Auth)

```yaml
apiVersion: traefik.containo.us/v1alpha1
kind: Middleware
metadata:
  name: rate-limit
  namespace: production
spec:
  rateLimit:
    average: 100
    burst: 50
---
apiVersion: traefik.containo.us/v1alpha1
kind: Middleware
metadata:
  name: auth
  namespace: production
spec:
  basicAuth:
    secret: basic-auth
---
apiVersion: traefik.containo.us/v1alpha1
kind: Middleware
metadata:
  name: headers
  namespace: production
spec:
  headers:
    customRequestHeaders:
      X-Forwarded-Proto: "https"
    sslRedirect: true
    stsSeconds: 31536000
    stsIncludeSubdomains: true
    stsPreload: true
    contentTypeNosniff: true
    browserXssFilter: true
```

---

## TLS/SSL com cert-manager

### Instalação do cert-manager

```bash
# Instalar via YAML
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.14.0/cert-manager.yaml

# Verificar
kubectl get pods -n cert-manager

# Instalar via Helm
helm repo add jetstack https://charts.jetstack.io
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --set installCRDs=true
```

### ClusterIssuer para Let's Encrypt

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    # Servidor de produção
    server: https://acme-v02.api.letsencrypt.org/directory
    
    # Para teste (sem limites de rate):
    # server: https://acme-staging-v02.api.letsencrypt.org/directory
    
    email: admin@meudominio.local
    privateKeySecretRef:
      name: letsencrypt-prod-account-key
    solvers:
    - http01:
        ingress:
          class: nginx
      # Opcional: seletor de namespaces
      # selector:
      #   dnsNames:
      #   - "*.meudominio.local"
```

### ClusterIssuer para CA Interna (Hashicorp Vault)

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: vault-issuer
spec:
  vault:
    server: https://vault.meudominio.local:8200
    path: pki/sign/kubernetes
    auth:
      kubernetes:
        mountPath: /v1/auth/kubernetes
        role: cert-manager
        secretRef:
          name: vault-token
          key: token
```

### Ingress com TLS Automático

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-com-tls
  namespace: production
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    cert-manager.io/acme-challenge-type: http01
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - app.meudominio.local
    secretName: app-tls  # Será criado pelo cert-manager
  rules:
  - host: app.meudominio.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: minha-app
            port:
              number: 80
```

### Certificado Manual

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: wildcard-cert
  namespace: production
spec:
  secretName: wildcard-tls
  duration: 2160h  # 90 dias
  renewBefore: 360h  # 15 dias antes
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
  - "*.meudominio.local"
  - meudominio.local
```

---

## Regras de Roteamento Avançadas

### Path-based Routing com Regex

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: path-routing
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/use-regex: "true"
    nginx.ingress.kubernetes.io/rewrite-target: /$2
spec:
  ingressClassName: nginx
  rules:
  - host: api.meudominio.local
    http:
      paths:
      - path: /users(/|$)(.*)
        pathType: ImplementationSpecific
        backend:
          service:
            name: user-service
            port:
              number: 80
      - path: /orders(/|$)(.*)
        pathType: ImplementationSpecific
        backend:
          service:
            name: order-service
            port:
              number: 80
      - path: /payments(/|$)(.*)
        pathType: ImplementationSpecific
        backend:
          service:
            name: payment-service
            port:
              number: 80
```

### Canary Deployments (Nginx)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-stable
  namespace: production
spec:
  ingressClassName: nginx
  rules:
  - host: app.meudominio.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-stable
            port:
              number: 80
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-canary
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/canary: "true"
    nginx.ingress.kubernetes.io/canary-weight: "10"  # 10% do tráfego
spec:
  ingressClassName: nginx
  rules:
  - host: app.meudominio.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: app-canary
            port:
              number: 80
```

### gRPC com Nginx Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: grpc-ingress
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/backend-protocol: "GRPC"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - grpc.meudominio.local
    secretName: grpc-tls
  rules:
  - host: grpc.meudominio.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: grpc-service
            port:
              number: 50051
```

---

## Exposição de Serviços

### Service do Tipo ClusterIP (padrão para Ingress)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: minha-app
  namespace: production
spec:
  selector:
    app: minha-app
  ports:
  - port: 80
    targetPort: 8080
    protocol: TCP
  type: ClusterIP
```

### NodePort (acesso direto sem Ingress)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: minha-app-nodeport
  namespace: production
spec:
  selector:
    app: minha-app
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080
  type: NodePort
```

### LoadBalancer (para clouds)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: minha-app-lb
  namespace: production
spec:
  selector:
    app: minha-app
  ports:
  - port: 80
    targetPort: 8080
  type: LoadBalancer
```

---

## Troubleshooting de Ingress

### Checklist de Diagnóstico

```bash
# 1. Verificar se o Ingress Controller esta rodando
kubectl get pods -n ingress-nginx
kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik

# 2. Verificar o recurso Ingress
kubectl get ingress -A
kubectl describe ingress <nome> -n <namespace>

# 3. Verificar se o Service existe e tem endpoints
kubectl get svc <service-name> -n <namespace>
kubectl get endpoints <service-name> -n <namespace>

# 4. Verificar se os Pods estao rodando
kubectl get pods -n <namespace> -l app=<sua-app>
kubectl logs <pod-name> -n <namespace>

# 5. Testar a resolução de DNS
host app.meudominio.local
dig app.meudominio.local

# 6. Testar conectividade
curl -v http://<NODE_IP>:30080/
curl -v -H "Host: app.meudominio.local" http://<NODE_IP>:30080/
```

### Problemas Comuns

#### 1. 404 Not Found

```bash
# Causas:
# - Service name ou port incorretos no Ingress
# - Path nao corresponde ao que a aplicação espera
# - Ingress Controller nao configurado no cluster

# Verificar:
kubectl describe ingress <nome>
kubectl get svc -n <namespace>
kubectl describe svc <nome> -n <namespace>
```

#### 2. 502 Bad Gateway

```bash
# Causas:
# - Pod nao esta respondendo
# - Health check falhando
# - Timeout muito baixo

# Verificar:
kubectl get endpoints <service> -n <namespace>
kubectl exec -it <pod> -- wget -qO- http://localhost:8080/health
kubectl logs <pod> -n <namespace>

# Aumentar timeout no ingress:
# nginx.ingress.kubernetes.io/proxy-read-timeout: "120"
```

#### 3. Certificado TLS não funciona

```bash
# Verificar certificado
kubectl get certificate -A
kubectl describe certificate <nome> -n <namespace>
kubectl get secret <secret-name> -n <namespace>

# Verificar logs do cert-manager
kubectl logs -n cert-manager -l app=cert-manager

# Verificar se o ClusterIssuer esta configurado
kubectl get clusterissuer
kubectl describe clusterissuer letsencrypt-prod

# Testar renovação manual
kubectl cert-manager renew <cert-name>
```

#### 4. TLS/SSL - Handshake Error

```bash
# Verificar conteúdo do secret
kubectl get secret <tls-secret> -n <namespace> -o yaml

# Verificar se o certificado é valido
kubectl get secret <tls-secret> -n <namespace> \
  -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -text

# Verificar data de expiração
kubectl get secret <tls-secret> -n <namespace> \
  -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -noout -enddate
```

#### 5. SSL Básico no Nginx Ingress (terminação TLS manual)

Se preferir gerenciar certificados manualmente em vez de usar cert-manager:

```bash
# Criar secret TLS manualmente
kubectl create secret tls meu-cert-tls \
  --cert=certificado.pem \
  --key=chave-privada.pem \
  -n production
```

#### 6. Rate Limiting atingido

```bash
# Verificar logs do ingress controller
kubectl logs -n ingress-nginx -l app.ingress.nginx -f | grep -i "limit"

# Ajustar limites ou verificar whitelist
# nginx.ingress.kubernetes.io/limit-rps: "200"
```

### Logs do Ingress Controller

```bash
# Nginx
kubectl logs -n ingress-nginx -l app.ingress.nginx -f
kubectl logs -n ingress-nginx -l app.ingress.nginx --tail=100

# Traefik
kubectl logs -n kube-system -l app.kubernetes.io/name=traefik -f
kubectl logs -n kube-system -l app.kubernetes.io/name=traefik --tail=100

# Acessar shell do Nginx
kubectl exec -n ingress-nginx -it deployment/ingress-nginx-controller -- /bin/bash
cat /etc/nginx/nginx.conf  # Ver configuração gerada
```

---

## Integração com GitLab e Deployments

### .gitlab-ci.yml com Deploy via Ingress

```yaml
image: alpine/k8s:latest

stages:
  - build
  - deploy
  - verify

variables:
  KUBE_NAMESPACE: production
  APP_NAME: minha-app
  DOMAIN: app.meudominio.local

before_script:
  - kubectl config use-context k3s-context

build:
  stage: build
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
  only:
    - main

deploy:
  stage: deploy
  script:
    # Atualizar deployment
    - kubectl set image deployment/$APP_NAME app=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
      -n $KUBE_NAMESPACE
    
    # Aguardar rollout
    - kubectl rollout status deployment/$APP_NAME -n $KUBE_NAMESPACE --timeout=5m
    
    # Garantir que o ingress existe
    - kubectl apply -f k8s/ingress.yaml -n $KUBE_NAMESPACE
    
    # Verificar certificado TLS
    - kubectl get certificate $APP_NAME-tls -n $KUBE_NAMESPACE -o jsonpath='{.status.conditions[0].message}'
  only:
    - main
  environment:
    name: production
    url: https://$DOMAIN

verify:
  stage: verify
  script:
    # Health check via ingress
    - apk add --no-cache curl
    - for i in $(seq 1 10); do
        curl -sf -o /dev/null -w "%{http_code}" https://$DOMAIN/health && break;
        sleep 5;
      done
    - echo "Deploy verificado com sucesso"
  only:
    - main
```

### Template de Ingress para CI/CD

```yaml
# k8s/ingress.yaml - Template usado no pipeline
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ${CI_PROJECT_NAME}-ingress
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "120"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - ${CI_ENVIRONMENT_URL}
    secretName: ${CI_PROJECT_NAME}-tls
  rules:
  - host: ${CI_ENVIRONMENT_URL}
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: ${CI_PROJECT_NAME}
            port:
              number: 80
```

---

> **Autor:** Paulo Evaristo  
> **Baseado em:** Experiência prática com K3s, Nginx Ingress, Traefik e cert-manager  
> **Blog:** redesheterogeneas.blogspot.com  
> **Ambiente:** Clusters Kubernetes on-premise e K3s

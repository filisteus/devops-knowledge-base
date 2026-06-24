# K3s - Kubernetes Leve para Homelab e Produção

> Guia prático de instalação, configuração e troubleshooting do K3s,
> baseado em experiência real com clusters leves e ambientes on-premise.

## Sumário

1. [Arquitetura do K3s vs Kubernetes Completo](#arquitetura-do-k3s-vs-kubernetes-completo)
2. [Instalação e Configuração](#instalação-e-configuração)
3. [Casos de Uso](#casos-de-uso)
4. [Ingress Controllers (Traefik)](#ingress-controllers-traefik)
5. [Backup e Restore (etcd)](#backup-e-restore-etcd)
6. [Troubleshooting Comum](#troubleshooting-comum)
7. [Integração com GitLab CI/CD](#integração-com-gitlab-cicd)
8. [Exemplos de Deployments](#exemplos-de-deployments)

---

## Arquitetura do K3s vs Kubernetes Completo

### Diferenças Principais

| Característica          | K3s                          | Kubernetes (K8s) Completo    |
|-------------------------|------------------------------|-------------------------------|
| Tamanho do binário      | ~60 MB (single binary)       | ~1 GB+ (múltiplos componentes)|
| Database                | SQLite (padrão) ou etcd      | etcd obrigatório              |
| Container runtime       | containerd                   | containerd, CRI-O, Docker     |
| Ingress                 | Traefik (padrão, substituível)| Nginx Ingress (comum)        |
| Service LB              | ServiceLB (incluso)          | MetalLB ou cloud LB           |
| CNI                     | Flannel (padrão, substituível)| Calico, Flannel, Cilium      |
| HA                      | Embedded etcd (v1.19+)       | etcd externo                  |
| Recursos mínimos        | 512 MB RAM, 1 CPU            | 2 GB RAM, 2 CPUs              |
| Gerenciamento           | `k3s` CLI                    | `kubeadm`, `kubectl`          |
| Componentes extras      | HelmChart CRD, Traefik       | Nenhum (instalação vanilla)   |

### Quando Usar K3s

- **Homelab**: Perfeito para cluster de estudos com recursos limitados
- **Edge computing**: Dispositivos com pouca memória/CPU (Raspberry Pi, thin clients)
- **Ambientes de desenvolvimento**: Rápido de provisionar e destruir
- **Produção leve**: Aplicações que não exigem HA complexo
- **IoT**: Dispositivos embarcados com Linux

### Quando Usar Kubernetes Completo

- **Produção enterprise**: Múltiplos nós, HA, isolamento de carga
- **Grande escala**: Centenas de nós e milhares de pods
- **Ambientes regulados**: Requisitos específicos de auditoria e compliance
- **Cloud-native**: EKS, AKS, GKE (gerenciados)

### Componentes Removidos no K3s

O K3s remove componentes menos usados e substitui por alternativas mais leves:

| Componente K8s          | Substituído por              |
|-------------------------|------------------------------|
| kube-apiserver          | k3s server (embutido)        |
| kube-controller-manager | k3s server (embutido)        |
| kube-scheduler          | k3s server (embutido)        |
| etcd                    | SQLite ou embedded etcd      |
| kube-proxy              | iptables/ipvs (simplificado) |
| CoreDNS                 | Incluso                      |
| Flannel/Calico          | Flannel (padrão)             |
| Ingress Controller      | Traefik (padrão)             |
| Cloud Controller Manager| Incluso                      |

---

## Instalação e Configuração

### Pré-requisitos

```bash
# Hardware mínimo
# - 512 MB RAM (1 GB recomendado)
# - 1 CPU (2 recomendado)
# - 5 GB de disco

# Sistema operacional
# - RHEL/CentOS 8+
# - Ubuntu 20.04+
# - Debian 11+
# - Raspberry Pi OS (ARM)

# Desabilitar swap (obrigatório para Kubernetes)
swapoff -a
sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# Configurar módulos do kernel
cat <<EOF | tee /etc/modules-load.d/k3s.conf
overlay
br_netfilter
EOF

modprobe overlay
modprobe br_netfilter

# Configurar sysctl
cat <<EOF | tee /etc/sysctl.d/k3s.conf
net.bridge.bridge-nf-call-iptables = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward = 1
EOF

sysctl --system
```

### Instalação do Server (Control Plane)

```bash
# Instalação padrão (SQLite)
curl -sfL https://get.k3s.io | sh -

# Instalação com etcd (HA-ready)
curl -sfL https://get.k3s.io | sh -s - server \
  --cluster-init \
  --write-kubeconfig-mode 644

# Instalação com opções customizadas
curl -sfL https://get.k3s.io | sh -s - server \
  --disable=traefik \              # Se quiser outro ingress
  --disable=servicelb \            # Se quiser outro LB
  --write-kubeconfig-mode 644 \
  --kube-apiserver-arg="--advertise-address=192.168.1.100" \
  --node-name="k3s-master-01" \
  --token="meu-token-seguro-aqui"

# Verificar instalação
k3s kubectl get nodes
k3s kubectl get pods --all-namespaces

# Configurar kubeconfig
cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
chmod 600 ~/.kube/config
export KUBECONFIG=~/.kube/config
```

### Instalação do Agent (Worker Node)

```bash
# No worker node, executar:
curl -sfL https://get.k3s.io | K3S_URL=https://<SERVER_IP>:6443 \
  K3S_TOKEN=<TOKEN> sh -

# O token esta em /var/lib/rancher/k3s/server/node-token no server

# Verificar no server
kubectl get nodes
```

### Configuração de Múltiplos Servers (HA com etcd)

```bash
# Server 1 (iniciar com cluster-init)
curl -sfL https://get.k3s.io | sh -s - server \
  --cluster-init \
  --token=meu-token \
  --write-kubeconfig-mode 644

# Server 2 e 3 (juntar ao cluster)
curl -sfL https://get.k3s.io | sh -s - server \
  --server=https://<SERVER1_IP>:6443 \
  --token=meu-token \
  --write-kubeconfig-mode 644

# Agentes se conectam ao LB (pode ser HAProxy em frente aos 3 servers)
curl -sfL https://get.k3s.io | K3S_URL=https://<LB_IP>:6443 \
  K3S_TOKEN=meu-token sh -
```

---

## Casos de Uso

### Homelab - Cluster de Estudos

Configuração típica para homelab:

- 1 server node (Raspberry Pi 4, 4 GB RAM)
- 2-3 agent nodes (Raspberry Pi 3/4, 2-4 GB RAM)
- Armazenamento: Longhorn ou NFS
- Ingress: Traefik (padrão) com cert-manager
- Monitoramento: Prometheus + Grafana
- Aplicações: WordPress, GitLab Runner, Portainer, Nextcloud

### Produção Leve - Aplicações Internas

- 3 server nodes (HA com etcd embutido)
- 3-5 agent nodes
- Armazenamento: NFS existente ou Rook/Ceph
- Backup: Velero + S3/MinIO
- CI/CD: GitLab Runner (Kubernetes executor)
- Aplicações: APIs REST, dashboards internos, ferramentas de DevOps

---

## Ingress Controllers (Traefik)

### Traefik Padrão do K3s

O K3s já instala o Traefik por padrão como ingress controller. 

```bash
# Verificar Traefik
kubectl get pods -n kube-system | grep traefik
kubectl get svc -n kube-system traefik

# Expor porta HTTP/HTTPS
kubectl patch svc traefik -n kube-system -p '{
  "spec": {
    "type": "LoadBalancer",
    "ports": [
      {"name": "http", "port": 80, "nodePort": 30080},
      {"name": "https", "port": 443, "nodePort": 30443}
    ]
  }
}'
```

### Exemplo de Ingress com Traefik

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: minha-app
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

### Substituindo Traefik por Nginx Ingress

```bash
# Instalar K3s sem Traefik
curl -sfL https://get.k3s.io | sh -s - --disable=traefik

# Instalar Nginx Ingress
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/baremetal/deploy.yaml
```

---

## Backup e Restore (etcd)

### Backup usando k3s etcd-snapshot

```bash
# Snapshot manual
k3s etcd-snapshot save --name meu-snapshot-$(date +%Y%m%d)

# Listar snapshots
k3s etcd-snapshot list

# Snapshot automático (configurado via flags de instalação)
# --etcd-snapshot-schedule-cron="0 */6 * * *"
# --etcd-snapshot-retention=10

# Ao instalar com snapshot schedule:
curl -sfL https://get.k3s.io | sh -s - server \
  --cluster-init \
  --etcd-snapshot-schedule-cron="0 */6 * * *" \
  --etcd-snapshot-retention=10 \
  --etcd-snapshot-dir=/var/lib/rancher/k3s/server/db/snapshots
```

### Script de Backup Automatizado

```bash
#!/usr/bin/env bash
# backup_k3s.sh - Backup do etcd do K3s
set -euo pipefail

readonly BACKUP_DIR="/backup/k3s"
readonly RETENTION_DAYS=30
readonly DATE=$(date +%Y%m%d_%H%M%S)

main() {
    mkdir -p "${BACKUP_DIR}"
    
    echo "[$(date)] Iniciando backup do K3s etcd..."
    
    # Verificar se eh server node
    if ! systemctl is-active --quiet k3s; then
        echo "[$(date)] Este no nao eh um server K3s, pulando backup etcd"
        # Fazer backup do kubeconfig pelo menos
        cp /etc/rancher/k3s/k3s.yaml "${BACKUP_DIR}/kubeconfig_${DATE}.yaml"
        exit 0
    fi
    
    # Snapshot via k3s
    k3s etcd-snapshot save \
      --etcd-snapshot-dir="${BACKUP_DIR}" \
      --name "etcd_${DATE}"
    
    local snapshot_file="${BACKUP_DIR}/etcd_${DATE}"
    echo "[$(date)] Snapshot criado: ${snapshot_file}"
    
    # Backup do kubeconfig
    cp /etc/rancher/k3s/k3s.yaml "${BACKUP_DIR}/kubeconfig_${DATE}.yaml"
    
    # Remover backups antigos
    find "${BACKUP_DIR}" -name "etcd_*" -mtime +"${RETENTION_DAYS}" -delete
    find "${BACKUP_DIR}" -name "kubeconfig_*" -mtime +"${RETENTION_DAYS}" -delete
    
    echo "[$(date)] Backup concluido. Backups mantidos por ${RETENTION_DAYS} dias."
}

main "$@"
```

### Restore

```bash
# Parar K3s
systemctl stop k3s

# Restaurar do snapshot
k3s server \
  --cluster-reset \
  --cluster-reset-restore-path=/backup/k3s/etcd_20240101_120000

# Iniciar K3s
systemctl start k3s

# Verificar
k3s kubectl get nodes
k3s kubectl get pods --all-namespaces
```

---

## Troubleshooting Comum

### 1. K3s não inicia

```bash
# Verificar logs
journalctl -u k3s -n 100 --no-pager
journalctl -u k3s-agent -n 100 --no-pager  # No agent

# Verificar serviço
systemctl status k3s

# Verificar porta 6443
ss -tulpn | grep 6443

# Verificar containerd
crictl ps
crictl info
```

### 2. Nó não se junta ao cluster

```bash
# Verificar conectividade
curl -k https://<SERVER_IP>:6443/ping

# Verificar token
cat /var/lib/rancher/k3s/server/node-token

# Reinstalar agent com verbose
curl -sfL https://get.k3s.io | \
  K3S_URL=https://<SERVER_IP>:6443 \
  K3S_TOKEN=<TOKEN> \
  K3S_DEBUG=true sh -

# Verificar logs do agent no servidor
journalctl -u k3s-agent -n 50 --no-pager
```

### 3. Pods em CrashLoopBackOff

```bash
# Verificar pods
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
kubectl logs <pod-name> -c <container-name>

# Verificar eventos
kubectl get events --sort-by='.lastTimestamp'
```

### 4. Problemas de Rede (Flannel)

```bash
# Verificar pods de rede
kubectl get pods -n kube-system -l k8s-app=flannel

# Verificar rotas
ip route show
ip link show cni0
ip link show flannel.1

# Verificar iptables
iptables -L -n -t nat | grep -E "FLANNEL|KUBE"
```

### 5. Certificado Expirado

```bash
# Verificar expiração dos certificados
k3s check-config

# Dentro do container:
openssl x509 -in /var/lib/rancher/k3s/server/tls/server-ca.crt -noout -dates
openssl x509 -in /var/lib/rancher/k3s/server/tls/client-ca.crt -noout -dates

# Se expirado, renovar:
k3s certificate rotate
systemctl restart k3s
```

---

## Integração com GitLab CI/CD

### Instalação do GitLab Runner no K3s

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: gitlab-runner
  namespace: gitlab-runner
spec:
  replicas: 1
  selector:
    matchLabels:
      app: gitlab-runner
  template:
    metadata:
      labels:
        app: gitlab-runner
    spec:
      serviceAccountName: gitlab-runner
      containers:
      - name: gitlab-runner
        image: gitlab/gitlab-runner:latest
        command:
        - /usr/bin/gitlab-runner
        args:
        - run
        env:
        - name: CI_SERVER_URL
          value: "https://gitlab.example.com"
        - name: REGISTRATION_TOKEN
          valueFrom:
            secretKeyRef:
              name: gitlab-runner-secret
              key: token
        - name: RUNNER_EXECUTOR
          value: "kubernetes"
        - name: KUBERNETES_NAMESPACE
          value: "gitlab-runner"
        volumeMounts:
        - name: config
          mountPath: /etc/gitlab-runner
      volumes:
      - name: config
        emptyDir: {}
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: gitlab-runner
  namespace: gitlab-runner
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: gitlab-runner
  namespace: gitlab-runner
rules:
- apiGroups: [""]
  resources: ["pods", "pods/exec", "pods/log", "secrets", "configmaps"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: gitlab-runner
  namespace: gitlab-runner
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: gitlab-runner
subjects:
- kind: ServiceAccount
  name: gitlab-runner
  namespace: gitlab-runner
```

### .gitlab-ci.yml para Deploy no K3s

```yaml
image: alpine/k8s:latest

stages:
  - build
  - deploy

variables:
  KUBE_NAMESPACE: production
  APP_NAME: minha-aplicação
  IMAGE_TAG: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

before_script:
  - kubectl config use-context k3s-context

build:
  stage: build
  script:
    - docker build -t $IMAGE_TAG .
    - docker push $IMAGE_TAG
  only:
    - main

deploy:
  stage: deploy
  script:
    - kubectl set image deployment/$APP_NAME app=$IMAGE_TAG -n $KUBE_NAMESPACE
    - kubectl rollout status deployment/$APP_NAME -n $KUBE_NAMESPACE
  only:
    - main
  environment:
    name: production
    url: https://app.meudominio.local
```

---

## Exemplos de Deployments

### Aplicação Web Simples

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-app
  template:
    metadata:
      labels:
        app: nginx-app
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-app
  namespace: production
spec:
  selector:
    app: nginx-app
  ports:
  - port: 80
    targetPort: 80
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nginx-app
  namespace: production
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  tls:
  - hosts:
    - nginx-app.meudominio.local
    secretName: nginx-app-tls
  rules:
  - host: nginx-app.meudominio.local
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: nginx-app
            port:
              number: 80
```

### Aplicação Stateful (PostgreSQL)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: database
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:16-alpine
        env:
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-secret
              key: password
        - name: POSTGRES_DB
          value: myapp
        - name: PGDATA
          value: /var/lib/postgresql/data/pgdata
        ports:
        - containerPort: 5432
        volumeMounts:
        - name: postgres-data
          mountPath: /var/lib/postgresql/data
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
  volumeClaimTemplates:
  - metadata:
      name: postgres-data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
      storageClassName: local-path  # Storage padrao do K3s
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
  namespace: database
spec:
  selector:
    app: postgres
  ports:
  - port: 5432
    targetPort: 5432
```

---

## Comandos Rápidos

```bash
# Gestao do K3s
k3s check-config                # Verificar configuração
k3s kubectl get nodes           # Ver nos
k3s kubectl get pods -A         # Ver todos os pods
k3s etcd-snapshot list          # Listar snapshots
k3s certificate rotate          # Rotacionar certificados

# Logs
journalctl -u k3s -f            # Seguir logs do server
journalctl -u k3s-agent -f      # Seguir logs do agent
k3s kubectl logs -n kube-system -l app=traefik

# Config
cat /etc/rancher/k3s/k3s.yaml   # Kubeconfig
cat /var/lib/rancher/k3s/server/node-token  # Token

# Storage padrao (local-path)
kubectl get sc
kubectl describe sc local-path
```

---

> **Autor:** Paulo Evaristo  
> **Baseado em:** Experiência prática com K3s em homelab e ambientes de desenvolvimento  
> **Blog:** redesheterogeneas.blogspot.com  
> **Artigos relacionados:** Docker (no blog), Kubernetes, Helm, GitLab CI/CD

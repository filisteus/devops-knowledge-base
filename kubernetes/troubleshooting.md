# Troubleshooting Kubernetes - Guia Prático de Diagnóstico

> Guia completo de troubleshooting para clusters Kubernetes e K3s,
> baseado em experiência prática com debug de pods, rede, storage e kubelet.

## Sumário

1. [Fluxo de Diagnóstico](#fluxo-de-diagnóstico)
2. [Debug de Pods](#debug-de-pods)
3. [Análise de Logs e Eventos](#análise-de-logs-e-eventos)
4. [Problemas de Rede](#problemas-de-rede)
5. [Problemas de Storage](#problemas-de-storage)
6. [Resource Quotas e Limits](#resource-quotas-e-limits)
7. [Troubleshooting do Kubelet](#troubleshooting-do-kubelet)
8. [Comandos Essenciais](#comandos-essenciais)

---

## Fluxo de Diagnóstico

```mermaid
flowchart TD
    A[Problema no Cluster] --> B{Onde esta o problema?}
    
    B -->|Pod nao inicia| C[Debug de Pod]
    B -->|Rede falhando| D[Debug de Rede]
    B -->|Storage falhando| E[Debug de Storage]
    B -->|No com problemas| F[Debug de No/Kubelet]
    B -->|Recurso nao cria| G[Debug de Quotas/RBAC]
    
    C --> C1{Estado do Pod}
    C1 -->|CrashLoopBackOff| C2[Ver logs do container]
    C1 -->|ImagePullBackOff| C3[Verificar imagem/tag]
    C1 -->|Pending| C4[Verificar recursos/nos]
    C1 -->|ErrImagePull| C5[Verificar registry/credenciais]
    C1 -->|CreateContainerError| C6[Verificar configuração]
    C1 -->|Init:Error| C7[Verificar init containers]
    C1 -->|Evicted| C8[Verificar recursos do no]
    
    C2 --> C9[kubectl logs -f pod]
    C2 --> C10[kubectl logs pod --previous]
    C3 --> C11[Verificar nome da imagem]
    C3 --> C12[Verificar imagePullSecrets]
    C4 --> C13[kubectl describe pod]
    C4 --> C14[Verificar node resources]
    
    D --> D1{Qual sintoma de rede?}
    D1 -->|DNS nao resolve| D2[Verificar CoreDNS]
    D1 -->|Service inacessivel| D3[Verificar endpoints/kube-proxy]
    D1 -->|Pod nao pinga outro Pod| D4[Verificar CNI/NetworkPolicy]
    D1 -->|Ingress nao funciona| D5[Verificar Ingress Controller]
    
    D2 --> D6[kubectl logs -n kube-system -l k8s-app=kube-dns]
    D3 --> D7[kubectl get endpoints service]
    D3 --> D8[kubectl get svc -A]
    D4 --> D9[kubectl get pods -n kube-system -l app=flannel]
    
    E --> E1{Problema de Storage}
    E1 -->|PVC Pending| E2[Verificar StorageClass]
    E1 -->|Pod nao monta volume| E3[Verificar PV/PVC status]
    E1 -->|Pod com erro de mount| E4[Verificar fstab/no]
    
    F --> F1[Verificar status do no]
    F --> F2[Verificar kubelet]
    F --> F3[Verificar containerd]
    
    G --> G1[Verificar ResourceQuota]
    G --> G2[Verificar LimitRange]
    G --> G3[Verificar RBAC/ServiceAccount]
```

---

## Debug de Pods

### 1. CrashLoopBackOff

O pod está reiniciando constantemente.

```bash
# 1. Ver logs do container atual
kubectl logs <pod-name> -n <namespace>

# 2. Ver logs do container anterior (antes do crash)
kubectl logs <pod-name> --previous -n <namespace>

# 3. Descrição detalhada (mostra eventos e último estado)
kubectl describe pod <pod-name> -n <namespace>

# 4. Ver eventos recentes do namespace
kubectl get events -n <namespace> --sort-by='.lastTimestamp'

# 5. Verificar o que o container retornou
kubectl get pod <pod-name> -n <namespace> -o yaml | grep -A5 "lastState"

# 6. Executar comandos dentro do container (se estiver rodando)
kubectl exec -it <pod-name> -n <namespace> -- /bin/sh

# 7. Copiar arquivos do pod para análise local
kubectl cp <pod-name>:/var/log/app.log ./app.log -n <namespace>
```

**Causas comuns:**
- Aplicação lançando exceção na inicialização
- Variáveis de ambiente ausentes ou incorretas
- ConfigMap/Secret não encontrado
- Dependência (banco, API) não disponível
- Porta sendo usada por outro processo
- Permissão insuficiente no filesystem

### 2. ImagePullBackOff / ErrImagePull

O Kubernetes não consegue baixar a imagem do container.

```bash
# 1. Verificar erro especifico
kubectl describe pod <pod-name> -n <namespace> | grep -A10 "Events:"

# 2. Testar pull manualmente no no
crictl pull <imagem>:<tag>

# 3. Verificar se a tag existe
# curl -X GET https://registry.example.com/v2/<imagem>/tags/list

# 4. Verificar credenciais do registry
kubectl get secret <secret-name> -n <namespace> -o yaml
# O secret deve ter type: kubernetes.io/dockerconfigjson

# 5. Verificar imagePullSecrets no pod
kubectl get pod <pod-name> -n <namespace> -o yaml | grep imagePullSecrets -A2
```

**Causas comuns:**
- Nome ou tag da imagem incorreto
- Imagem em registry privado sem credenciais
- Registry inacessível (rede/firewall)
- Rate limit no Docker Hub excedido
- Imagem não existe (digitei errado)

**Solução para rate limit do Docker Hub:**

```yaml
# Secret para Docker Hub
kubectl create secret docker-registry regcred \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=<seu-user> \
  --docker-password=<seu-token> \
  --docker-email=<seu-email>

# No deployment:
spec:
  template:
    spec:
      imagePullSecrets:
      - name: regcred
```

### 3. Pod Pending

O pod não está sendo escalonado para nenhum nó.

```bash
# 1. Verificar por que esta pendente
kubectl describe pod <pod-name> -n <namespace>

# 2. Verificar recursos disponiveis nos nos
kubectl top nodes
kubectl describe node <node-name>

# 3. Verificar se o no tem taints que o pod nao tolera
kubectl describe node <node-name> | grep Taints
kubectl get pod <pod-name> -n <namespace> -o yaml | grep tolerations -A10

# 4. Verificar se o pod tem nodeSelector/affinity
kubectl get pod <pod-name> -n <namespace> -o yaml | grep -A5 "nodeSelector\|affinity"

# 5. Verificar ResourceQuota no namespace
kubectl get resourcequota -n <namespace>
kubectl describe resourcequota <quota-name> -n <namespace>
```

**Causas comuns:**
- CPU ou memória insuficiente nos nós
- Taints/Tolerations incompatíveis
- NodeSelector sem matching
- PVC não disponível (Pending)
- ResourceQuota excedida no namespace
- PodAntiAffinity muito restritivo

### 4. Init:Error / Init:CrashLoopBackOff

Container de inicialização falhou.

```bash
# Ver logs do init container
kubectl logs <pod-name> -c <init-container-name> -n <namespace>
kubectl logs <pod-name> -c <init-container-name> --previous -n <namespace>

# Descrever o init container
kubectl describe pod <pod-name> -n <namespace> | grep -A20 "Init Containers:"
```

### 5. Evicted

Pod foi removido por pressão de recursos.

```bash
# Ver motivo da eviccao
kubectl get events -n <namespace> --sort-by='.lastTimestamp' | grep Evicted

# Ver recursos do no
kubectl describe node <node-name> | grep -A5 "Conditions:"
kubectl top node <node-name>

# Solução: adicionar mais recursos ao no
# ou ajustar requests/limits dos pods
```

### 6. CreateContainerError

Erro ao criar o container (antes de executar).

```bash
# Ver descrição
kubectl describe pod <pod-name> -n <namespace>

# Causas comuns:
# - Comando/entrypoint invalido
# - Volume mount com path invalido
# - ConfigMap ou Secret montado nao existe
# - securityContext com configuracoes impossiveis
```

---

## Análise de Logs e Eventos

### Coleta de Logs

```bash
# Logs do container atual
kubectl logs <pod> -n <namespace>
kubectl logs <pod> -n <namespace> -c <container>

# Logs com timestamp
kubectl logs <pod> -n <namespace> --timestamps

# Logs desde um tempo
kubectl logs <pod> -n <namespace> --since=1h
kubectl logs <pod> -n <namespace> --since-time="2024-01-01T00:00:00Z"

# Seguir logs em tempo real
kubectl logs -f <pod> -n <namespace>

# Ultimas N linhas
kubectl logs <pod> -n <namespace> --tail=50

# Logs de múltiplos pods (label selector)
kubectl logs -l app=minha-app -n <namespace> --tail=10

# Logs de pods anteriores (apos crash)
kubectl logs <pod> --previous -n <namespace>
```

### Análise de Eventos

```bash
# Todos os eventos do namespace
kubectl get events -n <namespace>

# Eventos ordenados por tempo
kubectl get events --sort-by='.lastTimestamp' -n <namespace>
kubectl get events -n <namespace> --sort-by='.metadata.creationTimestamp'

# Eventos de Warning apenas
kubectl get events --field-selector type=Warning -n <namespace>

# Seguir eventos
kubectl get events -n <namespace> -w

# Eventos de um pod especifico
kubectl get events --field-selector involvedObject.name=<pod-name> -n <namespace>

# Eventos com wide output
kubectl get events -n <namespace> -o wide
```

### Auditoria

```bash
# Logs de auditoria do K3s
journalctl -u k3s | grep -i "audit\|denied\|error"
journalctl -u k3s-agent | grep -i "audit\|denied\|error"

# Logs do kube-apiserver (K8s completo)
kubectl logs -n kube-system -l component=kube-apiserver --tail=100
```

---

## Problemas de Rede

### 1. DNS não Resolve

CoreDNS não está respondendo ou pods não conseguem resolver nomes.

```bash
# Verificar pods do CoreDNS
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Logs do CoreDNS
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50

# Testar resolução de dentro de um pod
kubectl run test-dns --image=busybox -it --rm --restart=Never -- nslookup kubernetes.default.svc.cluster.local

# Verificar config do CoreDNS
kubectl get configmap coredns -n kube-system -o yaml

# Verificar service do DNS
kubectl get svc -n kube-system kube-dns
kubectl get endpoints -n kube-system kube-dns

# Teste alternativo:
kubectl run test-dns --image=busybox -it --rm --restart=Never -- cat /etc/resolv.conf
```

**Problema comum no K3s:**

```bash
# CoreDNS pode falhar se o Flannel nao estiver pronto
# Verificar:
kubectl get pods -n kube-system | grep -E "coredns|flannel"

# Solução: reiniciar CoreDNS
kubectl rollout restart -n kube-system deployment/coredns
```

### 2. Service Inacessível

Service não responde ou não encaminha para os pods.

```bash
# Verificar service e endpoints
kubectl get svc <service-name> -n <namespace>
kubectl get endpoints <service-name> -n <namespace>

# Se endpoints estiver vazio:
# - Verificar se os pods tem os labels corretos
kubectl get pods -n <namespace> --show-labels
kubectl describe svc <service-name> -n <namespace> | grep Selector

# Testar acesso ao service de dentro do cluster
kubectl run test-svc --image=busybox -it --rm --restart=Never -- wget -qO- http://<service-name>.<namespace>.svc.cluster.local

# Verificar kube-proxy (K8s completo)
kubectl get pods -n kube-system -l k8s-app=kube-proxy
kubectl logs -n kube-system -l k8s-app=kube-proxy --tail=20
```

### 3. Problemas de CNI (Flannel/Calico)

```bash
# K3s usa Flannel (ou Calico se configurado)
kubectl get pods -n kube-system -l app=flannel

# Verificar rotas nos nos
ip route show | grep flannel
ip link show flannel.1

# Verificar iptables
iptables -L -n -t nat | grep -E "FLANNEL|KUBE" | head -20
iptables -L -n -t filter | grep -E "FLANNEL|KUBE" | head -20

# Verificar logs do Flannel
kubectl logs -n kube-system -l app=flannel --tail=50

# Verificar se o containerd esta funcionando
crictl info
crictl pods
```

### 4. NetworkPolicy Bloqueando Tráfego

```bash
# Listar NetworkPolicies
kubectl get networkpolicy -A

# Ver regras detalhadas
kubectl describe networkpolicy <policy-name> -n <namespace>

# Testar conectividade com policy
# NDICAO: criar um namespace de teste sem policies
kubectl create namespace test-no-policy
kubectl run test --image=busybox -n test-no-policy -it --rm --restart=Never -- wget <target-service>
```

---

## Problemas de Storage

### 1. PVC Pending

PersistentVolumeClaim não consegue encontrar um volume.

```bash
# Verificar status
kubectl get pvc -n <namespace>
kubectl describe pvc <pvc-name> -n <namespace>

# Verificar StorageClasses disponiveis
kubectl get storageclass
kubectl describe storageclass <sc-name>

# Verificar PVs disponiveis
kubectl get pv
kubectl describe pv <pv-name>

# No K3s, storage padrao e local-path
kubectl get sc local-path
kubectl describe sc local-path
```

**Causas comuns:**
- StorageClass não encontrada
- PV insuficiente (tamanho, access mode)
- StorageClass não definida como default
- Provisioner dinâmico não instalado

### 2. Pod com Erro de Mount

```bash
# Verificar descrição do pod para erro de volume
kubectl describe pod <pod-name> -n <namespace> | grep -A10 "Volumes:\|Mounts:"

# Verificar eventos
kubectl get events -n <namespace> --sort-by='.lastTimestamp' | grep -i "volume\|mount"

# Verificar se o diretorio existe no no
# Entrar no no e verificar:
ls -la /var/lib/rancher/k3s/storage/  # K3s local-path

# Verificar permissoes
# Se for NFS, verificar export e firewall no server NFS
showmount -e <nfs-server>
```

### 3. PV não é Liberado

Quando um PVC é deletado, o PV pode ficar com status Released.

```bash
# Verificar PVs
kubectl get pv

# PV Released - reciclar para Available
kubectl patch pv <pv-name> -p '{"spec":{"claimRef": null}}'

# Se quiser deletar o PV
kubectl delete pv <pv-name>
```

---

## Resource Quotas e Limits

### Verificando Quotas

```bash
# Listar quotas
kubectl get resourcequota -A

# Detalhar quota
kubectl describe resourcequota <quota-name> -n <namespace>

# Listar limit ranges
kubectl get limitrange -A
kubectl describe limitrange <limitrange-name> -n <namespace>
```

### Sintomas de Quota Atingida

```bash
# Pod fica Pending com evento: FailedCreateResourceQuota
kubectl get events -n <namespace> | grep -i "quota\|exceeded\|limit"

# Verificar uso atual vs quota
kubectl get resourcequota -n <namespace> -o yaml

# Exemplo de saida:
# status:
#   hard:
#     requests.cpu: "4"
#     requests.memory: 8Gi
#     limits.cpu: "8"
#     limits.memory: 16Gi
#   used:
#     requests.cpu: "3.5"
#     requests.memory: 6Gi
#     limits.cpu: "7"
#     limits.memory: 14Gi
```

### Debug de Resource Requests/Limits

```bash
# Verificar requests/limits efetivos de um pod
kubectl get pod <pod-name> -n <namespace> -o yaml | grep -A10 "resources:"

# Verificar uso real vs requests
kubectl top pod <pod-name> -n <namespace>

# Verificar se o no tem recursos
kubectl describe node <node-name> | grep -A10 "Allocated resources:"

# Forcar calculo de recursos disponiveis
kubectl describe node | grep -E "cpu|memory" | head -10
```

### OOMKilled (Out of Memory)

```bash
# Pod morto por falta de memória
kubectl describe pod <pod-name> -n <namespace> | grep -A5 "State:"

# Exemplo:
# State:          Running
#   Started:      ...
# Last State:     Terminated
#   Reason:       OOMKilled
#   Exit Code:    137

# Soluções:
# 1. Aumentar limits.memory
# 2. Otimizar aplicação (memory leak?)
# 3. Verificar se ha memory leak com:
kubectl exec -it <pod-name> -n <namespace> -- top
kubectl exec -it <pod-name> -n <namespace> -- cat /proc/meminfo
```

---

## Troubleshooting do Kubelet

### K3s Server/Agent

```bash
# Verificar status
systemctl status k3s
systemctl status k3s-agent

# Logs
journalctl -u k3s -n 100 --no-pager
journalctl -u k3s-agent -n 100 --no-pager

# Seguir logs
journalctl -u k3s -f

# Verificar portas
ss -tulpn | grep -E "6443|10250|10251|10252"

# Verificar containerd
crictl info
crictl pods | head -10
```

### Kubernetes Completo (kubeadm)

```bash
# Verificar status
systemctl status kubelet

# Logs
journalctl -u kubelet -n 100 --no-pager
journalctl -u kubelet -f

# Verificar config
kubelet --version
cat /var/lib/kubelet/config.yaml

# Verificar certificados
openssl x509 -in /var/lib/kubelet/pki/kubelet.crt -noout -dates
openssl x509 -in /etc/kubernetes/pki/ca.crt -noout -dates
```

### Problems Comuns do Kubelet

**1. Kubelet não consegue se autenticar no apiserver:**

```bash
# Verificar logs
journalctl -u kubelet | grep -i "unauthorized\|certificate\|auth"

# Regerar certificado
kubeadm alpha certs renew kubelet.conf
systemctl restart kubelet
```

**2. Node NotReady:**

```bash
# Verificar condicoes do no
kubectl describe node <node-name> | grep -A15 "Conditions:"

# Causas comuns:
# - DiskPressure
# - MemoryPressure
# - PIDPressure
# - NetworkUnavailable

# DiskPressure: verificar disco
df -h
# Liberar espaco

# MemoryPressure: verificar memória
free -h
# Parar processos desnecessarios
```

**3. Kubelet com erro de container runtime:**

```bash
# Verificar containerd
systemctl status containerd
journalctl -u containerd -n 50 --no-pager

# Testar containerd
crictl ps
crictl images

# Se containerd nao responder, reiniciar:
systemctl restart containerd
systemctl restart kubelet
```

---

## Comandos Essenciais

### Kit de Diagnóstico Rápido

```bash
# === VISÃO GERAL DO CLUSTER ===
kubectl cluster-info                    # Informacoes do cluster
kubectl get nodes -o wide               # Todos os nos
kubectl get pods -A -o wide             # Todos os pods
kubectl get svc -A                      # Todos os services
kubectl get events -A --sort-by='.lastTimestamp' | tail -20  # Eventos recentes

# === RECURSOS DO NAMESPACE ===
kubectl get all -n <namespace>           # Tudo no namespace
kubectl top pods -n <namespace>          # Uso de recursos
kubectl top nodes                        # Uso dos nos

# === ESTADO DOS RECURSOS ===
kubectl get pv -A                        # Persistent Volumes
kubectl get pvc -A                       # Persistent Volume Claims
kubectl get sc                           # Storage Classes
kubectl get networkpolicy -A             # Network Policies
kubectl get resourcequota -A             # Resource Quotas
kubectl get limitrange -A                # Limit Ranges

# === LOGS DO SISTEMA (K3s) ===
journalctl -u k3s -n 50 --no-pager       # Logs do server
journalctl -u k3s-agent -n 50 --no-pager # Logs do agent

# === LOGS DO SISTEMA (K8s completo) ===
journalctl -u kubelet -n 50 --no-pager   # Logs do kubelet
journalctl -u containerd -n 50 --no-pager# Logs do containerd

# === DEBUG AVANCADO ===
kubectl get nodes -o json | jq '.items[].status.conditions'  # Condicoes
kubectl get pods -A --field-selector status.phase!=Running    # Pods nao rodando

# === INSPECIONAR RECURSOS ===
kubectl api-resources                    # Todos os recursos disponiveis
kubectl explain pod.spec                 # Documentação inline
```

### Aliases Úteis

```bash
# Colocar no ~/.bashrc ou ~/.zshrc
alias k='kubectl'
alias kg='kubectl get'
alias kgp='kubectl get pods'
alias kgs='kubectl get svc'
alias kgn='kubectl get nodes'
alias kga='kubectl get all'
alias kgaa='kubectl get all --all-namespaces'
alias kd='kubectl describe'
alias kdf='kubectl delete -f'
alias kaf='kubectl apply -f'
alias kl='kubectl logs'
alias klf='kubectl logs -f'
alias ke='kubectl exec -it'
alias kev='kubectl get events --sort-by=.lastTimestamp'
alias kenv='kubectl config set-context --current --namespace'
alias ktail='kubectl logs --tail=100 -f'

# Para K3s:
alias k3s='k3s kubectl'
```

### Troubleshooting Flow - Passo a Passo

```bash
# 1. O QUE ESTA QUEBRADO?
kubectl get pods -A | grep -v Running | grep -v Completed

# 2. ONDE ESTA QUEBRADO?
kubectl describe pod <pod> -n <namespace> | grep -A10 "Events:"

# 3. O QUE OS LOGS DIZEM?
kubectl logs <pod> --previous -n <namespace>

# 4. O CLUSTER ESTA SAUDAVEL?
kubectl get nodes
kubectl top nodes

# 5. HA RECURSOS SUFICIENTES?
kubectl top pods -n <namespace>
kubectl describe node | grep -A5 "Allocated"

# 6. O SERVICE ESTA CORRETO?
kubectl get endpoints <service> -n <namespace>
kubectl describe svc <service> -n <namespace>
```

---

> **Autor:** Paulo Evaristo  
> **Baseado em:** Experiência prática com K3s e Kubernetes em produção  
> **Blog:** redesheterogeneas.blogspot.com  
> **Ambiente:** Clusters K3s on-premise, RHEL/CentOS, containerd

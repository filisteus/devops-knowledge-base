# Arquitetura do Homelab

Ambiente de laboratorio domestico do autor (Paulo Evaristo) para estudos,
testes e validação de automacoes antes de levar para produção.

## Sumário

1. [Visao Geral](#visao-geral)
2. [Servidores Linux](#servidores-linux)
3. [K3s Cluster](#k3s-cluster)
4. [OpenStack](#openstack)
5. [AWX](#awx)
6. [GitLab Self-Managed](#gitlab-self-managed)
7. [Docker e Containers](#docker-e-containers)
8. [Zabbix + Grafana](#zabbix--grafana)
9. [Rede e Conectividade](#rede-e-conectividade)
10. [Diagrama da Arquitetura](#diagrama-da-arquitetura)

---

## Visao Geral

O homelab e composto por:
- 3 servidores físicos (mini PCs Intel NUC e similar)
- Cluster K3s com 3 nodes
- OpenStack all-in-one para testes de cloud privada
- AWX para automação
- GitLab para versionamento e CI/CD
- Zabbix + Grafana para monitoramento
- Storage NFS para dados persistentes

### Objetivos

- Testar playbooks Ansible antes de aplicar no TJBA
- Experimentar novas versoes de software (RHEL 10, Zabbix 7.4, Grafana 11)
- Praticar infraestrutura como código (IaC)
- Homologar pipelines CI/CD
- Laboratorio para certificações (RHCE, RHCA)

---

## Servidores Linux

### Distribuicoes

| Servidor | OS | Função |
|----------|-----|--------|
| node-01 | Ubuntu 26.04 LTS | K3s master + workloads |
| node-02 | Ubuntu 26.04 LTS | K3s worker |
| node-03 | Ubuntu 26.04 LTS | K3s worker + NFS server |
| infra-01 | RHEL-like (Rocky Linux 9) | AWX + GitLab |
| infra-02 | Ubuntu 26.04 LTS | Zabbix + Grafana |
| cloud-01 | Ubuntu 26.04 LTS | OpenStack all-in-one |

### Configuração basica

Todos os servidores compartilham configuração similar:

- Usuario `ansible` com chave SSH e sudo NOPASSWD
- Hostname configurado via DNS local (Pi-hole ou dnsmasq)
- NTP sincronizado
- Fail2ban para proteção basica
- Docker Engine instalado
- Zabbix Agent para monitoramento

### Automação via Ansible

Os servidores sao configurados com o mesmo playbook usado no TJBA
(`playbook_configuracao_tjba.yaml`), adaptado para Ubuntu:

```yaml
- name: Configuração basica servidor homelab
  hosts: all
  become: yes
  gather_facts: yes

  tasks:
    - name: Atualizar cache de pacotes
      ansible.builtin.apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Instalar pacotes essenciais
      ansible.builtin.apt:
        name:
          - curl
          - wget
          - git
          - vim
          - htop
          - net-tools
          - tmux
          - ca-certificates
          - gnupg
          - lsb-release
        state: present

    - name: Instalar Docker
      ansible.builtin.shell: |
        curl -fsSL https://get.docker.com | sh
      args:
        creates: /usr/bin/docker
```

---

## K3s Cluster

### Topologia

```
node-01 (master) - 10.0.0.10
  |-- etcd (embedded)
  |-- control-plane
  |-- workloads gerais
node-02 (worker) - 10.0.0.11
  |-- workloads
node-03 (worker) - 10.0.0.12
  |-- workloads
  |-- NFS server (/storage/k3s)
```

### Instalação

```bash
# Node master
curl -sfL https://get.k3s.io | sh -s - \
  --write-kubeconfig-mode 644 \
  --disable=traefik \
  --disable=servicelb \
  --cluster-init

# Workers
curl -sfL https://get.k3s.io | K3S_URL=https://10.0.0.10:6443 \
  K3S_TOKEN=<token_do_master> sh -
```

### Workloads principais

| Aplicação | Namespace | Tipo | Storage |
|-----------|-----------|------|---------|
| AWX | awx | Operator | NFS |
| GitLab | gitlab | Helm | NFS |
| Jenkins | jenkins | Deployment | NFS |
| WordPress | wordpress | Deployment | NFS + MySQL |
| Registry | registry | Deployment | NFS |
| Traefik | kube-system | Ingress Controller | - |
| cert-manager | cert-manager | Helm | - |
| Longhorn | longhorn-system | Storage | Local |

---

## OpenStack

### All-in-one com Kolla-Ansible

```bash
# Instalação Kolla-Ansible
pip install kolla-ansible

# Copiar configuracoes
cp -r /usr/local/share/kolla-ansible/etc_examples/kolla/* /etc/kolla/

# Editar globals.yml
cat /etc/kolla/globals.yml
---
kolla_base_distro: "ubuntu"
kolla_install_type: "source"
openstack_release: "2024.2"
network_interface: "eth0"
neutron_external_interface: "eth1"
enable_horizon: "yes"
enable_cinder: "yes"
enable_heat: "yes"

# Deploy
kolla-ansible -i all-in-one bootstrap-servers
kolla-ansible -i all-in-one prechecks
kolla-ansible -i all-in-one deploy
```

### Proposito

- Testar módulos Terraform OpenStack
- Praticar automação de cloud privada
- Homologar playbooks que provisionam VMs
- Experimentar Heat Orchestration

---

## AWX

### Instalação no K3s

```bash
# Instalar AWX Operator via Helm
helm repo add awx-operator https://ansible.github.io/awx-operator/
helm install awx-operator awx-operator/awx-operator -n awx

# Criar instancia AWX
cat <<EOF | kubectl apply -f -
apiVersion: awx.ansible.com/v1beta1
kind: AWX
metadata:
  name: awx
  namespace: awx
spec:
  service_type: ClusterIP
  ingress_type: Traefik
  hostname: awx.homelab.local
  admin_user: admin
  admin_password_secret: awx-admin-password
  postgres_storage_class: local-path
  postgres_storage_requirements:
    requests:
      storage: 10Gi
  projects_persistence: true
  projects_storage_class: local-path
  projects_storage_requirements:
    requests:
      storage: 5Gi
EOF
```

### Projetos no AWX

- **Playbooks Monitoração** - Git -> repositorio local de playbooks
- **Playbooks Homelab** - Playbooks especificos do homelab
- **Playbooks OpenStack** - Automação de infra OpenStack

---

## GitLab Self-Managed

### Instalação via Docker Compose

```yaml
# docker-compose.yml
version: '3.8'
services:
  gitlab:
    image: gitlab/gitlab-ee:latest
    container_name: gitlab
    hostname: gitlab.homelab.local
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'https://gitlab.homelab.local'
        gitlab_rails['gitlab_shell_ssh_port'] = 2222
        registry_external_url 'https://registry.homelab.local'
    ports:
      - "2222:22"
      - "443:443"
      - "80:80"
    volumes:
      - /srv/gitlab/config:/etc/gitlab
      - /srv/gitlab/logs:/var/log/gitlab
      - /srv/gitlab/data:/var/opt/gitlab
    restart: always
```

### Registries integrados

- Container Registry (integrado ao GitLab)
- Helm Chart Registry (para charts do K3s)

---

## Docker e Containers

### Hosts Docker standalone

Alguns servidores executam workloads fora do K3s:

- **infra-02** - Zabbix (Docker Compose)
- **infra-02** - Grafana (Docker Compose)
- **infra-02** - Prometheus (Docker Compose)
- **infra-01** - GitLab (Docker Compose)
- **infra-01** - Nexus/Artifactory (Docker Compose)

### Registry privado

```yaml
# docker-compose.registry.yml
version: '3'
services:
  registry:
    image: registry:2
    ports:
      - "5000:5000"
    environment:
      REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY: /data
    volumes:
      - /srv/registry/data:/data
```

---

## Zabbix + Grafana

### Zabbix 7.4.4

Instalado via Docker Compose:

```yaml
# docker-compose.zabbix.yml
version: '3.8'
services:
  zabbix-server:
    image: zabbix/zabbix-server-pgsql:ubuntu-7.4-latest
    ports:
      - "10051:10051"
    environment:
      DB_SERVER_HOST: zabbix-db
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: "<PASSWORD_SANITIZADA>"
    volumes:
      - /srv/zabbix/alertscripts:/usr/lib/zabbix/alertscripts

  zabbix-web:
    image: zabbix/zabbix-web-nginx-pgsql:ubuntu-7.4-latest
    ports:
      - "8081:8080"
    environment:
      ZBX_SERVER_HOST: zabbix-server
      DB_SERVER_HOST: zabbix-db
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: "<PASSWORD_SANITIZADA>"
      PHP_TZ: America/Bahia

  zabbix-db:
    image: postgres:16
    environment:
      POSTGRES_USER: zabbix
      POSTGRES_PASSWORD: "<PASSWORD_SANITIZADA>"
      POSTGRES_DB: zabbix
    volumes:
      - /srv/zabbix/db:/var/lib/postgresql/data
```

### Grafana 11.4

```yaml
# docker-compose.grafana.yml
version: '3.8'
services:
  grafana:
    image: grafana/grafana:11.4.0
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_PASSWORD: "<PASSWORD_SANITIZADA>"
      GF_INSTALL_PLUGINS: alexanderzobnin-zabbix-datasource
    volumes:
      - /srv/grafana/data:/var/lib/grafana
      - /srv/grafana/dashboards:/etc/grafana/provisioning/dashboards
```

### Templates e dashboards

- Template Zabbix: "Linux by Zabbix agent" (padrao)
- Template customizado: "Homelab Metrics" (CPU, RAM, disk, network)
- Dashboard Grafana: visao geral de todos os servidores do homelab

---

## Rede e Conectividade

### Topologia de rede

```
Internet
    |
Router (192.168.1.1)
    |
Switch Gerenciavel
    |
    |-- node-01 (10.0.0.10/24) - K3s master
    |-- node-02 (10.0.0.11/24) - K3s worker
    |-- node-03 (10.0.0.12/24) - K3s worker + NFS
    |-- infra-01 (10.0.0.20/24) - AWX + GitLab
    |-- infra-02 (10.0.0.21/24) - Zabbix + Grafana
    |-- cloud-01 (10.0.0.30/24) - OpenStack
    |-- NAS (10.0.0.100/24) - Storage NFS
```

### DNS local (Pi-hole)

DNS local resolve nomes internos:

```
gitlab.homelab.local -> 10.0.0.20
awx.homelab.local -> 10.0.0.20
zabbix.homelab.local -> 10.0.0.21
grafana.homelab.local -> 10.0.0.21
registry.homelab.local -> 10.0.0.20
*.homelab.local -> VIP Traefik (10.0.0.10)
```

### VPN

Acesso externo via WireGuard para manutenção remota.

---

## Diagrama da Arquitetura

```mermaid
graph TB
    subgraph "Internet"
        A[Cliente VPN/WireGuard]
    end

    subgraph "Rede Física 10.0.0.0/24"
        B[Router 192.168.1.1]
        C[Switch Gerenciado]
    end

    subgraph "Cluster K3s"
        D[node-01: K3s Master]
        E[node-02: K3s Worker]
        F[node-03: K3s Worker]
        G[NFS Storage /storage/k3s]
    end

    subgraph "Infraestrutura"
        H[infra-01: AWX + GitLab]
        I[infra-02: Zabbix + Grafana + Prometheus]
    end

    subgraph "Cloud Privada"
        J[cloud-01: OpenStack All-in-One]
    end

    subgraph "Workloads K3s"
        K[AWX Operator]
        L[GitLab Runner]
        M[WordPress]
        N[Container Registry]
    end

    A --> B
    B --> C
    C --> D
    C --> E
    C --> F
    C --> H
    C --> I
    C --> J
    D --> G
    E --> G
    F --> G
    D --> K
    D --> L
    D --> M
    D --> N
    K --> H
    L --> H

    subgraph "Automação"
        O[Ansible Playbooks]
        P[Terraform]
        Q[GitLab CI/CD]
    end

    O --> D
    O --> H
    O --> I
    O --> J
    P --> J
    Q --> L
```

# Arquitetura OpenStack

## Visão Geral

OpenStack é uma plataforma de computação em nuvem open source que controla pools de recursos de computação, armazenamento e rede em datacenters, gerenciados através de APIs e dashboards. Sua arquitetura modular permite que componentes sejam implantados de forma independente, escalando conforme a necessidade do ambiente.

## Componentes e Suas Funções

### 1. Keystone (Identity Service)

Serviço central de autenticação e autorização. Todos os outros serviços OpenStack se autenticam via Keystone.

- **Funcionalidades**: Gerenciamento de usuários, projetos (tenants), grupos, funções (roles), domains
- **Catálogo de serviços**: Mantém registro de todos os endpoints de API disponíveis
- **Tokens**: Geração e validação de tokens de acesso (Fernet, UUID, PKI)
- **Políticas**: RBAC (Role-Based Access Control) para cada serviço

```
Fluxo: Usuario -> Keystone (token) -> Nova/Neutron/Glance (valida token)
```

### 2. Nova (Compute Service)

Cérebro do OpenStack. Gerencia o ciclo de vida das instâncias (VMs).

- **Componentes internos**:
  - `nova-api`: Recebe requisições REST da API
  - `nova-scheduler`: Decide em qual compute host a instância será criada
  - `nova-conductor`: Coordena interações entre API e banco de dados
  - `nova-compute`: Gerencia o hipervisor (KVM, Xen, VMware)
  - `nova-consoleauth`: Autoriza console remoto (VNC/SPICE)
  - `nova-novncproxy`: Proxy para console web VNC

- **Fluxo de criação de instância**:
  1. Usuário solicita criação via API/Horizon
  2. nova-api valida com Keystone
  3. nova-scheduler escolhe compute host (filtros: RAM, CPU, zona de disponibilidade)
  4. nova-compute no host selecionado cria a VM via libvirt/libvirt
  5. Neutron configura rede da instância
  6. Cinder anexa volumes (se solicitado)

### 3. Neutron (Networking Service)

Serviço de rede que implementa conectividade como serviço (NaaS).

- **Componentes**:
  - `neutron-server`: API REST e lógica de negócio
  - `neutron-openvswitch-agent`: Gerencia bridges OVS nos computes
  - `neutron-linuxbridge-agent`: Alternativa ao OVS (mais simples)
  - `neutron-dhcp-agent`: Servidor DHCP via dnsmasq
  - `neutron-l3-agent`: Roteamento, NAT, Floating IPs
  - `neutron-metadata-agent`: Proxy metadata (cloud-init)
  - `neutron-ml2-plugin`: Plugin modular layer 2 (arca-ourosa)

- **Modelos de rede**:
  - **Provider (Flat/VLAN)**: Instâncias conectam-se diretamente à rede física
  - **Self-service (VXLAN/Geneve)**: Redes isoladas por tenant com encapsulamento overlay

- **Serviços avançados**:
  - LBaaS (Load Balancer as a Service) via Octavia
  - FWaaS (Firewall as a Service)
  - VPNaaS (VPN as a Service)

### 4. Glance (Image Service)

Catálogo de imagens de disco para inicialização de instâncias.

- **Formatos suportados**: raw, qcow2, vmdk, vhd, iso, aki, ari, ami
- **Backends de storage**: filesystem, Swift, Ceph (RBD), S3, VMware
- **Metadados**: Kernel, ramdisk, arquitetura, versão do SO
- **Compartilhamento**: Imagens públicas, privadas ou compartilhadas entre projetos

### 5. Cinder (Block Storage)

Serviço de armazenamento em bloco persistente.

- **Funcionalidades**:
  - Criação, snapshot, clone e deleção de volumes
  - Backup de volumes para object storage
  - Migração entre backends de storage
  - Gerenciamento de múltiplos backends (multi-attach, consistency groups)

- **Backends comuns**:
  - LVM/iSCSI (tradicional)
  - Ceph RBD (recomendado para produção)
  - NetApp, Dell EMC, HPE (drivers comerciais)
  - NFS (via driver nfs)

### 6. Horizon (Dashboard)

Interface web para gerenciamento da nuvem.

- **Funcionalidades**: Gerenciamento de instâncias, redes, volumes, imagens, usuários
- **Personalização**: Temas customizáveis, branding, plugins
- **AngularJS**: Interface moderna e responsiva

### 7. Placement

Serviço de rastreamento de recursos de inventário e utilização.

- **Recursos rastreados**: VCPU, RAM, disco, GPU, NUMA
- **Usado pelo scheduler**: Para decisões de agendamento precisas
- **API**: RESTful, consultada pelo nova-scheduler e outros serviços

### 8. Heat (Orchestration)

Orquestração baseada em templates (HOT - Heat Orchestration Template).

- **Similar ao CloudFormation da AWS**
- **Auto-scaling**: Integração com Ceilometer para escalar baseado em métricas
- **Stack**: Coleção de recursos gerenciados como uma unidade

### 9. Octavia (Load Balancer)

Service de balanceamento de carga como serviço (LBaaS v2).

- **Protocolos**: TCP, HTTP, HTTPS, UDP
- **Algoritmos**: round-robin, least-connections, source-IP
- **Health monitors**: Ativo e passivo
- **Amphorae**: VMs especializadas (ha-proxy + keepalived)

## Topologias de Rede

### Topologia 1: Provider Networks (Flat)

```
[Internet]
    |
[Router Físico]
    |
[Switch de Rack] --- br-ex (OVS bridge)
    |                  |
[Compute Node] --------|
    |     |     |
  VM1   VM2   VM3
```

- **Vantagens**: Simples, baixa latência, sem overhead de encapsulamento
- **Desvantagens**: Sem isolamento de tenant, esgotamento de IPs
- **Uso**: Ambientes pequenos, clouds privadas com IPs públicos

### Topologia 2: Self-Service (VXLAN)

```
[Internet]
    |
[Router Físico] --- br-ex (rede externa)
    |
[Network Node] --- L3 Agent + DHCP Agent
    |       |
(br-int)  (br-tun) --- VXLAN tunnels
    |
[Compute Node 1] --- [Compute Node 2] --- [Compute Node N]
    |                      |                    |
  VM1 (10.0.1.5)         VM2 (10.0.1.6)      VM3 (10.0.2.5)
   |                        |                    |
[internal-net]         [internal-net]       [internal-net-2]
```

- **Vantagens**: Isolamento completo entre tenants, IPs privados, escalabilidade
- **Desvantagens**: Overhead de encapsulamento (VXLAN ~50 bytes), mais complexo
- **Uso**: Clouds multi-tenant, provedores, ambientes corporativos

### Topologia 3: DVR (Distributed Virtual Router)

```
[Internet]
    |
[Router Físico]
    |
[Compute Node 1]           [Compute Node 2]
    |                            |
[br-ex] -- [br-int]        [br-ex] -- [br-int]
    |                            |
  VM1 (10.0.1.5)              VM2 (10.0.1.6)
  Floating IP: 192.168.1.100   Floating IP: 192.168.1.101
```

- **Vantagens**: Tráfego L3 distribuído, elimina gargalo do network node
- **Desvantagens**: Configuração mais complexa, consome IPs públicos nos computes
- **Uso**: Ambientes de produção com alta demanda de tráfego

## Alta Disponibilidade

### Estratégias de HA

| Componente | Estratégia | Ferramentas |
|-----------|-----------|-------------|
| API Services | Active/Active | HAProxy + Keepalived |
| Database (MySQL) | Active/Passive | Galera Cluster / MariaDB Cluster |
| Message Queue (RabbitMQ) | Active/Active | RabbitMQ Cluster + Mirrored Queues |
| Nova Compute | Host aggregates + zones | Nova Scheduler (filtros) |
| Cinder | Active/Active | Multi-backend + Ceph |
| Neutron Agents | Active/Passive | DVR + HA routers |
| Dashboard (Horizon) | Active/Active | HAProxy + session persistence |

### Arquitetura HA com 3 Controllers

```
[VIP: 192.168.100.10] --- Virtual IP (Keepalived)
          |
    [HAProxy] --- Distribui requisições
      /   |   \
[Ctrl1] [Ctrl2] [Ctrl3]
  |       |       |
[Galera Cluster] --- MySQL/MariaDB
  |
[RabbitMQ Cluster] --- Mensageria
  |
[Ceph Monitor] --- Quorum de storage
```

### Configuração de HA para API Services

```yaml
# /etc/kolla/globals.yml
kolla_internal_vip_address: "192.168.100.10"
enable_haproxy: "yes"
enable_keepalived: "yes"
keepalived_virtual_router_id: 51
keepalived_priority: 100
# Interface para VIP
kolla_external_vip_interface: eth0
```

### Galera Cluster Configuration

```ini
# /etc/my.cnf.d/galera.cnf
[mysqld]
wsrep_on=ON
wsrep_provider=/usr/lib64/galera/libgalera_smm.so
wsrep_cluster_name=openstack_cluster
wsrep_cluster_address=gcomm://192.168.100.11,192.168.100.12,192.168.100.13
wsrep_node_name=controller1
wsrep_node_address=192.168.100.11
wsrep_sst_method=rsync
binlog_format=ROW
default_storage_engine=InnoDB
innodb_autoinc_lock_mode=2
```

## Modelagem de Recursos

### Compute

```yaml
Flavors recomendados por workload:

# Aplicações leves (NGINX, apps 12-factor)
m1.tiny:   1 vCPU, 512MB RAM, 1GB disk
m1.small:  1 vCPU, 2GB RAM, 10GB disk
m1.medium: 2 vCPU, 4GB RAM, 20GB disk

# Aplicações médias (APIs, microservices)
m1.large:  4 vCPU, 8GB RAM, 40GB disk
m1.xlarge: 8 vCPU, 16GB RAM, 80GB disk

# Banco de dados e workloads intensivos
m1.2xlarge: 8 vCPU, 32GB RAM, 160GB disk
m1.4xlarge: 16 vCPU, 64GB RAM, 320GB disk

# GPU workloads
gpu.small:  4 vCPU, 16GB RAM, 1x Tesla T4
gpu.large:  16 vCPU, 64GB RAM, 4x Tesla V100
```

### Storage

```yaml
Volume types recomendados:

# Storage em HDD - baixo custo, backup, cold storage
hdd:
  - IOPS: ~1000
  - Latência: ~10ms
  - Uso: backups, logs, arquivos temporários

# Storage em SSD - workloads gerais
ssd:
  - IOPS: ~5000
  - Latência: ~1ms
  - Uso: bancos de dados, aplicações web

# Storage NVMe - alta performance
nvme:
  - IOPS: ~50000
  - Latência: ~0.1ms
  - Uso: bancos relacionais high-end, analytics
```

### Network

```yaml
Modelagem de redes:

# Rede de gerenciamento
management:
  - CIDR: 10.0.0.0/24
  - MTU: 1500
  - Uso: API endpoints, RabbitMQ, MySQL

# Rede de tenant (self-service)
tenant_tunnel:
  - CIDR: 192.168.0.0/16 (por projeto)
  - MTU: 1450 (VXLAN overhead)
  - Uso: tráfego entre instâncias

# Rede externa / provider
external:
  - CIDR: 200.100.50.0/24 (público)
  - MTU: 1500
  - Uso: Floating IPs, acesso externo

# Storage backend (Ceph)
storage_backend:
  - CIDR: 10.10.0.0/24
  - MTU: 9000 (jumbo frames)
  - Uso: tráfego Ceph OSD replication
```

## Casos de Uso

### 1. Nuvem Corporativa Privada

**Cenário**: Empresa de médio porte (>500 funcionários) precisa de nuvem privada para ambientes de dev, staging e produção.

**Arquitetura**:
- 3 controllers (HA)
- 10 compute nodes (DNAs)
- 3 mon + 5 OSD nodes (Ceph)
- Self-service networks (VXLAN)
- Backup automático via Cinder backup para Swift

**Resultados**: Redução de 60% em custos de licenciamento comparado a VMware.

### 2. Provedor de Cloud Pública

**Cenário**: Provedor oferecendo IaaS para clientes externos.

**Arquitetura**:
- Clusters regionais com células independentes
- DVR para performance L3 distribuída
- Multi-region com federação de identidade (Keystone-to-Keystone)
- Faturamento integrado via Ceilometer + Gnocchi
- Self-service portal com Horizon customizado

### 3. HPC (High Performance Computing)

**Cenário**: Instituição de pesquisa necessitando de recursos computacionais para simulaçoes.

**Arquitetura**:
- Compute nodes com GPU (NVIDIA A100)
- RDMA via InfiniBand para comunicação de baixa latência
- Ceph para storage distribuído de alto throughput
- NUMA pinning e CPU isolation para performance previsível
- Orchestração via Heat + Murano

## Boas Práticas

### 1. Planejamento de Capacidade

- Compute: 4:1 ou 8:1 de overcommit (CPU), 1.5:1 ou 2:1 (RAM)
- Storage: 3 replicas Ceph = 3x o espaço útil
- Network: 10GbE mínimo para storage, 25GbE recomendado para produção
- Manageamento: 1 GbE dedicado para cada nó

### 2. Segurança

- RBAC rigoroso: mínimo privilégio por projeto
- Encryption in transit: TLS para todas as APIs
- Encryption at rest: LUKS para volumes Cinder
- Network segmentation: redes isoladas (management, storage, tenant)
- Audit logging: todos os eventos OpenStack enviados para SIEM

### 3. Operações

- Backup diário do banco MySQL (todas as databases OpenStack)
- Backup de configurações (/etc/kolla, /etc/ceph)
- Monitoramento via Prometheus + cAdvisor + exporters
- Logs centralizados via Elasticsearch + Fluentd + Kibana (EFK)
- Patching semanal de imagens de container e pacotes

### 4. Performance

- KVM: modo `host-passthrough` para CPU
- Ceph: OSDs em NVMe, network dedicada com jumbo frames
- Nova: CPU pinning para workloads críticos
- Neutron: OVS DPDK para throughput de rede > 10Gbps

## Diagrama Mermaid da Arquitetura

```mermaid
graph TB
    subgraph "Camada de Acesso"
        HZ[Horizon Dashboard]
        CLI[OpenStack CLI]
        API[REST API]
    end

    subgraph "Camada de Identidade"
        KS[Keystone<br/>Identity Service]
    end

    subgraph "Camada de Computação"
        NA[Nova API]
        NS[Nova Scheduler]
        NC[Nova Conductor]
        subgraph "Compute Nodes"
            NV1[Nova Compute<br/>Hypervisor KVM]
            NV2[Nova Compute<br/>Hypervisor KVM]
            NVN[Nova Compute<br/>Hypervisor KVM]
        end
    end

    subgraph "Camada de Rede"
        NR[Neutron Server<br/>ML2 Plugin]
        OVS[OVS Agent]
        DHCP[DHCP Agent]
        L3[L3 Agent]
        MET[Metadata Agent]
    end

    subgraph "Camada de Armazenamento"
        GI[Glance API<br/>Image Service]
        CI[Cinder API<br/>Block Storage]
        subgraph "Ceph Cluster"
            MON[Ceph Monitor]
            OSD1[Ceph OSD]
            OSD2[Ceph OSD]
            OSD3[Ceph OSD]
        end
    end

    subgraph "Camada de Suporte"
        RQ[RabbitMQ<br/>Message Queue]
        DB[MySQL/Galera<br/>Database]
        PL[Placement<br/>Resource Tracking]
    end

    subgraph "Orquestração"
        HT[Heat<br/>Orchestration]
        OCT[Octavia<br/>Load Balancer]
    end

    %% Conexões
    HZ --> KS
    CLI --> KS
    API --> KS

    API --> NA
    API --> NR
    API --> GI
    API --> CI
    API --> HT
    API --> OCT

    KS --> NA
    KS --> NR
    KS --> GI
    KS --> CI

    NA --> NS
    NS --> NC
    NC --> NV1
    NC --> NV2
    NC --> NVN

    NV1 --> OVS
    NV2 --> OVS
    NVN --> OVS
    NR --> OVS
    NR --> DHCP
    NR --> L3
    NR --> MET

    CI --> GI
    CI --> MON
    GI --> MON
    NV1 --> OSD1
    NV2 --> OSD2
    NVN --> OSD3

    NA --> RQ
    NR --> RQ
    CI --> RQ
    NA --> DB
    NR --> DB
    CI --> DB
    NA --> PL

    style HZ fill:#2c3e50,color:#fff
    style KS fill:#e74c3c,color:#fff
    style NA fill:#3498db,color:#fff
    style NR fill:#2ecc71,color:#fff
    style GI fill:#f39c12,color:#fff
    style CI fill:#9b59b6,color:#fff
    style RQ fill:#e67e22,color:#fff
    style DB fill:#1abc9c,color:#fff
    style PL fill:#34495e,color:#fff
```

O diagrama acima ilustra a arquitetura completa do OpenStack com seus componentes principais organizados em camadas, mostrando como o Keystone centraliza a autenticação, como os serviços de compute, rede e storage interagem entre si, e como RabbitMQ e MySQL atuam como camada de suporte para toda a plataforma.

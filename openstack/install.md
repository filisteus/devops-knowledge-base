# Instalação do OpenStack

## Visão Geral da Arquitetura

OpenStack é um conjunto de serviços modulares que gerenciam infraestrutura de nuvem. Cada componente interage via APIs REST e pode ser implantado de forma independente.

### Componentes Principais

- **Nova (Compute)**: Gerenciamento de instâncias (VMs). Responsável por agendar, criar e gerenciar máquinas virtuais usando hipervisores como KVM, Xen, ou VMware.
- **Neutron (Networking)**: Serviço de rede. Gerencia redes, sub-redes, roteadores, portas, security groups e balanceamento de carga.
- **Glance (Image)**: Catálogo de imagens de disco. Armazena e gerencia imagens de SO para inicialização de instâncias.
- **Cinder (Block Storage)**: Serviço de volumes persistentes. Permite anexar storage em bloco às instâncias.
- **Keystone (Identity)**: Autenticação e autorização centralizada. Gerencia usuários, projetos, funções e tokens.
- **Horizon (Dashboard)**: Interface web para gerenciamento da nuvem.
- **Placement**: Serviço de rastreamento de recursos de inventário e utilização.
- **Heat (Orchestration)**: Orquestração baseada em templates (similar ao CloudFormation).
- **Ceilometer/Telemetry**: Coleta de métricas e dados de faturamento.

## Métodos de Instalação

### 1. DevStack (Desenvolvimento e Teste)

Ideal para desenvolvimento, testes locais e POCs. Não recomendado para produção.

```bash
# Pré-requisitos: Ubuntu 22.04+, 8GB RAM mínimo
sudo apt update && sudo apt install -y git python3-dev
git clone https://opendev.org/openstack/devstack.git
cd devstack

# Criar arquivo de configuração local.conf
cat > local.conf << EOF
[[local|localrc]]
ADMIN_PASSWORD=admin123
DATABASE_PASSWORD=\$ADMIN_PASSWORD
RABBIT_PASSWORD=\$ADMIN_PASSWORD
SERVICE_PASSWORD=\$ADMIN_PASSWORD
HOST_IP=192.168.1.100
FLOATING_RANGE=192.168.1.224/27
EOF

./stack.sh
```

**Vantagens**: Setup rápido, ideal para aprender. **Desvantagens**: Sem HA, sem isolamento adequado.

### 2. Packstack (RDO - Red Hat)

Instalação automatizada para produção simples. Usa Puppet para configuração.

```bash
# No CentOS Stream 9 ou RHEL 9
sudo dnf install -y centos-release-openstack-yoga
sudo dnf update -y
sudo dnf install -y openstack-packstack

# Instalação all-in-one
sudo packstack --allinone

# Instalação com respostas personalizadas
sudo packstack --gen-answer-file=answers.txt
# Editar answers.txt conforme necessidade
sudo packstack --answer-file=answers.txt
```

**Parâmetros comuns**:

- `--allinone`: Tudo no mesmo nó
- `--os-neutron-ovs-bridge-mappings=extnet:br-ex`
- `--os-neutron-ovs-bridge-interfaces=br-ex:eth0`
- `--os-neutron-ml2-type-drivers=vxlan,flat,vlan`
- `--os-neutron-l2-agent=openvswitch`

### 3. Kolla-Ansible (Produção)

Recomendado para ambientes de produção. Usa containers Docker gerenciados por Ansible.

```bash
# Pré-requisitos
sudo dnf install -y python3-pip python3-devel libffi-devel gcc openssl-devel
sudo pip3 install -U pip
sudo pip3 install ansible-core==2.13

# Clonar Kolla-Ansible
git clone https://opendev.org/openstack/kolla-ansible.git
cd kolla-ansible
sudo pip3 install .

# Instalar dependências Python
sudo pip3 install -r requirements.txt

# Gerar configuração
sudo kolla-genpwd
sudo kolla-ansible bootstrap-servers

# Criar diretório de configuração
sudo mkdir -p /etc/kolla
sudo cp -r etc/kolla/* /etc/kolla/

# Editar /etc/kolla/globals.yml
cat >> /etc/kolla/globals.yml << EOF
kolla_base_distro: "centos"
kolla_install_type: "source"
openstack_release: "yoga"
network_interface: "eth0"
neutron_external_interface: "eth1"
kolla_internal_vip_address: "192.168.100.10"
enable_haproxy: "yes"
enable_keepalived: "yes"
nova_compute_virt_type: "kvm"
EOF

# Deploy
sudo kolla-ansible -i multinode deploy
sudo kolla-ansible post-deploy
```

## Configuração de Rede

### Provider Networks (Rede Plana)

Instâncias conectam-se diretamente à rede física. Sem overlays.

```bash
# Criar provider network via CLI
openstack network create --provider-physical-network provider \
  --provider-network-type flat --external public-net

openstack subnet create --network public-net \
  --subnet-range 192.168.1.0/24 \
  --gateway 192.168.1.1 \
  --allocation-pool start=192.168.1.100,end=192.168.1.200 \
  --dns-nameserver 8.8.8.8 public-subnet
```

### Self-Service Networks (VXLAN/GRE)

Redes isoladas por tenant com IPs privados. Usam roteador virtual para acesso externo.

```bash
# Criar rede de tenant
openstack network create internal-net

openstack subnet create --network internal-net \
  --subnet-range 10.0.0.0/24 \
  --gateway 10.0.0.1 internal-subnet

# Criar roteador e conectar redes
openstack router create demo-router
openstack router set --external-gateway public-net demo-router
openstack router add subnet demo-router internal-subnet

# Criar floating IP para acesso externo
openstack floating ip create public-net
```

### Configuração do OVS (Open vSwitch)

```bash
# Bridge externa
sudo ovs-vsctl add-br br-ex
sudo ovs-vsctl add-port br-ex eth0
sudo ip link set br-ex up

# Bridge de integração (já criada pelo Kolla/Packstack)
sudo ovs-vsctl show
```

## Integração com Ceph (Cinder + Glance)

### Configuração do Cinder com backend Ceph

```yaml
# /etc/kolla/globals.yml
enable_ceph: "yes"
ceph_cluster_name: "ceph"
ceph_osd_pool_size: 3
# Para Docker, configurar pools RBD
```

```bash
# Criar pools no Ceph
ceph osd pool create volumes 128
ceph osd pool create images 128
ceph osd pool create backups 128

# Autenticação Cinder
ceph auth get-or-create client.cinder mon 'allow r' \
  osd 'allow class-read object_prefix rbd_children, allow rwx pool=volumes, allow rwx pool=backups' \
  -o /etc/ceph/ceph.client.cinder.keyring

# Autenticação Glance
ceph auth get-or-create client.glance mon 'allow r' \
  osd 'allow class-read object_prefix rbd_children, allow rwx pool=images' \
  -o /etc/ceph/ceph.client.glance.keyring
```

### Configuração Cinder (cinder.conf)

```ini
[ceph]
volume_backend_name=CEPH
volume_driver=cinder.volume.drivers.rbd.RBDDriver
rbd_pool=volumes
rbd_ceph_conf=/etc/ceph/ceph.conf
rbd_flatten_volume_from_snapshot=false
rbd_max_clone_depth=5
rbd_store_chunk_size=4
rados_connect_timeout=-1
```

### Configuração Glance (glance-api.conf)

```ini
[glance_store]
stores = rbd
default_store = rbd
rbd_store_pool = images
rbd_store_user = glance
rbd_store_ceph_conf = /etc/ceph/ceph.conf
rbd_store_chunk_size = 8
```

## Dicas de Performance e Tuning

### Kernel e KVM

```bash
# Verificar suporte KVM
sudo kvm-ok

# Habilitar hugepages
echo 2048 | sudo tee /proc/sys/vm/nr_hugepages

# Ajustar swappiness para evitar swap desnecessário
sudo sysctl vm.swappiness=10

# Configurar nohugepage para DPDK (se aplicável)
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
```

### Nova

```ini
# /etc/nova/nova.conf
[DEFAULT]
reserved_host_memory_mb = 512
cpu_allocation_ratio = 4.0
ram_allocation_ratio = 1.5
disk_allocation_ratio = 1.0

[scheduler]
discover_hosts_in_cells_interval = 60

[compute]
cpu_mode = host-passthrough  # Melhor performance CPU
```

### Neutron

```ini
# /etc/neutron/neutron.conf
[DEFAULT]
dhcp_agents_per_network = 2
dnsmasq_config_file = /etc/neutron/dnsmasq-neutron.conf
```

```bash
# Otimização OVS
sudo ovs-vsctl set Open_vSwitch . other_config:max-idle=30000
sudo ovs-vsctl set Open_vSwitch . other_config:pmd-cpu-mask=0x3
```

### Ceph (quando integrado)

```ini
# ceph.conf
[global]
osd_pool_default_size = 3
osd_pool_default_min_size = 2
osd_pool_default_pg_num = 128
osd_pool_default_pgp_num = 128
max_open_files = 131072

[osd]
osd_mkfs_type = xfs
osd_mkfs_options_xfs = -f -i size=2048
osd_mount_options_xfs = noatime,largeio,inode64,swalloc
```

## Troubleshooting de Instalação

### Logs Essenciais

| Serviço | Caminho do Log |
|---------|---------------|
| Nova | /var/log/kolla/nova/nova-compute.log |
| Neutron | /var/log/kolla/neutron/neutron-server.log |
| Cinder | /var/log/kolla/cinder/cinder-volume.log |
| MySQL | /var/log/kolla/mariadb/mariadb.log |
| RabbitMQ | /var/log/kolla/rabbitmq/rabbit.log |

### Problemas Comuns

**1. RabbitMQ não inicia**

```bash
# Verificar status
sudo rabbitmqctl status
# Resetar filas (último caso)
sudo rabbitmqctl stop_app
sudo rabbitmqctl reset
sudo rabbitmqctl start_app
```

**2. Erro de autenticação no Keystone**

```bash
# Verificar se o token está expirado
openstack token issue

# Reconfigurar senha do admin
sudo kolla-ansible post-deploy
source /etc/kolla/admin-openrc.sh
```

**3. Instância não consegue IP (DHCP falhando)**

```bash
# Verificar agentes DHCP
openstack network agent list --agent-type dhcp

# Verificar namespace do DHCP
sudo ip netns list
sudo ip netns exec qdhcp-<network-id> ip addr

# Reiniciar DHCP agent
docker restart neutron_dhcp_agent
```

**4. Volume Cinder não anexa**

```bash
# Verificar se o pool Ceph existe
ceph osd pool ls

# Verificar se o backend Cinder está carregado
openstack volume service list
cinder get-pools

# Testar conexão com Ceph desde o container Cinder
docker exec cinder_volume ceph -s
```

**5. Migration ao vivo falha**

```bash
# Verificar compatibilidade da CPU entre hypervisors
sudo virsh capabilities | grep model

# Verificar estado do serviço nova-compute
openstack compute service list

# Verificar logs de migration
docker logs nova_compute --tail 100
```

### Comandos de Diagnóstico Rápidos

```bash
# Verificar serviços OpenStack
openstack service list
openstack endpoint list

# Verificar agentes
openstack network agent list
openstack compute service list

# Verificar recursos
openstack hypervisor list
openstack hypervisor stats show

# Verificar imagens
openstack image list

# Verificar logs de containers Kolla
docker logs <container_name> --tail 50
```

## Checklist Pós-Instalação

- [ ] Keystone: autenticação funcionando em todos os endpoints
- [ ] Glance: upload e listagem de imagens OK
- [ ] Nova: criação e término de instâncias funcionando
- [ ] Neutron: redes, sub-redes e roteadores OK
- [ ] Cinder: criação e anexação de volumes OK
- [ ] Horizon: dashboard web acessível
- [ ] Floating IPs: acesso externo funcionando
- [ ] Security groups: regras aplicando corretamente
- [ ] Backups: configurados para banco e configurações
- [ ] Monitoração: logs centralizados e alertas configurados

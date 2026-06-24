
# Projetos Reais

Este documento descreve projetos reais evidenciados em repositorios, documentação e experiências profissionais.
Informacoes sensiveis foram substituidas por placeholders.

---

## 1. Projeto App Labeler (Revelo)

### Descrição
Projeto de **Infraestrutura como Código (IaC)** multi-provider para uma plataforma de labeling de dados.
O objetivo era provisionar e gerenciar infraestrutura cloud utilizando diferentes ferramentas de IaC,
com validação automatizada e correção de vulnerabilidades de seguranca.

### Tecnologias Utilizadas
- **AWS CloudFormation** - Templates de infraestrutura declarativa
- **Terraform** - Provisionamento multi-cloud
- **Pulumi** - IaC com linguagens de programação (Python/TypeScript)
- **AWS CDK** - Cloud Development Kit para infraestrutura como código
- **LocalStack** - Simulação local de serviços AWS para desenvolvimento e testes
- **Harness de Validação** - Automação de testes de infraestrutura

### Arquitetura
```
[Repositorio Git] --> [CI/CD Pipeline] --> [Harness de Validação]
                                              |
                                    +---------+---------+
                                    |                   |
                              [LocalStack]         [AWS (Produção)]
                                    |                   |
                            Testes Locais        Deploy Multi-Tier
                                                    |
                                          +---------+---------+
                                          |                   |
                                    [Frontend]         [Backend + DB]
```

### Responsabilidades e Realizacoes
- **Correção de bugs de seguranca** em templates IaC:
  - Remoção de IAM policies excessivamente permissivas (Action: "*" desnecessarios)
  - Correção de S3 buckets com ACLs públicas
  - Ajuste de security groups com regras 0.0.0.0/0 indevidas
  - Implementação do principio de menor privilegio em roles IAM
- **Deploy de aplicações web multi-tier**:
  - Frontend estático (S3 + CloudFront)
  - Backend em EC2 com Auto Scaling
  - Banco de dados RDS com failover
  - VPC com subnets públicas e privadas
- **Análise de infraestrutura**:
  - Revisão de arquitetura existente e propostas de melhoria
  - Otimização de custos (reserved instances, sizing)
  - Documentação técnica da infraestrutura

### Resultados
- Redução de vulnerabilidades IaC em ~95% apos correcoes
- Automação completa do provisionamento (deploy em minutos)
- Testes automatizados antes de cada deploy
- Documentação clara e versionada da infraestrutura

### Repositorio
`/home/paulo/app-labeler-revelo/`

---

## 2. Monitoração Proativa com AWX/Ansible (TJBA)

### Descrição
Conjunto de playbooks Ansible gerenciados via AWX para monitoramento proativo de servidores Linux
no ambiente do Tribunal de Justica da Bahia. Automação de tarefas operacionais recorrentes
com integração a dashboards Grafana/Prometheus.

### Tecnologias Utilizadas
- **Ansible Automation** - Automação de configuração
- **AWX** - Gerenciamento centralizado de playbooks
- **Grafana** - Dashboards de visualização
- **Prometheus** - Métrica e alertas
- **Apache HTTPD** - Health checks de web server
- **PostgreSQL / MySQL** - Monitoramento de bancos de dados
- **Shell Script** - Scripts auxiliares

### Playbooks Desenvolvidos

#### Health Check Apache
```yaml
# Exemplo simplificado da estrutura
- name: Health Check Apache
  hosts: web_servers
  tasks:
    - name: Verificar status do serviço Apache
      service:
        name: httpd
        state: started
    - name: Verificar resposta HTTP
      uri:
        url: "http://<IP_PRIVADO>/health"
        status_code: 200
    - name: Verificar consumo de recursos
      shell: "ps aux | grep httpd | wc -l"
```

#### Monitoramento PostgreSQL/MySQL
- Verificação de status do serviço
- Monitoramento de espaco em tabelas
- Contagem de conexões ativas
- Status de replicação (master/slave)
- Alertas de slow queries

#### Backup Automatizado
- Rotação de backups (diario, semanal, mensal)
- Compressão e criptografia
- Envio para storage remoto (<URL_INTERNA>)
- Notificação de sucesso/falha

#### Limpeza de Disco
- Remoção de logs antigos (>30 dias)
- Limpeza de cache de pacotes (yum clean all)
- Remoção de diretorios temporarios
- Compactação de logs rotacionados
- Alerta quando uso de disco > 85%

#### Atualizações de Seguranca
- Aplicação automatizada de patches de seguranca
- Janelas de manutenção configuráveis
- Rollback em caso de falha
- Notificação pos-atualização

### Arquitetura
```
[AWX Node]
    |
    +--> [Playbook: health-check-apache.yml]
    |        +--> Servidores Web (Apache)
    |
    +--> [Playbook: monitor-postgres.yml]
    |        +--> Servidores PostgreSQL
    |
    +--> [Playbook: backup-automatizado.yml]
    |        +--> Todos os servidores
    |
    +--> [Playbook: limpeza-disco.yml]
    |        +--> Todos os servidores
    |
    +--> [Playbook: security-updates.yml]
             +--> Servidores RHEL/CentOS
    |
    [Grafana + Prometheus] --> Dashboards em Tempo Real
```

### Resultados
- Automação de **5 tarefas operacionais recorrentes**
- Redução de **horas de trabalho manual** para minutos
- **Alertas proativos** antes de impactos em produção
- Dashboards em tempo real para tomada de decisao
- Documentação dos playbooks e procedimentos

### Repositorio
`/home/paulo/playbooks-monitoração/`

---

## 3. Automação de Configuração de Servidores RHEL (TJBA)

### Descrição
Playbooks Ansible para configuração completa de servidores RHEL desde o provisionamento ate a
entrada em produção. Automação do processo de registro RHSM, configuração de rede, instalação
de pacotes e ferramentas, e configuração de agentes de monitoramento.

### Tecnologias Utilizadas
- **Ansible** - Automação
- **RHSM (Red Hat Subscription Manager)** - Registro e compliance
- **Zabbix Agent** - Monitoramento
- **Shell Script** - Scripts de compilação e pos-instalação

### Playbook Principal
```yaml
# Estrutura simplificada
- name: Configuração Completa Servidor RHEL
  hosts: rhel_servers
  tasks:
    - name: Configurar rede (hostname, DNS, interfaces)
      ...

    - name: Registrar no RHSM
      redhat_subscription:
        state: present
        activationkey: "<TOKEN_REMOVIDO>"
        org_id: "<ORGANIZACAO>"

    - name: Instalar repositorios e pacotes base
      yum:
        name:
          - epel-release
          - vim
          - htop
          - net-tools
          - wget
          - curl
          - git

    - name: Instalar e configurar Zabbix Agent
      ...

    - name: Compilar ferramentas (source)
      ...

    - name: Hardening basico
      ...
```

### Etapas Automatizadas
1. **Configuração de rede**: hostname, interfaces, DNS, resolv.conf, ntp
2. **Registro RHSM**: subscription, repositorios, compliance
3. **Pacotes base**: ferramentas de administração, compiladores, utilidades
4. **Zabbix Agent**: instalação, configuração, registro no servidor Zabbix
5. **Compilação de ferramentas**: build a partir do source quando necessario
6. **Hardening**: SSH config, firewall, SELinux, limites de recursos
7. **Verificação pos-configuração**: validação de todos os serviços

### Resultados
- Redução de **2-3 horas** para **~15 minutos** por servidor
- **Padronização completa** entre ambientes
- **Zero erros** de configuração manual
- Documentação automatizada do processo

---

## 4. Provisionamento EC2 AWS com Ansible

### Descrição
Playbook Ansible para criação e configuração automatizada de instancias EC2 na AWS, com
detecção inteligente do ambiente de registro RHEL (RHSM vs RHUI) e configuração pós-deploy.

### Tecnologias Utilizadas
- **Ansible** - Automação
- **AWS EC2** - Computação em nuvem
- **CloudFormation** - Infraestrutura base
- **RHSM / RHUI** - Registro Red Hat

### Funcionalidades
- Criação de instancias EC2 com parametros customizaveis
- Detecção automática se a AMI usa RHSM ou RHUI
- Configuração pós-deploy:
  - Instalação de agentes (Zabbix, CloudWatch)
  - Configuração de monitoramento
  - Ajustes de kernel e sysctl
  - Montagem de volumes EBS adicionais
- Integração com CloudFormation para VPC, subnets, security groups

### Trecho do Playbook
```yaml
- name: Detectar ambiente RHSM/RHUI
  shell: |
    if subscription-manager status 2>/dev/null; then
      echo "rhsm"
    elif rhui-status 2>/dev/null; then
      echo "rhui"
    else
      echo "unknown"
    fi
  register: rh_env

- name: Configurar RHSM se aplicavel
  redhat_subscription:
    state: present
    activationkey: "<TOKEN_REMOVIDO>"
  when: rh_env.stdout == "rhsm"
```

### Resultados
- Provisionamento completo em **~5 minutos**
- Detecção automática de ambiente (RHSM vs RHUI)
- Configuração consistente entre instancias
- Redução de erros manuais de configuração

---

## 5. Docker WordPress com GitLab CI

### Descrição
Pipeline completa de CI/CD para deploy automatizado de WordPress utilizando Docker Compose
e GitLab CI/CD. Implementação com zero-downtime e rollback automatizado.

### Tecnologias Utilizadas
- **Docker** - Conteinerização
- **Docker Compose** - Orquestração de containers
- **GitLab CI/CD** - Pipeline de automação
- **WordPress** - CMS
- **MySQL/MariaDB** - Banco de dados
- **Nginx** - Proxy reverso

### Pipeline GitLab CI/CD
```yaml
stages:
  - build
  - test
  - deploy
  - verify
  - rollback

build:
  stage: build
  script:
    - docker build -t wordpress:${CI_COMMIT_SHORT_SHA} .
    - docker tag wordpress:${CI_COMMIT_SHORT_SHA} registry.<URL_INTERNA>/wordpress:latest
    - docker push registry.<URL_INTERNA>/wordpress:latest

test:
  stage: test
  script:
    - docker-compose -f docker-compose.test.yml up -d
    - sleep 10
    - curl -f http://localhost/health
    - docker-compose -f docker-compose.test.yml down

deploy:
  stage: deploy
  script:
    - docker-compose pull
    - docker-compose up -d --force-recreate
  environment:
    name: production

verify:
  stage: verify
  script:
    - curl -f https://<URL_INTERNA>/health
  after_script:
    - docker system prune -f

rollback:
  stage: rollback
  script:
    - docker-compose down
    - docker-compose -f docker-compose.previous.yml up -d
  when: on_failure
```

### docker-compose.yml
```yaml
version: '3.8'
services:
  wordpress:
    image: wordpress:latest
    ports:
      - "80:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: "<TOKEN_REMOVIDO>"
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wp_data:/var/www/html
    restart: always

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: "<TOKEN_REMOVIDO>"
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: "<TOKEN_REMOVIDO>"
    volumes:
      - db_data:/var/lib/mysql
    restart: always

volumes:
  wp_data:
  db_data:
```

### Resultados
- **Deploy automatizado** com um clique (ou a cada commit)
- **Zero downtime** com verificação de saude pós-deploy
- **Rollback automático** em caso de falha na verificação
- Rastreabilidade completa (cada deploy vinculado a um commit)

### Blog
Artigo detalhado sobre o processo em:
[redesheterogeneas.blogspot.com](https://redesheterogeneas.blogspot.com/)

---

## 6. Infraestrutura TJBA - Wildfly/JBoss com Oracle

### Descrição
Gerenciamento da infraestrutura de middleware do Tribunal de Justica da Bahia, envolvendo
servidores Wildfly/JBoss integrados com Oracle Database, GitLab Runners para CI/CD de
aplicações Java, e monitoramento completo com Zabbix + Grafana.

### Tecnologias Utilizadas
- **Wildfly / JBoss** - Application Server Java (EE)
- **Oracle Database** - Banco de dados corporativo
- **GitLab Runners** - Executores de CI/CD
- **Zabbix** - Monitoramento
- **Grafana** - Dashboards
- **RHEL** - Sistema operacional

### Componentes da Infraestrutura

#### Middleware (Wildfly/JBoss)
- Configuração de **datasources** Oracle (XA e non-XA)
- **Tuning de JVM**: heap, metaspace, garbage collector
- Deploy de aplicações (.war, .ear) em modo standalone e domain
- Configuração de **mod_cluster** ou proxy reverso
- SSL/TLS com certificados internos
- Logging centralizado e rotação

#### Integração com Oracle
- Configuração de drivers JDBC (ojdbc)
- Pool de conexões com verificação de saude
- Configuração de TNS (tnsnames.ora)
- Alta disponibilidade com RAC (Real Application Clusters)

#### CI/CD com GitLab Runners
- Runners dedicados para build e deploy de aplicações Java
- Pipelines com etapas de: compile, test, package, deploy
- Deploy automatizado nos servidores Wildfly
- Variáveis de ambiente e secrets gerenciadas

#### Monitoramento (Zabbix + Grafana)
- Templates Zabbix customizados para Wildfly
- Monitoramento de:
  - Heap e non-heap memory
  - Thread pools (ativo, idle, max)
  - Datasources e conexões JDBC
  - Sessoes HTTP ativas
  - Tempo de resposta de aplicações
- Dashboards Grafana para visualização em tempo real
- Alertas configurados: JVM OutOfMemory, conexões esgotadas, serviço parado

### Arquitetura Simplificada
```
[GitLab] --> [GitLab Runner] --> [Build/Test/Deploy]
                                      |
                                [Wildfly Cluster]
                                /        |        \
                          [Node 1]   [Node 2]   [Node 3]
                              |           |           |
                          +---+-----------+-----------+
                          |
                    [Oracle RAC DB]
                          |
                    [Zabbix + Grafana] --> [Dashboards + Alertas]
```

### Resultados
- Ambiente crítico operando **24x7** com alta disponibilidade
- Deploy de aplicações **automatizado** via GitLab CI/CD
- Monitoramento **proativo** com alertas antes de impactos
- Documentação de procedimentos operacionais
- Redução de incidentes relacionados a configuração manual

---

## 7. Infraestrutura Sudoeste Informatica (Freire)

### Descrição
Arquitetura e gestao completa da infraestrutura cloud da Sudoeste Informatica (tambem referenciada
como "Freire"), provedora de soluções de tecnologia para gestao pública municipal. A infraestrutura
foi projetada para atender múltiplos clientes em regime de multi-tenancy, utilizando **Google Cloud
Platform (GCP)** como plataforma principal de cloud computing.

### Tecnologias Utilizadas
- **Google Cloud Platform (GCP)** - Compute Engine, VPC, Cloud Storage, Cloud DNS
- **Nginx** - Reverse proxy e load balancer para multi-tenancy
- **Softwell** - Plataforma de desenvolvimento rapido de aplicações
- **EVEO (FPG)** - Plataforma de gestao pública
- **Docker** - Containerização de aplicações
- **SQL Server (mssql)** - Banco de dados em containers Docker
- **XCP-ng / XenServer** - Hipervisores para virtualização on-premises
- **OpenVPN** - VPN corporativa para acesso remoto seguro
- **GLPI** - Service desk e catalogo de serviços
- **Nextcloud** - Nuvem privada para armazenamento e colaboração

### Clientes Atendidos
Prefeituras de: Margosa, Barra, Barreiras, Correntina, Eunaplis, Jaguarari, LEM (Luis Eduardo Magalhaes),
Morro do Chapeu, Paripiranga, Senhor do Bonfim, alem do portal orpao.com.br.

### Arquitetura da Infraestrutura

```mermaid
graph TB
    subgraph "Internet / Clientes"
        CLI[Clientes Multi-Tenancy<br/>Prefeituras, Orgaos Públicos]
        VPN[Usuarios Remotos<br/>OpenVPN]
    end

    subgraph "Google Cloud Platform"
        LB[Nginx Reverse Proxy<br/>Load Balancer<br/>multi-tenancy]
        
        subgraph "Compute Engine - VMs"
            SW[Softwell Platform]
            EV[EVEO / FPG]
            SAU[SAU Module]
            CTP[CTP Module]
            NC[Nextcloud]
        end
        
        subgraph "Docker Hosts"
            MSSQL[Docker SQL Server<br/>mssql containers]
        end
        
        subgraph "Storage"
            GCS[Google Cloud Storage<br/>Backups Automatizados]
        end
        
        GLPI[GLPI Service Desk<br/>Catalogo de Serviços]
    end

    subgraph "On-Premises"
        XCP[XCP-ng / XenServer<br/>Hipervisores]
        DC[Domínio / AD]
    end

    CLI -->|HTTPS| LB
    VPN -->|Tunel VPN| LB
    LB --> SW
    LB --> EV
    LB --> SAU
    LB --> CTP
    SW --> MSSQL
    EV --> MSSQL
    SAU --> MSSQL
    CTP --> MSSQL
    MSSQL -->|Backups diarios| GCS
    XCP -->|VMs on-premises| LB
    DC -->|Autenticação| SW
    GLPI -->|Service Desk| CLI
```

### Responsabilidades e Realizacoes

#### Infraestrutura Google Cloud Platform
- Provisionamento e gestao de maquinas virtuais (Compute Engine) para todas as aplicações
- Configuração de VPC, subnets, firewalls e regras de roteamento
- Gerenciamento de Cloud Storage para backups e armazenamento de objetos
- Otimização de custos e direitos de uso

#### Arquitetura Multi-Cliente com Nginx
- Configuração de Nginx como reverse proxy e load balancer para ambientes multi-tenancy
- Roteamento inteligente por domínio (sudoesteinformatica.com.br, freire.com.br, e domínios dos clientes)
- Terminação SSL, caching e compressão
- Health checks e failover automático

#### Plataforma Softwell e EVEO
- Hospedagem e administração da plataforma Softwell de desenvolvimento rapido
- Suporte a plataforma EVEO (FPG) para gestao pública municipal
- Gerenciamento de módulos SAU e CTP
- Manutenção e atualização das aplicações

#### Docker SQL Server e Backups
- Implementação de SQL Server em containers Docker para isolamento e facilidade de gestao
- Automação de backups com scripts shell enviando para Google Cloud Storage
- Politica de retenção e rotação de backups
- Monitoramento de integridade dos bancos de dados

#### Gestao de Hipervisores XCP-ng
- Administração de hipervisores XCP-ng e XenServer para virtualização on-premises
- Gerenciamento de VMs, templates, snapshots e migracoes
- Integração com a infraestrutura cloud para ambientes híbridos

#### VPN Corporativa com OpenVPN
- Configuração e administração de servidor OpenVPN para acesso remoto seguro
- Gerenciamento de certificados e chaves de autenticação
- Roteamento de tráfego e segregação de redes

#### GLPI e Service Desk
- Implementação e configuração do GLPI como central de serviços
- Catalogo de serviços e gerenciamento de incidentes
- Base de conhecimento integrada
- Controle de ativos de TI

#### Documentação Técnica
- Elaboração de documentação detalhada da arquitetura de infraestrutura
- Topologias de rede, diagramas de fluxo e procedimentos operacionais
- Scripts de automação e configuração versionados

### Resultados
- Ambiente multi-cliente operando **24x7** com alta disponibilidade
- Arquitetura escalavel para novos clientes sem impacto nos existentes
- Backups automatizados e seguros com politica de retenção
- Acesso remoto seguro via VPN corporativa
- Documentação completa para operação e troubleshooting
- Service desk integrado com GLPI para suporte eficiente aos clientes

---

## Tecnologias Usadas nos Projetos

| Tecnologia | Projetos |
|------------|----------|
| Ansible | Monitoração TJBA, Config RHEL, EC2 AWS |
| AWX | Monitoração TJBA |
| Docker / Compose | WordPress, App Labeler, Sudoeste Informatica |
| Kubernetes / K3s | TJBA (infra geral) |
| GitLab CI/CD | WordPress, App Labeler, TJBA |
| Terraform | App Labeler |
| CloudFormation | App Labeler, EC2 AWS |
| AWS CDK | App Labeler |
| Pulumi | App Labeler |
| LocalStack | App Labeler |
| GCP | Sudoeste Informatica |
| Nginx | WordPress, Sudoeste Informatica |
| XCP-ng / XenServer | Sudoeste Informatica, TJBA |
| OpenVPN | Sudoeste Informatica |
| GLPI | Sudoeste Informatica |
| Softwell / EVEO | Sudoeste Informatica |
| Zabbix | Monitoração TJBA, TJBA |
| Grafana | Monitoração TJBA, TJBA |
| Prometheus | Monitoração TJBA |
| Wildfly / JBoss | TJBA |
| Oracle | TJBA |
| PostgreSQL / MySQL | Monitoração TJBA, WordPress |
| SQL Server | Sudoeste Informatica |
| AWS (EC2, S3, VPC, IAM) | App Labeler, EC2 AWS |
| Shell Script | Todos |
| Python | App Labeler |

---

*Última atualização: Junho de 2026*

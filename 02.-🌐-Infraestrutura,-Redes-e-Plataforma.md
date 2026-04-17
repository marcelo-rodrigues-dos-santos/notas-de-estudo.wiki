# 2.1 Redes de Computadores

## ● &nbsp; Modelo OSI

## ● &nbsp; Modelo TCP-IP

## ● &nbsp; Topologias

# 2.2 Infraestrutura e Plataforma
## ● &nbsp; Cloud Computing
- **Objetivos e vantagens**:
   - Escalabilidade, elasticidade, mobilidade, redução de custos e acesso a redes privadas de alto desempenho
   - **ISO/IEC 27017**: norma específica para segurança da informação na nuvem
- **Características**
   - Autoatendimento sob demanda
   - Amplo acesso à rede
   - Agrupamento de recursos
   - Elasticidade rápida
   - Serviço medido
- **Modelos de implantação**:
   - **Nuvem Pública**: provisionada para uso do público geral (*multitenancy* - compartilhamento de recursos físicos)
     - **Multi Cloud**: mais de um provedor de nuvem pública na mesma estrutura
   - **Nuvem Privada**: provisionada para uso exclusivo por uma única organização
   - **Nuvem Híbrida**: combina duas ou mais nuvens distintas
   - **Nuvem Comunitária**: utilizada por uma comunidade de usuários que compartilham preocupações compartilhadas
- **Modelos de serviço**:
   - **SaaS**: acesso sob demanda a software de aplicativo hospedado na nuvem e pronto para uso
     - **DaaS** (*Desktop as a Service*): maneira de fornecer ambientes de desktop virtuais completos aos usuários, incluindo sistemas operacionais, aplicações, arquivos e preferências do usuário na nuvem
   - **PaaS**: oferece ambiente de desenvolvimento e execução de aplicações, fornecendo bibliotecas, frameworks, serviços e outras ferramentas suportadas
     - **Serverless**: forma avançada do modelo PaaS, sendo considerado um **FaaS** (*Function as a Service*), que permite aos clientes executar código em resposta a eventos, com modelo de precificação pay-as-you-go (PAYG, pagando apenas pelos recusos usados)
   - **IaaS**: provisiona processamento, armazenamento, redes e outros recursos
- **Estratégias de Migração "7 Rs"**:
   - **Rehosting** (*lift-and-shift*)
   - **Replatforming** (*lift-and-optimize*)
   - **Refactoring** / **Rearchitecting**
   - **Repurchasing** (*drop and shop*)
   - **Retaining**
   - **Retiring**
   - **Relocating**

## ● &nbsp; Edge Computing
- **Fog computing**: camada intermediária (*middleware*) entre a nuvem (*cloud*) e a borda (*edge*)
- **Características**/**vantagens**:
   - Latência ultra baixa
   - Maior segurança e conformidade
   - Resiliência e consistência
   - Interoperabilidade
   - Experiência do usuário
   - Redução de custos
- **Desvantagens/desafios**:
   - Complexidade de implantação
- **Fluxos de *workloads***:
   - ***Upstream***
     - Foco: coleta, filtragem, análise
     - Importância: eficiência, economia, triagem
   - ***Downstream***
     - Foco: entrega rápida
     - Importância: Experiência do usuário

## ● &nbsp; Telefonia IP
- **VoIP** (*Voice over IP*): Tecnologia que permite a transmissão de **voz** (e outros dados de comunicação) como pacotes de dados através de uma rede IP
- **Vantagens**: redução de custos, flexibilidade, mobilidade e integração
- **Elementos** de uma Rede de Telefonia IP:
   - **PABX IP** (IP-PBX) = O coração do sistema, **gerencia** e **controla** todas as chamadas, funcionalidades avançadas (correio de voz, URA) e conecta ramais internos e linhas externas
   - **Hardphone/Softphone** = o *hardphone* é um aparelho **físico** (Telefone IP) conectado à rede de dados, o *softphone* é um **aplicativo** instalado em um computador ou smartphone
   - **Gateway VoIP** = conversão entre os pacotes de voz IP e os sinais da Rede Telefônica Pública Comutada (PSTN)
   - **Servidor de Mediação** (*Media Server*) = processamento de áudio, como conversão de *codecs* e mixagem de voz
- **Protocolos**:
   - **SIP**: é um protocolo de camada de aplicação baseado em texto (similar ao HTTP), usado para **gerenciar sessões** de comunicação multimídia (voz, vídeo, mensagens)
     - **Modos de Operação**:
       - Proxy Server – encaminha requisições e pode impor políticas (controle de chamadas)
       - Registrar Server – recebe e armazena as mensagens REGISTER enviadas pelos clientes SIP
       - Redirect Server – devolve ao cliente o novo endereço do destino, sem encaminhar a chamada
     - **Métodos SIP**:
       - INVITE: Estabelece uma sessão
       - ACK: Confirma o comando INVITE
       - BYE: Finaliza uma sessão
       - CANCEL: Cancela a sessão ainda não respondida
       - REGISTER: Informa a localização do usuário (nome do usuário, IP)
       - OPTIONS: Informa a capacidade e disponibilidade dos telefones de chamada e recebimento SIP
       - PRACK: Possui a mesma função do método ACK, porém é utilizado em mensagens provisórias
       - SUBSCRIBE: A entidade que utiliza este método pede para ser avisada sobre um evento em particular
   - **H.323**: protocolo mais complexo e antigo, baseado em padrão ITU-T
     - Terminais (endpoints) – equipamentos finais que realizam a comunicação
     - Gateways – fazem a interconexão entre redes H.323 e outras redes (por exemplo, PSTN)
     - Gatekeepers – executam funções de controle, como tradução de endereços e gerenciamento de largura de banda
     - MCU (Multipoint Control Unit) – responsável pelo suporte a conferências multiponto
- **Soluções Unificadas de Comunicação em Nuvem (UCaaS)**
   - **Comunicações Unificadas (UC)** = integração de múltiplas formas de comunicação em uma única plataforma
   - **UCaaS** (*Unified Communications as a Service*)
     - Microsoft Teams Phone System
     - Cisco Webex Calling
     - Zoom Phone
# 2.3 Virtualização e Containers
## ● &nbsp; Virtualização
- **Benefícios**
   - Aproveitamento de recursos subutilizados
   - Economia de energia, manutenção e espaço físico
   - Redução de custos
   - Isolamento de ambientes (*sandbox*)
   - Escalabilidade e elasticidade
   - Base da *cloud computing*
- **Tipos de Hypervisor** (VMM)
   - Tipo 0: embutido no hardware/firmware
   - Tipo 1: Nativo (*Bare Metal*)
   - Tipo 2: Hospedado
- **Técnicas de Virtualização**
   - Virtualização completa (*Full Virtualization*)
   - Paravirtualização (SO modificado, hypercalls)
   - Virtualização assistida por hardware
- **Virtualização de rede**
   - NFV (*Network Function Virtualization*)
   - SDN (*Sofwtare Defined Networking*)
- **Virtualização de armazenamento**
   - Pool de armazenamento lógico
   - SAN e NAS
- **HCI** (Infraestrutura Hiperconvergente)
   - Nós hiperconvergentes: computação, rede e armazenamento
- **Acesso remoto**
   - VNC (*Virtual Network Computing*)
      - Protocolo RFB (*Remote FrameBuffer*)
         - Porta TCP 5800 (navegador) e TCP 5900 (conexão direta)
      - VNC Server
      - VNC Viewer

### ● &nbsp; VMWare / Hyper-V

| Aspecto | VMWare Sphere | Hyper-V |
| --- | --- | --- |
| Hypervisor | ESXi | Hyper-V |
| Gerenciamento | vCenter | Hyper-V Manager / System Center |
| Migração ao vivo | vMotion | Live Migration |
| Snapshot | Snapshot | Checkpoint |
| Disco Virtual | VMDK | VHD / VHDX |
| Integração | Multiplataforma | Forte integração com Windows |

- **cmdlets**<br>

```
----------            -----------
| VMWare |            | Hyper-V |
----------            -----------

New-VM                New-VM                   → cria uma nova VM
Start-VM              Start-VM                 → inicia uma VM
Get-VM                Get-VM                   → lista VMs
Stop-VM               Stop-VM                  → desliga uma VM
Remove-VM             Remove-VM                → exclui uma VM

Get-HardDisk          Get-VMHardDiskDrive      → lista discos virtuais de uma VM
New-HardDisk          New-VHD                  → criar um novo disco virtual
New-HardDisk          Add-VMHardDiskDrive      → conecta novo disco rígido a uma VM
Set-HardDisk          Set-VHD                  → altera propriedades de discos

Get-VirtualSwitch     Get-VMSwitch             → lista switches virtuais
New-VirtualSwitch     New-VMSwitch             → cria um novo switch
Get-NetworkAdapter    Get-VMNetworkAdapter     → mostra adaptadores de rede das VMs
Set-NetworkAdapter    Set-VMNetworkAdapter     → configura adaptadores de rede
Set-NetworkAdapter    Connect-VMNetworkAdapter → conecta adaptador de rede de uma VM a um switch

Move-VM               Move-VM                  → migra uma VM entre hosts ou datastores (migra VM p/ outro host)
Export-VApp           Export-VM                → exporta aplicações virtuais (exporta uma VM para backup)
Import-VApp           Import-VM                → importa aplicações virtuais (importa uma VM previamente exportada)

Configurações avançadas:

VMWare:

Get-VMHost         → informações sobre hosts ESXi
Set-VMHost         → altera configurações de host
Get-Cluster        → consulta clusters vSphere
New-Cluster        → cria um cluster

Hyper-V:

Add-VMAssignableDevice    → adiciona dispositivo físico a uma VM
Set-VMProcessor           → configura número de núcleos e afinidade de CPU
Set-VMMemory              → ajusta memória dinâmica ou estática da VM
Checkpoint-VM             → cria um ponto de verificação (snapshot)
```

## ● &nbsp; Containers
### ● &nbsp; Docker
- **Conceitos e Recursos**
   - **cgroups**: controle e eficiência dos recursos
   - **namespaces**: recursos do kernel que isolam recursos entre processos
   - **Imagem**: contém o sistema de arquivos, bibliotecas e dependências necessárias para rodar uma aplicação
   - **Container**: instância em execução de uma imagem
   - **Dockerfile**: arquivo de texto que descreve como construir uma imagem
   - **Docker Engine**: motor que executa e gerencia containers
   - **Volumes**: mecanismo para persistência de dados fora do ciclo de vida do container
   - **Registry**: repositório de imagens Docker
   - **Docker Swarm**: orquestração de múltiplos containers
- **Melhores práticas**
   - **Multi-stage build**
   - **Base image**
   - **Ephemeral**
   - **Build cache**
   - **.dockerignore**
   - **RUN concatenados**

- **Comandos**
```
docker ps                     Lista os containers em execução (-a inclui os parados)
docker run <imagem>           Cria e executa um container
docker start <id>             Inicia um container
docker stop <id>              Para um container
docker restart <id>           Reinicia um container
docker rm <id>                Remove um container

docker build -t <nome>:<tag>  Cria uma imagem a partir de um Dockerfile
docker pull <imagem>          Baixa uma imagem do Docker Hub
docker image ls               Lista imagens disponíveis localmente
docker rmi <imagem>           Remove uma imagem
docker run -v                 (Bind Mount) Mapeia um diretório no host para um diretório dentro do container

docker exec -it <id> bash     Abre um terminal interativo dentro do container
docker logs <id>              Mostra os logs de execução do container
docker inspect <id>           Exibe informações detalhadas sobre o container

docker volume ls              Lista volumes
docker volume rm <nome>       Remove um volume
docker network ls             Lista redes
docker network create <nome>  Cria uma rede

docker compose up -d          Sobe os serviços definidos em docker-compose.yml
docker compose down           Derruba todos os serviços
docker compose ps             Lista serviços ativos
docker compose logs           Mostra logs dos serviços
docker compose build          Reconstrói imagens definidas no Compose
```

### ● &nbsp; Kubernetes
- Arquivo de configuração YAML:
```
apiVersion:
kind:
metadata:
  name:
spec:
  selector:
    
  ports:
```

| **Categoria**               | **Objetos possíveis em `kind:`**                                                                 | **Uso principal**                                |
|------------------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------|
| **Workloads (aplicações)**   | `Pod`, `Deployment`, `ReplicaSet`, `StatefulSet`, `DaemonSet`, `Job`, `CronJob`                 | Executar e gerenciar aplicações                  |
| **Serviços de rede**         | `Service`, `Ingress`, `Endpoint`, `NetworkPolicy`                                               | Expor aplicações e controlar tráfego             |
| **Configuração e dados**     | `ConfigMap`, `Secret`, `PersistentVolume`, `PersistentVolumeClaim`, `StorageClass`              | Armazenar configurações e dados persistentes     |
| **Gerenciamento de cluster** | `Node`, `Namespace`, `ResourceQuota`, `LimitRange`                                              | Organizar e limitar recursos do cluster          |
| **Controle de acesso**       | `Role`, `ClusterRole`, `RoleBinding`, `ClusterRoleBinding`, `ServiceAccount`                    | Definir permissões e segurança                   |
| **Outros recursos úteis**    | `HorizontalPodAutoscaler`, `PodDisruptionBudget`, `PriorityClass`                               | Escalabilidade, disponibilidade e prioridades    |

- **Cluster**
   - *Master Node* (Plano de Controle): responsável por gerenciar o cluster
   - *Worker Nodes*: executam os containers (Pods)
- **Pod**: menor unidade de execução
- **Service**:
   - ClusterIP: comunicação interna
   - NodePort: expõe serviço em uma porta
   - LoadBalancer: integra com balanceadores externos
- **ConfigMap**: armazena configurações não sensíveis (variáveis de ambiente, arquivos)
- **Secret**: armazena dados sensíveis (senhas, tokens, chaves)
- **Namespace**: divide o cluster em ambientes lógicos (desenvolvimento, teste, produção)
- **Ingress**: controla acesso externo aos serviços via HTTP/HTTPS
- **Controllers**: garantem que o estado desejado seja mantido
   - ReplicaSet: garante que um número mínimo de **pods** esteja sempre em execução (pode inicializar em paralelo)
   - StatefulSet: informações com estado, aqui a ordem é importante para criação e deleção (inicialização em sequencial)
   - DaemonSet: garante um **pod** por por nó do cluster; normalmente usado para monitoramento
   - Job: recurso usado para executar tarefas pontuais
      - CronJob: execução de ações repetitivas em horários agendados
      - Parallel Jobs: 
- **Liveness Probe**: verifica se o container está vivo; se falhar, o container é reiniciado
- **Readness Probe**: verifica se o container está pronto para receber tráfego, se não estiver é temporariamente removido do Service

![Kubernetes](/marcelo-d3v/documentation/blob/main/imgs/Kubernetes.png)

✵ **kube-apiserver** = o servidor API é o frontend do plano de controle do Kubernetes<br>
✵ **etcd** = armazenamento de apoio do Kubernetes para todos os dados do cluster<br>
✵ **kubescheduler** = monitora pods recém-criados sem nenhum nó atribuído e seleciona um nó para execução<br>
✵ **kube-controller-manager** = executa processos do controlador<br>
✵ **cloud-controller-manager** = incorpora lógica de controle específica da nuvem<br>

# 2.4 Operação e Confiabilidade
## ● &nbsp; Observabilidade e Monitoramento
- **Os 3 Pilares**
   - **Métricas** = **Valores numéricos** que variam com o tempo (ex.: CPU, memória, requisições/seg)
   - **Logs** = **Registros** textuais e **estruturados** de eventos
   - **Traces** = **Rastreamento** de uma requisição de **ponta a ponta** (*end-to-end*) entre serviços e componentes
- **Protocolos**
   - **SNMP** = Monitoramento de equipamentos de rede
     - **Manager** – servidor de monitoramento.
     - **Agent** – dispositivo monitorado.
     - **MIB** (Management Information Base) – base de objetos gerenciados.
     - **Versões**:
        - v1 – básica, insegura
        - v2c – performance melhor, ainda insegura (community strings)
        - v3 – adiciona autenticação e criptografia (mais segura)
     - **Comunicação**:
        - Polling (ativo e periódico): GET, GET-NEXT, GET-BULK
        - Notificações (reativo e imediato): TRAP (não confirmado), INFORM (confirmado)
   - **NetFlow**/**sFlow**/**IPFix** = Monitoramento de fluxos de tráfego
   - **ICMP** = Monitoramento de disponibilidade e latência (ping, tracerout)
   - **WMI**/**WinRM** = Monitoramento remoto de máquinas Windows
   - **Syslog** = Registro centralizado de logs (porta **514/UDP**)
     - Campo **Facility** (origem)
     - Campo **Severity** (importância: Emergency, Error, Notice)
- **Ferramentas**
   - **Prometheus** = Coletor de métricas por **pull** (*scraping*), *time series*, **PromQL**, exporters, alertmanager
   - **Grafana** = *Dashboards* multiplataforma para visualização (métricas, logs e traces)
   - **Elastic Stack** = Manipulação centralizada de *logs* e métricas em **tempo real**
   - **Loki** = Agregação eficiente e econômica de *logs*. Indexa apenas os **metadados** dos *logs*, chamados de ***labels***
   - **Jaeger/Zipkin** = Tracing distribuído
   - **OpenTelemetry** = **Padrão aberto** para coleta de dados de **telemetria** (métricas, logs e traces), usa o protocolo **OTLP**
- **Monitoramento de Performance de Aplicações - APM**
   - Monitorar internamente a aplicação, desde o código até a infraestrutura
   - **Funcionalidades**:
     - Tempo de resposta por endpoint
     - Rastreamento de transações
     - Monitoramento de queries SQL
     - Distributed tracing
     - Uso de CPU/memória por processo
     - Detecção de gargalos no código
     - Mapa de dependências
     - Erros e exceções 
   - **Ferramentas APM**:
     - New Relic
     - Dynatrace
     - Datadog APM
     - AppDynamics
     - Elastic APM
- **Métricas de SLI/SLO**
   - **SLI** (*Service Level Indicator*) = É uma **métrica** quantitativa que mede um aspecto específico da qualidade do serviço
   - **SLO** (*Service Level Object*) = É a **meta** ou o valor-alvo definido para um ou mais SLIs durante um período específico
- **Alerting inteligente**
   - Monitoramento avançado (baseado em **SLO**) que utiliza **automação**, **aprendizado de máquina** (ML) e **inteligência artificial** (IA) para reduzir o "ruído" de alertas irrelevantes, focar no impacto real ao usuário e prever problemas proativamente
     - Taxa de erro, tendências (algoritmos), limiares dinâmicos, SLOs, anomalias detectadas por IA

## ● &nbsp; FinOps
- **Fase 1: Informar**
   - Alocação de Custos (*Tagging*)
     - Uso de metadados (*tags*) nos recursos de *cloud* para identificar **responsáveis** pelos custos
   - Monitoramento em Tempo Real do consumo
   - Análise de *Drivers* de Custo
- **Fase 2: Otimizar**
   - ***Right-sizing***
   - ***Reserved Instances*** (RIs)
   - ***Saving Plans***
   - ***Committed Use Discounts*** (CUDs)
   - **Desativação de Recursos Ociosos** (*Idle Resources*)
- **Fase 3: Operar**
   - **Orçamentação** (*Budgeting*)
   - **Automação de Desligamento** (*Schedule Shutdown*)
   - **Centro de Excelência em Nuvem** (*Cloud Center of Excellence* - CCoE)
   - **Alertas de Orçamento**
   - **Showback** (Prestação de contas) = fatura **informativa**
   - **Chargeback** (Cobrança) = fatura **real** <br><br>
- **Ferramentas de CCM** (*Cloud Cost Management*)
   - Ferramentas nativas:
     - AWS Cost Explorer
     - Azure Cost Management
     - Google Cloud Cost Management
   - Plataformas de terceiros:
     - CloudHealth, Apptio ou Kubecost

## ● &nbsp; SASE
- ***Secure Access Service Edge***: **Convergência** de rede e segurança em uma plataforma única na nuvem
- **Vantagem**: Ao distribuir a segurança por pontos de presença (PoPs) globais, o SASE garante que o tráfego seja inspecionado perto do usuário (*Service Edge*), evitando o *hairpinning* (roteamento desnecessário para o datacenter central)
- **Componentes**:
   - **SD-WAN** (*Software-Defined Wide Area Network*): É o componente de **rede** do SASE
     - Otimização e roteamento inteligente do tráfego
     - Conexões seguras entre filiais, usuários e nuvem
     - Redução de custos comparado a MPLS
     - Priorização de aplicações (QoS)
   - **FWaaS** (*Fire Wall as a Service*): Fire Wall moderno entregue pela nuvem
     - Regras de firewall centralizadas
     - Inspeção de pacotes
     - IPS/IDS (detecção e prevenção de intrusão)
     - Proteção contra ameaças avançadas
     - Políticas uniformes para todos os pontos de acesso
   - **CASB** (*Cloud Access Security Broker*): Controla e monitora o uso de aplicações em nuvem
     - Visibilidade de apps usadas na empresa (shadow IT)
     - Controle de acesso a aplicações SaaS
     - DLP para dados em nuvem
     - Políticas de segurança por usuário, local e dispositivo
   - **ZTNA** (*Zero Trust Network Access*): Substituto moderno das VPNs tradicionais
     - Acesso com o princípio “nunca confie, sempre verifique”
     - Conexão apenas a recursos específicos (não toda a rede)
     - Autenticação contínua
     - Avaliação de contexto (usuário, dispositivo, localização, risco)
   - **SWG** (*Secure Web Gateway*): Camada de proteção para navegação web
     - Filtragem de URLs
     - Bloqueio de sites maliciosos
     - Inspeção de tráfego HTTPS
     - Proteção contra malware na web
     - Políticas de acesso por categorias

![Sase](/marcelo-d3v/documentation/blob/main/imgs/sase.png)
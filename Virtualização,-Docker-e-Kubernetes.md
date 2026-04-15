## Virtualização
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

### VMWare e Hyper-V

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

## Docker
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

## Kubernetes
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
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

**Gerenciamento de Máquinas Virtuais** <br>
VMWare e Hyper-V
```
New-VM     → cria uma nova VM
Start-VM   → inicia uma VM
Stop-VM    → desliga uma VM
Remove-VM  → exclui uma VM
Get-VM     → lista informações sobre VMs
```
**Discos e Armazenamentos**<br>
```
VMWare:

Get-HardDisk         → lista discos virtuais de uma VM
New-HardDisk         → adiciona novo disco a uma VM
Set-HardDisk         → altera propriedades de discos
Get-Datastore        → consulta datastores disponíveis

Hyper-V:

Add-VMHardDiskDrive  → adiciona um disco rígido a uma VM
New-VHD              → cria um novo disco virtual
Resize-VHD           → altera o tamanho de um disco virtual
Convert-VHD          → converte o formato de um disco virtual
```
**Redes**<br>

```
VMWare:

Get-VirtualSwitch    → lista switches virtuais
New-VirtualSwitch    → cria um novo switch
Get-NetworkAdapter   → mostra adaptadores de rede das VMs
Set-NetworkAdapter   → configura adaptadores de rede

Hyper-V:

New-VMSwitch               → cria um switch virtual
Get-VMSwitch               → lista switches virtuais
Connect-VMNetworkAdapter   → conecta adaptador de rede de uma VM a um switch
Set-VMNetworkAdapter       → configura propriedades de adaptadores de rede
```
**Migração e Backup**<br>

```
VMWare:

Move-VM             → migra uma VM entre hosts ou datastores
Export-VApp         → exporta aplicações virtuais
Import-VApp         → importa aplicações virtuais

Hyper-V:

Move-VM             → migra uma VM para outro host
Export-VM           → exporta uma VM para backup
Import-VM           → importa uma VM previamente exportada
```
**Configurações avançadas**<br>

```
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
- **Objetos** (Arquivo YAML)
   - apiVersion
   - kind
   - metadata
   - spec
- **Cluster**: conjunto de máquinas (nós) que executam aplicações containerizadas
   - *Master Node* (Plano de Controle): responsável por gerenciar o cluster
   - *Worker Nodes*: executam os containers (Pods)
- **Pod**: menor unidade de execução
- **Service**: Abstração que expõe Pods para comunicação interna ou externa
   - ClusterIP: comunicação interna
   - NodePort: expôe serviço em uma porta
   - LoadBalancer: integra com balanceadores externos
- **ConfigMap**: armazena configurações não sensíveis (variáveis de ambiente, arquivos)
- **Secret**: armazena dados sensíveis (senhas, tokens, chaves)
- **Namespace**: divide o cluster em ambientes lógicos (desenvolvimento, teste, produção)
- **Ingress**: controla acesso externo aos serviços via HTTP/HTTPS
- **Controllers**: garantem que o estado desejado seja mantido
   - ReplicaSet: número mínimo de *pods* em execução (inicialização em paralelo)
   - StatefulSet: informações com estado (inicialização sequencial)
   - DaemonSet: um *pod* por nó do cluster
   - Job: recurso usado para executar tarefas pontuais
      - CronJob
      - Parallel Jobs
- **Liveness Probe**: verifica se o container está vivo; se falhar, o container é reiniciado
- **Readness Probe**: verifica se o container está pronto para receber tráfego, se não estiver é temporariamente removido do Service
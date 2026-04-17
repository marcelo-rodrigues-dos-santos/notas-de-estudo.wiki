# Fundamentos de SO
- **Tipos**
   - **Monoprogramado**
      - Estados: Novo -> Executando -> Terminado
   - **Multiprogramado**
      - Sistemas Batch
      - Sistemas Interativos
      - Sistemas de Tempo Compartilhado
      - Sistemas de Tempo Real
      - Sistemas Distribuídos
- **Estruturas**
   - **Monolítico** | **Microkernel** | Camadas | Máquina Virtual
- **Modos de operação**
   - Modo **Usuário**
   - Modo **Kernel** (Núcleo/Supervisor)
- **Chamadas de Sistema** (*syscalls*) e **Interrupção**
   - **Traps** (interrupção síncrona gerada por software)
   - Interrupções (interrupção assíncronas gerada por hardware)

# Gerenciamento de Processos
- **Características/tipos**
   - CPU-bound
   - I/O-bound
- **Tabela de Processos**
   - **PCBs** - *Process Control Block*
      - Identificador do Processo (PID)
      - Estado do Processo
         - Novo → **Pronto** → **Executando** → **Bloqueado** → Finalizado
      - Contexto da CPU/Registradores (incluindo o Contador de Programa - PC)
      - Informações de Escalonamento
      - Gerenciamento de Memória
      - Informações de I/O

![Diagrama de Estado](/marcelo-d3v/documentation/blob/main/imgs/SO_DiagramaDeEstados.png)

- **Encerramento de processo**
   - Saída normal (voluntária)
   - Saída por erro (voluntária)
   - Erro fatal (involuntária)
   - Morto por outro processo (involuntária)

- **Escalonamento**
   - **Categorias**: preemptivo e não preemptivo
   - **Despachante** (*Dispatcher*): armazena e recupera o contexto e atualiza as informações no PCB
   - **Escalonador** (*Scheduler*): escolhe a próxima tarefa a receber o processador
   - **Métricas**
      - Latência de despacho
      - Quantum de despacho
      - Tempo de preempção
      - *Turnaround*
   - **Algoritmos de escalonamento**

| Sistemas Batch | Sistemas Interativos | Sistemas de Tempo Real |
| --- | --- | --- |
| FCFS (*First-Come First-Served*) | Round-Robin | Hard Real Time |
| SJF (*Shortest Job First*) | Prioridade | Soft Real Time |
| SRTN (*Shortest Remaining Time Next*) | Múltiplas filas | Estáticos |
|  | SPN (*Shortest Process Next*) | Dinâmicos |
|  | Garantido |  |
|  | Lottery |  |
|  | Faire-Share |  |

- **IPC (*Inter-Process Communication*)**
   - **Pipe** = comunicação unidirecional entre processos
   - **Região crítica** = trecho de código que acessa um recurso compartilhado

| Problema            | Descrição resumida | Soluções típicas | Foco da solução |
|---------------------|--------------------|------------------|------------------|
| **Race Condition** (Condição de Corrida) | Dois ou mais processos acessam recurso compartilhado simultaneamente, gerando resultados incorretos. | **Exclusão mútua** (Mutex, Semáforos, Monitores, Algoritmo de Peterson, Espera Ocupada (*Busy Waiting*), Primitivas *Sleep/Wakeup*) | Sincronização |
| **Deadlock** (Interbloqueio) | Processos ficam presos esperando recursos que nunca serão liberados. | Prevenção (evitar condições necessárias), Evitação (**Algoritmo do Banqueiro**), **Algoritmo do Avestruz** (ignora sua existência), Detecção e recuperação (encerrar processos ou liberar recursos) | Gerência de recursos |
| **Starvation** (Inanição) | Um processo nunca consegue acesso ao recurso porque outros sempre passam na frente. | Políticas de escalonamento justas (round-robin, aging para aumentar prioridade de processos antigos) | Políticas de escalonamento
| **Livelock** | Processos continuam ativos, mas não avançam porque ficam ocupados tentando evitar conflito. | Protocolos de retrocesso com espera aleatória, limitar tentativas de repetição, coordenação mais rígida para garantir progresso | Garantia de progresso |

- Regras para **programação concorrente** (requisitos para solução da região crítica)
   - [1] Apenas um processo pode estar na região crítica de cada recurso ao mesmo tempo
   - [2] Um processo fora da região crítica não deve bloquear outro processo
   - [3] Um processo não pode esperar eternamente para entrar em sua região crítica
   - [4] Não se deve depender da velocidade ou do número de CPUs
- ***Threads***
   - *User-level threads* (Modelo N:1)
   - *Kernel-level threads* (Modelo 1:1)
   - Híbridas (Modelo N:M)
   - Características:
      - Compartilhamento de endereçamento de memória
      - Mais fáceis de criar e destruir
      - Sobreposição com atividades de E/S

# Gerenciamento de Memória
- **Conceitos básicos**
   - MMU (*Memory Management Unit*)
      - Endereço lógico → endereço físico
      - TLB (*Translation Lookaside Buffer*)
   - Proteção de memória
      - Limites de endereço (base e limite)
      - Bits de proteção
   - Hierarquia de memória

![Hierarquia de Memória](/marcelo-d3v/documentation/blob/main/imgs/SO_HierarquiaDeMemoria.webp)

- **Tipos de alocação**
   - Estática
   - Dinâmica
- **Algoritmos de alocação**
   - Primeira escolha
   - Melhor escolha
   - Pior escolha
- **Técnicas clássicas**
   - Overlay
   - Partições (fixas e variáveis)
   - Paginação 
   - Segmentação
   - Segmentação paginada
   - Swapping
   - Memória Virtual
      - Técnicas de implementação
         - Paginação sob demanda: Tabela de páginas, páginas(disco) → frames(RAM)
         - Algoritmos de substituição de páginas (FIFO, LRU, Ótimo, *Clock*)
      - *Page fault*
      - *Thrashing*
      - Fragmentação interna

# Gerenciamento de E/S
- **Estruturas**: Controladoras, *Drivers*
- **Classificação de E/S**
   - Tipo de conexão: Serial e Paralela
   - Tipo de transferência: Dispositivos de bloco e Dispositivos de caractere
   - Tipo de compartilhamento de conexões: Ponto a Ponto e Multiponto
- **Técnicas de acesso a dispositivos**
   - PMIO (*Port-Mapped I/O*)
   - MMIO (*Memory-Mapped I/O*)
- **Técnicas de transferência de dados**
   - E/S Programada (*Polling*)
   - E/S por Interrupções
   - DMA (*Direct Memory Access*)
- **Técnicas de otimização**:
   - *Buffering* = sincronizar velocidades entre produtor e consumidor
   - *Caching* = dados frequentemente acessados
   - *Spooling* = enfileiramento de operações em disco/memória para dispositivos lentos
- **Modelos de E/S**: Síncrono, Assíncrono, Bloqueante / Não Bloqueante
- **Escalonamento de E/S**
   - FCFS (*First-Come, First-Served*)
   - SSTF (*Shortest Seek Time First*)
   - SCAN (*Elevator Algorithm*)
   - C-SCAN (*Circular SCAN*)

# Gerenciamento do Sistema de Arquivos
- **Alocação**
   - Contínua, Encadeada, Indexada
- **Estruturas**
   - FAT (*File Allocation Table*), I-nodes
- **Gerenciamento de blocos livres**
   - Lista encadeada, Mapa de bits, Agrupamento, Contagem
- **Segurança**
   - *Journaling*, Permissões (ACLs), Criptografia
- **Exemplos**
   - FAT32, ex-FAT, NTFS, ext3, ext4, APFS
- **Operações**
   - Create, Read, Delete, Open, Close, Write, Append, Seek, Get attributes, Set attributes, Rename

# Shell Script

# Sistemas de Informação
## Sistemas de Informações Geográficas (SIG)

- **Geoinformação**
   - **Representação**
      - Modelo de raster: matricial
      - Vetorial: pontos, linhas e polígonos
   - **Padrões**
      - FGDC: comitê dos EUA responsável por coordenar o desenvolvimento de padrões e políticas para dados geoespaciais no governo federal
      - Série ISO 191xx: conjunto de normas internacionais desenvolvidas pela ISO/TC 211, voltadas para a padronização de informações geográficas
- **Localização Espacial**
   - **Sistema de Coordenadas Geográficas**
      - Latitude (ϕ): Equador 90° sul e 90° norte
      - Longitude (λ): Greenwich 180° oeste e 180° leste
   - **Sistemas de Referência Geodésicos**
      - WGS84 (*World Geodetic System 1984*)
      - SIRGAS2000 (Sistema de Referência Geocêntrico para as Américas)
   - **Superfícies de Projeção Cartográfica**
      - Cilíndrica: regiões equatoriais
      - Cônica: médias latitudes
      - Plana/azimutal: áreas polares
   - **Propriedades das projeções**
      - Conformidade
      - Equivalência
      - Equidistância
      - Azimutabilidade
- **Arquitetura Básica** (Cliente-Servidor)
   - Camada de Apresentação
   - Camada de Lógica
   - Camada de Dados

![Métricas BD](/marcelo-d3v/documentation/blob/main/imgs/SIG_arquitetura.png)
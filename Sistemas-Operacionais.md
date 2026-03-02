## Fundamentos de SO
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

## Gerenciamento de Processos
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

- **Características/tipos**
   - CPU-bound
   - I/O-bound
- **Escalonamento**
   - **Categorias**: preemptivo e não preemptivo
   - **Despachante** (*Dispatcher*): armazena e recupera o contexto e atualiza as informações no PCB
   - **Escalonador** (*Scheduler*): escolhe a próxima tarefa a receber o processador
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
   - **Região crítica** = trecho de código que acessa um recurso compartilhado

| Problema            | Descrição resumida | Soluções típicas | Foco da solução |
|---------------------|--------------------|------------------|------------------|
| **Race Condition** (Condição de Corrida) | Dois ou mais processos acessam recurso compartilhado simultaneamente, gerando resultados incorretos. | **Exclusão mútua** (Mutex, Semáforos, Monitores, Algoritmo de Peterson, Espera Ocupada (*Busy Waiting*), Primitivas *Sleep/Wakeup*) | Sincronização |
| **Deadlock** (Interbloqueio) | Processos ficam presos esperando recursos que nunca serão liberados. | Prevenção (evitar condições necessárias), **Evitação** (Algoritmo do banqueiro), Detecção e recuperação (encerrar processos ou liberar recursos) | Gerência de recursos |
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
   - Característica: Compartilhamento de memória e menor *overhead*

## Gerenciamento de Memória
- **Conceitos básicos**
   - Endereço lógico X físico
   - Hierarquia de memória
   - MMU (*Memory Management Unit*)
   - Proteção de memória

![Hierarquia de Memória](/marcelo-d3v/documentation/blob/main/imgs/SO_HierarquiaDeMemoria.webp)

- **Técnicas de alocação**
   - Partições
   - Paginação
   - Segmentação
   - Segmentação paginada
   - Swapping

| Contígua | Paginação | Segmentação | Segmentação + Paginação |
| --- | --- | --- | --- |
| Partições fixas | Frames | Segmentos lógico | Tradução de endereços |
| Partições variáveis | Páginas | Compartilhamento mais natural | Cálculo de número de páginas |
| Fragmentação interna e externa | Tabela de páginas |  | Fragmentação |
|  | TLB |  |  |
- **Memória Virtual**
   - Conceitos
      - Demanda por paginação
      - Page fault
      - *Thrashing*
   - Algoritmos de substituição
      - FIFO
      - LRU
      - Ótimo
      - *Clock*
## Gerenciamento de E/S
- **Conceitos**
   - Dispositivos de bloco vs caractere
   - Drivers
   - *Buffering*
   - *Spooling*
   - Cache de disco
- **Técnicas de I/O**
   - I/O programada
   - I/O por interrupção
   - DMA (Direct Memory Access)
## Gerenciamento de Sistemas de Arquivos
- **Métodos de alocação**
   - Contígua
   - Encadeada
   - Indexada
- Estrutura de diretórios
- Controle de acesso
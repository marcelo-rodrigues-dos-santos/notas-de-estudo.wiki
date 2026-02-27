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
- Estruturas
   - **Monolítico** | **Microkernel** | Camadas | Máquina Virtual
- Modos de operação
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
         - Novo - **Pronto** - **Executando** - **Bloqueado** - Finalizado
      - Contexto da CPU/Registradores (incluindo o Contador de Programa - PC)
      - Informações de Escalonamento
      - Gerenciamento de Memória
      - Informações de I/O

![Diagrama de Estado](/marcelo-d3v/documentation/blob/main/imgs/SO_DiagramaDeEstados.png)

- **Características**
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

- ***Threads***
   - *User-level threads* (Modelo N:1)
   - *Kernel-level threads* (Modelo 1:1)
   - Híbridas (Modelo N:M)
   - Característica: Compartilhamento de memória e menor *overhead*
- **IPC (*Inter-Process Communication*)**

| Problemas de sincronização | Conceito | Soluções |
| --- | --- | --- |
| *Race Condition* | Acesso simultâneo ao recurso (região crítica) | Exclusão mútua (Mutex) |
| *Deadlock* | Espera indefinida pelo recurso | Posse e espera Semáforos (binário e contador) |
| *Starvation* | Não consegue acesso ao recurso | *Spinlock* Espera circular |
| *Livelock* | Processos parados para evitar conflitos | Não preempção Monitores|


## Gerenciamento de Memória
- Conceitos básicos
   - Endereço lógico X físico
   - MMU (*Memory Management Unit*)
   - Proteção de memória
- **Técnicas de alocação**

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
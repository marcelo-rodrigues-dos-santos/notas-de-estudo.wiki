## Fundamentos de Sistemas Operacionais
- **Kernel** X **Sistema Operacional**
- **Modo usuário X **modo núcleo**
- **Chamadas de sistema** (*system calls*)
- **Estruturas** de SO
   - Monolítico
   - Microkernel
   - Híbrido
- **Tipos** de SO
   - Batch
   - Multiprogramação
   - Multitarefa
   - Tempo real (*hard* x *soft*)
   - Distribuídos
   - Embarcados
## Gerenciamento de Processos e fluxos de execução (*Threads*)
- **Estados dos Processos**
   - Novo
   - Pronto
   - Executando
   - Bloqueado
   - Finalizado

![Diagrama de Estado](/marcelo-d3v/documentation/blob/main/imgs/SO_DiagramaDeEstados.png)

- **PCB** (*Process Control Block*)
   - PID
   - Estado
   - Registradores
   - Contador de Programa
   - Informações de Memória
- **Escalonamento de CPU**
   - Conceitos
      - Preempção
      - *Dispatcher*
      - *Context switch*
   - **Algoritmos**
      - FCFS
      - SJF
      - Prioridade
      - Round Robin
      - Multilevel Queue
      - Multilevel Feedback Queue
- ***Threads***
   - **Tipos**
      - *User-level threads*
      - *Kernel-level threads*
   - **Vantagens**
      - Compartilhamento de memória
      - Menor *overhead*
- **Concorrência e sincronização**
   - Problemas clássicos
      - Condição de corrida
      - Região crítica
      - Deadlock
      - *Starvation*
   - Mecanismos
      - Mutex
      - Semáforos (binário e contador)
      - Monitores
      - *Spinlock*
   - Deadlock (condições necessárias)
      - 1. Exclução mútua
      - 2. Posse e espera
      - 3. Não preempção
      - 4. Espera circular
## Gerenciamento de Memória
## Gerenciamento de sistemas de arquivos
## Sistemas de I/O
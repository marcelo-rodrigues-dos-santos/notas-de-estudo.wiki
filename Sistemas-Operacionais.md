## Fundamentos de Sistemas Operacionais
- **Kernel** X **Sistema Operacional**
- **Modo usuário** X **modo núcleo**
- **Chamadas de sistema** (*system calls*)
- **Estruturas**
   - Monolítico | Microkernel | Híbrido
- **Tipos**
   - Batch | Multiprogramação | Multitarefa | Tempo real (*hard* x *soft*) | Distribuídos | Embarcados
## Gerenciamento de Processos e fluxos de execução (*Threads*)
- **Estados dos Processos**
   - Novo - Pronto - Executando - Bloqueado - Finalizado

![Diagrama de Estado](/marcelo-d3v/documentation/blob/main/imgs/SO_DiagramaDeEstados.png)

- **PCB** (*Process Control Block*)
   - PID
   - Estado
   - Registradores
   - Contador de Programa
   - Informações de Memória
- **Escalonamento de CPU**
   - **Conceitos**
      - Preempção: É a capacidade do sistema operacional de interromper a execução de um processo antes que ele termine voluntariamente
      - *Dispatcher*: É o módulo do sistema operacional responsável por entregar o controle da CPU a um processo selecionado pelo escalonador
      - *Context switch*: É o processo de salvar o estado do processo atual (registradores, contador de programa, variáveis) e carregar o estado de outro processo
   - **Algoritmos**
      - FCFS
      - SJF
      - Prioridade
      - Round Robin
      - Multilevel Queue
      - Multilevel Feedback Queue
- ***Threads***
   - Tipos: *User-level threads* e *Kernel-level threads*
   - Vantagens: Compartilhamento de memória e menor *overhead*
- **Concorrência e sincronização**

| Problemas clássicos | Mecanismos | Deadlock (condições necessárias) |
| --- | --- | --- |
| Condição de corrida | Mutex | Exclusão mútua |
| Região crítica | Semáforos (binário e contador) | Posse e espera |
| Deadlock | Monitores | Não preempção |
| *Starvation* | *Spinlock* | Espera circular |

## Gerenciamento de Memória
## Gerenciamento de sistemas de arquivos
## Sistemas de I/O
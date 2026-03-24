# Arquitetura de Software
- Monolítica
- Camadas (Layers)
- Hexágono
- Dutos e Filtros (Pipes-and-Filters)
- Repositório
- Cliente-Servidor
- MVC (Model-View-Controller)
- Orientada a Serviços (SOA)
- Microsserviços
- Orientada a Eventos
- CQRS (Command Query Responsibility Segregation)
- Nuvem

# Design de Software
- **Acoplamento & Coesão**
   - Acoplamento: de Conteúdo, de Controle, de Comunicação, de Dados, Estrutural, Externo
   - Coesão: Comunicacional, Funcional, Procedural, Temporal
- **PRINCÍPIOS**
   - **DRY** (Don't Repeat Yourself)
   - **KISS** (Keep It Simple, Stupid)
   - **YAGNI** (You Ain't Gonna Need It)
   - **SOLID**
     - Single Responsability  
     - Open/Closed  
     - Liskov Substitution  
     - Interface Segregation  
     - Dependency Invertion  

- **PADRÕES GOF**

| Padrões criacionais | Padrões estruturais | Padrões comportamentais
| --- | --- | --- |
| **Abstract Factory**<br>*Criação de famílias de objetos relacionados* | **Adapter**<br>*Interfaces incompatíveis* | **Chain of Responsability**<br>*Passa uma solicitação ao longo da cadeia de objetos até que um a trate* |
| **Factory Method**<br>*Permite as subclasses decidirem qual classe instanciar* | **Bridge**<br>*Separa uma abstração da sua implementação, podendo as duas variar independentemente* | **Command**<br>*Encapsula operações como objetos* |
| **Builder**<br>*Separa a construção de um objeto complexo de sua representação* | **Composite**<br>*Compõe objetos em estruturas de árvore para representarem hierarquias partes-todo* | **Interpreter**<br>*Define uma gramática para uma linguagem e um interpretador para suas sentenças* |
| **Prototype**<br>*Criação de objetos a partir da cópia de outro existente (clone)* | **Decorator**<br>*Atribui responsabilidades adicionais dinamicamente; extensão de funcionalidades* | **Iterator**<br>*Percorre sequencialmente uma coleção de objetos* |
| **Singleton**<br>*Premite apenas uma instância da classe e ponto de acesso global* | **Facade**<br>*Fornece uma interface mais simplificada para um conjunto de classes complexas* | **Mediator**<br>*Gerencia e facilita a comunicação entre objetos* |
| | **Flyweight**<br>*Compartilha partes comuns de estado entre múltiplos objetos, economizando RAM* | **Memento**<br>*Salva e restaura o estado anterior de um objeto* | 
| | **Proxy**<br>*Controla o acesso a um objeto* | **Observer**<br>Quando há mudança de estado, notifica e atualiza os objetos | 
| | | **State**<br>*Permite que um objeto altere seu comportamento quando seu estado interno muda* | 
| | | **Strategy**<br>*Define uma família de algoritmos em classes separadas, e seus objetos intercambiáveis* | 
| | | **Template Method**<br>*Subclasses decidem qual algoritmo implementar* | 
| | | **Visitor**<br>*Separa operações da estrutura de objetos sobre os quais opera* | 

- **PADRÕES GRASP**
   - **Creator**: define o responsável pela criação dos objetos
   - **Controller**: define quem lida com eventos e controla o fluxo de tarefas
   - **Low Coupling**: define que a dependência entre as classes devem ser a mínima possível
   - **High Cohesion**: define que uma classe deve possuir uma, e somente uma, responsabilidade
   - **Information Expert**: atribui responsabilidade à classe que possui as informações
   - **Indirection**: define um objeto intermediário como mediador entre outros componentes
   - **Polymorphism**: utiliza polimorfismo para permitir que objetos possam variar conforme necessário
   - **Pure Fabrication**: cria classes não diretamente ligadas ao domínio
   - **Protected Variations**: protege o sistema de mudanças em elementos variáveis

- **CORE J2EE PATTERNS**

| Camada de Apresentação | Camada de Negócio | Camada de Integração |
| --- | --- | --- |
| Intercepting Filter<br>Front Controller<br>Application Controller<br>View Helper<br>Composite View<br>Dispatcher View<br>Service to Worker<br>Context Object <br> <br> | Business Delegate<br>Service Locator<br>Session Facade<br>Application Service<br>Business Object<br>Composite Entity<br>Transfer Object (DTO)<br>Transfer Object Assembler<br>Value List Handler | Data Access Object (DAO)<br>Service Activator<br>Domain Store<br>Web Service Broker<br> <br> <br> <br> <br> <br> |

- **PADRÃO CIRCUIT BREAKER**
   - *Closed*
   - *Open*
   - *Half-Open*

- **PADRÕES RELACIONADOS A BANCOS DE DADOS**

| Padrões de Mapeamento de Objetos | Padrões de Coordenação e Transação | Padrões de Camada de Abstração |
| --- | --- | --- |
| Active Record<br>Data Mapper<br>Row Data Gateway<br>Table Data Gateway| Unit of Work<br> Identity Map<br> Lazy Load | Repository<br>Service Layer |

# Engenharia de Software
### Metodologias de Desenvolvimento
- **LEAN**

| Objetivo/Foco | Conceitos chave | Princípios | Desperdícios |
| --- | --- | --- | --- |
| Maximizar o valor<br>Minimizar o desperdício | Kaisen<br>Just-in-Time (JIT)<br>Jidoka<br>Poka-Yoke | 1 - Valor<br>2 - Fluxo de Valor<br>3 - Fluxo Contínuo<br>4 - Produção Puxada<br>5 - Perfeição | Trabalho parcialmente feito<br>Processamento extra<br>Troca de contexto<br>Espera<br>Movimentação<br>Defeitos<br>Entrega abaixo da capacidade |

- **KANBAN**

![Kanban](/marcelo-d3v/documentation/blob/main/imgs/Kanban.png)

- **XP**
- **SCRUM**
   - Pilares empíricos
      - Transparência → Inspeção → Adaptação
   - Valores
      - Compromisso, Foco, Abertura, Respeito, Coragem

| SCRUM TEAM (10 pessoas) | EVENTOS | ARTEFATOS |
| --- | --- | --- |
| - Product Owner (PO)<br>- Scrum Master<br>- Developers | - Sprint (1 mês)<br>- Sprint Planning (8 horas)<br>- Daily Scrum (15 minutos)<br>- Sprint Review (4 horas)<br>- Sptrint Retrospective (3 horas) | - Product Backlog → Product Goal<br>- Sprint Backlog → Sprint Goal<br>- Increment → Definition of Done |

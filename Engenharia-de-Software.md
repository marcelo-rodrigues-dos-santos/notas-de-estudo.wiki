## Processo Unificado (RUP)
## Engenharia de Requisitos
- **Requisitos funcionais**
- **Requisitos não funcionais**
## Modelagem de Software
- **UML**
## Projeto de Software
- **Arquitetura de Software**
   - Monolítica
   - Camadas (*Layers*)
   - Hexágono
   - Dutos e Filtros (*Pipes-and-Filters*)
   - Repositório
   - Cliente-Servidor
   - MVC (*Model-View-Controller*)
   - Orientada a Serviços (SOA)
   - Microsserviços
   - Orientada a Eventos
   - CQRS (*Command Query Responsibility Segregation*)
   - Nuvem (*Cloud*)
- **Design de Software**
   - **Acoplamento & Coesão**
      - Acoplamento: de Conteúdo, de Controle, de Comunicação, de Dados, Estrutural, Externo
      - Coesão: Comunicacional, Funcional, Procedural, Temporal
   - **PRINCÍPIOS**
      - **DRY** (Don't Repeat Yourself)
      - **KISS** (Keep It Simple, Stupid)
      - **YAGNI** (You Ain't Gonna Need It)
      - **SOLID**
         - Single Responsibility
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
- **PADRÃO CIRCUIT BREAKER**
   - *Closed*
   - *Open*
   - *Half-Open*
- **PADRÕES CORPORATIVOS**

| Categoria                   | Design Pattern                 | Descrição resumida                                     |
|-----------------------------|--------------------------------|--------------------------------------------------------|
| Arquitetural                | MVC                            | Separa aplicação em Model, View e Controller           |
| Apresentação (Web Tier)     | Front Controller               | Centraliza requisições em um único controller          |
| Apresentação (Web Tier)     | View Helper                    | Auxilia a View com lógica de apresentação              |
| Apresentação (Web Tier)     | Composite View                 | Monta páginas com componentes reutilizáveis            |
| Apresentação (Web Tier)     | Dispatcher View                | View processa a requisição após encaminhamento         |
| Apresentação (Web Tier)     | Intercepting Filter            | Filtra requisições/respostas (ex: autenticação, log)   |
| Apresentação (Web Tier)     | Service to Worker              | Controller processa e encaminha para View              |
| Apresentação (Web Tier)     | Application Controller         | Encapsula informações compartilhadas em um objeto único|
| Apresentação (Web Tier)     | Context Object                 | Centraliza a lógica de controle em um único componente |
| Negócio (Business Tier)     | Business Delegate              | Abstrai acesso à lógica de negócio                     |
| Negócio (Business Tier)     | Session Facade                 | Interface simplificada para EJBs                       |
| Negócio (Business Tier)     | Application Service            | Centraliza casos de uso da aplicação                   |
| Negócio (Business Tier)     | Data Transfer Object (DTO)     | Transporta dados entre camadas                         |
| Negócio (Business Tier)     | Transfer Object Assembler      | Monta DTOs a partir de múltiplas fontes                |
| Negócio (Business Tier)     | Service Locator                | Localiza serviços via JNDI                             |
| Negócio (Business Tier)     | Business Object                | Localiza serviços via JNDI                             |
| Negócio (Business Tier)     | Composite Entity               | Localiza serviços via JNDI                             |
| Negócio (Business Tier)     | Value List Handler             | Localiza serviços via JNDI                             |
| Persistência/Integração     | Data Access Object (DAO)       | Abstrai acesso a dados (JDBC/JPA)                      |
| Persistência/Integração     | Service Activator              | Invocação de serviços de forma assíncrona e síncrona   |
| Persistência/Integração     | Domain Store                   | Armazenamento e recuperação de objetos de domínio      |
| Persistência/Integração     | Web Service Broker             | Expor/intermediar serviços com XML e protocolos web    |
| Persistência                | Repository                     | Variante moderna do DAO                                |
| Persistência                | Unit of Work                   | Controla transações e mudanças                         |
| Persistência                | Identity Map                   | Garante uma única instância por entidade               |
| Persistência                | Lazy Loading                   | Carregamento sob demanda                               |
| Plataforma / Infraestrutura | Dependency Injection (DI)      | Injeta dependências automaticamente                    |
| Plataforma / Infraestrutura | Inversion of Control (IoC)     | Container gerencia ciclo de vida dos objetos           |
| Plataforma / Infraestrutura | Container-Managed Transactions | Container gerencia transações automaticamente          |

## Implementação de Software
## Teste de Software
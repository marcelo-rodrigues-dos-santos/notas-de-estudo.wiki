
| **Modelos de Processo** | **Atividades (Pressman)** | **Atividades (Sommerville)** | **SDLC (NBR ISO/IEC 12207)** |
| --- | --- | --- | --- |
|✓ Cascata<br>✓ Incremental<br>✓ Orientado a Reuso<br>✓ Espiral<br><br>| ✓ Comunicação <br>✓ Planejamento <br>✓ Modelagem <br>✓ Construção <br>✓ Entrega |✓ Especificação<br>✓ Desenvolvimento<br>✓ Validação<br>✓ Evolução<br><br>|✓ Aquisição <br>✓ Fornecimento <br>✓ Desenvolvimento <br>✓ Operação <br>✓ Manutenção |

**IBM Rational Unified Process (RUP)**

![RUP](/marcelo-d3v/documentation/blob/main/imgs/RUP.png)

## ■ Engenharia de Requisitos
- **Elicitação**
   - Entrevistas, Etnografia, Questionários, Workshops, Prototipagem, JAD, JORD
- **Análise e negociação**
   - Classificação
      - **Requisitos de usuário** (alto nível)
      - **Requisitos de sistema** (baixo nível)
      - **Requisitos funcionais**
      - **Requisitos não funcionais** (Desempenho, Segurança, Usabilidade, Escalabilidade)
   - Técnicas
      - FURPS – Funcionalidade, Usabilidade, Confiabilidade, Desempenho e Suporte
- **Especificação**
   - Estudo de viabilidade: Técnica, Econômica, Operacional
   - Documento formal (SRS)
- **Validação**
   - Técnicas: revisões de requisitos, prototipação, geração de casos de teste
   - Verificação, validação, consistência, completude, realismo, testabilidade
- **Gerenciamento**
   - Rastreabilidade
   - Atvidades de gerenciamento de mudanças
      - Análise do Problema e Especificação das Mudanças
      - Análise e Custo das Mudanças Propostas
      - Implementação das Mudanças

![Requisitos Não Funcionais](/marcelo-d3v/documentation/blob/main/imgs/rnf.jpg)

![Métricas de Requisitos Não Funcionais](/marcelo-d3v/documentation/blob/main/imgs/metricas_requisitos_nao_funcionais.png)

## ■ Modelagem de Software 
- **Modelos contextuais**
- **Modelos de interação**
- **Modelos estruturais**
- **Modelos comportamentais**
- **Modelagem Orientada a Dados**
- **Modelagem Orientada a Eventos**
- **Modelagem Orientada a Objetos**
<br>
✓ <b>Model-Driven Engineering</b> (MDE): Código gerado automaticamente a partir de modelos

### UML

![UML](/marcelo-d3v/documentation/blob/main/imgs/UML.png)
- **Classes** (estrutura estática de classes, atributos, métodos e relacionamentos)
   - *Associação* e *Generalização* são relacionamentos fundamentais
   - *Agregação* e *Composição* são especializações formais da associação
- **Objetos** = instâncias das classes em um momento específico
- **Pacotes** = módulos do sistema, estrutura de pacotes e dependências entre eles
- **Componentes** = organização e dependências entre componentes de software
- **Estrutura Composta** = decompõe a estrutura interna de uma classe ou componente
- **Implantação** = hardware e como o software é distribuído neles
- **Perfil** = estender o metamodelo da UML para domínios específicos (estereótipos, tagged values, constraints)
- **Casos de Uso** = funcionalidades (requisitos) sob a ótica do usuário
- **Sequência** = interação entre objetos ao longo do tempo
- **Atividades** = fluxo de atividades, sequência de ações e decisões
- **Máquina de Estados** = transições de um objeto entre diferentes estados em resposta a eventos
- **Comunicação** = organização estrutural dos objetos que trocam mensagens
- **Visão Geral de Interação** = mistura de diagrama de atividades com sequência
- **Tempo** = foco em restrições de tempo e mudanças de estado

## ■ Projeto de Software

### **Arquitetura de Software**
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
### **Design de Software**
   - **Acoplamento x Coesão**
      - Acoplamento: de Conteúdo, de Controle, de Comunicação, de Dados, Estrutural, Externo
      - Coesão: Comunicacional, Funcional, Procedural, Temporal
   - **Princípios**
      - **SOLID** (Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Invertion)
      - **KISS** (Keep It Simple, Stupid)
      - **DRY** (Don't Repeat Yourself)
      - **YAGNI** (You Ain't Gonna Need It)
      - **LoD** (Law of Demeter)
      - **SoC** (Separation of Concerns) 
      - **COI** (Composition Over Inheritance)

### Padrões de Projeto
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

### CK Metrics
- **WMC** (*Weighted Methods per Class*)
- **DIT** (*Depth of Inheritance Tree*)
- **NOC** (*Number of Children*)
- **CBO** (*Coupling Between Object Classes*)
- **RFC** (*Response For a Class*)
- **LCOM** (*Lack of Cohesion in Methods*)

## ■ Implementação de Software

## ■ Testes de Software
- **Teste de Caixa Preta**: o testador não vê o código; foca apenas nas entradas e saídas (funcionalidade)
   - **Particionamento Básico**: divide o domínio de entrada em classes de dados a partir das quais podem ser criados casos de teste
   - **Análise de Valor Limite**: a BVA conduz à seleção de casos de teste nas “bordas” da classe
- **Teste de Caixa Branca**: o testador tem acesso ao código fonte; foca na lógica interna, caminhos, condições e fluxos de dados
   - **Teste de Fluxo de Dados**: seleciona caminhos de teste de um programa de acordo com a localização de definições e usos de variáveis no programa
   - **Teste de Condição**: método de projeto de caso de teste que exercita as condições lógicas contidas em um módulo de programa
   - **Teste de Caminho Básico**: utiliza a métrica da complexidade ciclomática V(G)=E−N+2P
- **Teste de Caixa Cinza**: modelo híbrido
- **Testes Unitários**:  validar individualmente cada função ou classe para garantir que elas funcionem conforme esperado
- **Testes de Integração**: verificar se diferentes módulos ou componentes do sistema funcionam bem juntos
   - Integração Ascendente (*Bottom-Up*)
   - Integração Descendente (*top-down*)
      - Primeiro-em-profundidade (*Depth-first*)
      - Primeiro-em-largura (*Breadth-first*)
   - **Teste de Fumaça**
   - **Teste de Regressão**: **reexecução** do mesmo subconjunto de testes que já foram executados, para assegurar que as alterações não tenham propagado efeitos colaterais indesejados
- **Testes de Validação**: assegurar que o software atende aos requisitos e expectativas do cliente ou usuário final
   - Testes Alfa
   - Testes Beta
- **Teste de Sistema**: simular a produção para verificar a funcionalidade completa e o desempenho do software (funcionamento, segurança, usabilidade)
- **Teste de Aceitação**: validar se o software está pronto para ser lançado e utilizado no ambiente real
- **Fuzzing Test**: é um recurso automatizado que insere dados de aleatórios e inválidos na aplicação para aferir tanto vulnerabilidades quanto outros tipos de falhas no sistema
- **Testes de Desempenho**
   - **Teste de Carga**: avalia o desempenho sob condições específicas de **carga**
   - **Teste de Estresse**: mede a capacidade em **condições extremas**, além da carga esperada, até o ponto de falha
   - **Teste de Capacidade**: determina o **número máximo de usuários ou transações** que o sistema consegue suportar
   - **Teste de Escalabilidade**: avalia se o software mantém desempenho ao **aumentar gradualmente carga e recursos**
   - **Teste de Estabilidade/Resistência**: o sistema é submetido a uma carga significativa por um longo período de tempo
   - **Teste de Recuperação**: força o software a falhar e verificar se a sua recuperação ocorre adequadamente
   - **Teste de Volume**: verifica a performance do software ao processar **grandes volumes de dados**
   - **Teste de Confiabilidade**: foca em garantir que o sistema não apresente falhas ou erros lógicos durante o **uso contínuo**
   - **Teste de Disponibilidade**: mede o tempo em que o sistema fica operacional em relação ao tempo total esperado
   - **Teste de Configuração**: altera o hardware ou software para ver qual **configuração** oferece o melhor desempenho

### JUnit e Mockito
- **JUnit 5**: JUnit Platform + JUnit Jupiter API + JUnit Vintage
```
Dependências:

<dependencies>
    <dependency>                                     <!-- JUnit -->
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>${junit.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>                                     <!-- Mockito -->
        <groupId>org.mockito</groupId>
        <artifactId>mockito-junit-jupiter</artifactId>
        <configuration>                              <!-- Java -->
            <source>${java.version}</source>
            <target>${java.version}</target>
        </configuration>
        <version>${mockito.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>                                     <!-- Hamcrest -->
        <groupId>org.hamcrest</groupId>
        <artifactId>hamcrest</artifactId>
        <version>${hamcrest.version}</version>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>${maven.compliler.plugin.version}</version>
        </plugin>
    </plugins>
</build>
```
```
---------
| JUnit |
---------

Importações:                 import static org.junit.jupiter.api.Assertions.*
                             import static org.junit.jupiter.api.Test
Nomenclatura de testes:      test[nomeSistemaTestado]_[Condição ou Estado]_[Resultado Esperado]

-------------
| Anotações |
-------------

@Test                → Marca um método como caso de teste
@BeforeEach          → Executa antes de cada teste, geralmente para inicializar variáveis
@AfterEach           → Executa após cada teste, útil para liberar recursos
@BeforeAll           → Executa uma vez antes de todos os testes da classe (método estático)
@AfterAll            → Executa uma vez após todos os testes da classe (método estático)
@Disable             → Desabilita um teste temporariamente
@DisplayName         → Dá um nome legível ao teste, útil em relatórios
@ParameterizedTest   → Indica que um método é um teste parametrizado (argumentos vindos de fonte de dados externa)
@ValueSource         → Fornece uma lista de valores para um teste parametrizado
@CsvSource           → Fornece uma lista de valores em um formato CSV para um teste parametrizado
@RepeatedTest        → Indica que um método deve ser repetido um número específico de vezes
@Timeout             → Define um limite de tempo para a execução de um teste
@TestFactory         → Indica que um método é uma fábrica de testes, gerando os testes em runtime
@Tag                 → Classifica testes em grupos (ex.: rápido, lento)
@Nested              → Permite organizar testes em classes internas
@EnabledOnOs         → Executa ou ignora testes dependendo do sistema operacional
@EnabledOnJre        → Controla execução conforme a versão da JRE
@EnabledIfSystemProperty       → Condiciona execução com base em propriedades do sistema
@EnabledIfEnvironmentVariable  → Condiciona execução conforme variáveis de ambiente
@EnabledIf           → Permite habilitar testes com base em uma expressão dinâmica (SpEL ou script)
@ExtendWith          → Permite integrar extensões, como o Mockito
---------------------
| Classe Assertions |
---------------------

assertEquals(expected, actua)                  → Verifica se dois valores são iguais
assertNotEquals(unexpected, actual)            → Verifica se dois valores são diferentes
assertTrue(condition)                          → Verifica se a condição é verdadeira
assertFalse(condition)                         → Verifica se a condição é falsa
assertNull(actual)                             → Verifica se o objeto é nulo
assertNotNull(actual)                          → Verifica se o objeto não é nulo
assertSame(expected, actual)                   → Verifica se duas referências apontam para o mesmo objeto
assertNotSame(unexpected, actual)              → Verifica se duas referências não são o mesmo objeto
assertThrows(expectedException, executable)    → Verifica se uma exceção é lançada
assertAll(...)                                 → Agrupa várias asserções e executa todas, mesmo que algumas falhem

Pular os testes:             $ mvn package -Dmaven.test.skip=true
```
```
-----------
| Mockito |
-----------

Stub        → configuração de retorno pré-definido para métodos do mock
Mock         → objeto falso que simula dependências reais
Spy           → objeto que envolve uma instância real, permitindo monitorar chamadas e sobrescrever comportamentos
Verify         → usado para confirmar se métodos foram chamados, quantas vezes e com quais parâmetros
ArgumentCaptor  → captura argumentos passados para métodos de mocks, útil para validar valores

-------------
| Anotações |
-------------

@Mock         → Cria um objeto mock automaticamente
@InjectMocks  → Cria a instância da classe sob teste e injeta os mocks nas dependências
@Spy          → Cria um spy de uma instância real
@Captor       → Cria um capturador de argumentos
@ExtendWith() → Integra Mockito com JUnit

------------------
| Classe Mockito |
------------------

mock(Class.class)                   → cria um mock manualmente
when(...).thenReturn(...)           → define comportamento de métodos
verify(mock).metodo(...)            → verifica se o método foi chamado
doReturn(...).when(spy).metodo(...) → sobrescreve comportamento em spies
any() / eq()                        → matchers para parâmetros
times(n)                            → verifica número de chamadas
never()                             → garante que método não foi chamado
```
```
------------
| Hamcrest |
------------

is(value)                          → verifica igualdade
equalTo(value)                     → igual ao esperado
not(value)                         → negação
nullValue() / notNullValue()       → nulo ou não nulo
greaterThan(x), lessThan(x)        → comparações numéricas
hasItem(x), hasItems(x,y)          → verifica se lista contém elementos
containsString("abc")              → verifica substring em texto
startsWith("abc"), endsWith("xyz") → início/fim de string
```

## ★ Metodologias Ágeis
- Princípios gerais
   - "*Indivíduos e interações mais que processos e ferramentas*"
   - "*Software em funcionamento mais que documentação abrangente*"
   - "*Colaboração com o cliente mais que negociação de contratos*"
   - "*Responder a mudanças mais que seguir um plano*" 

- **LEAN**

| Objetivo/Foco | Conceitos chave | Princípios | Desperdícios |
| --- | --- | --- | --- |
| ➔ Maximizar o valor<br>➔ Minimizar o desperdício | ✓ Kaisen<br>✓ Just-in-Time (JIT)<br>✓ Jidoka<br>✓ Poka-Yoke | • Valor<br>• Fluxo de Valor<br>• Fluxo Contínuo<br>• Produção Puxada<br>• Perfeição | ▪ Trabalho parcialmente feito<br>▪ Processamento extra<br>▪ Troca de contexto<br>▪ Espera<br>▪ Movimentação<br>▪ Defeitos<br>▪ Entrega abaixo da capacidade |

- **KANBAN**

![Kanban](/marcelo-d3v/documentation/blob/main/imgs/Kanban.png)

- **XP**
   - **Ciclo de um *release***
      - Selecionar histórias de usuário
      - Dividir histórias em tarefas
      - Planejar release
      - Desenvolver/integrar/testar
      - Liberar software
      - Avaliar sistema
   - **Práticas**
      - Cliente no local
      - Integração contínua
      - Pequenos releases
      - Planejamento incremental
      - Programação em pares
      - Propriedade coletiva
      - Projeto simples
      - Refatoração
      - Ritmo sustentável
      - TDD

- **SCRUM**
   - **Pilares empíricos**
      - Transparência → Inspeção → Adaptação
   - **Valores**
      - | Compromisso | Foco | Abertura | Respeito | Coragem |

| SCRUM TEAM (10 pessoas) | EVENTOS | ARTEFATOS |
| --- | --- | --- |
| - Product Owner (PO)<br>- Scrum Master<br>- Developers<br><br><br> | - Sprint (1 mês)<br>- Sprint Planning (8 horas)<br>- Daily Scrum (15 minutos)<br>- Sprint Review (4 horas)<br>- Sptrint Retrospective (3 horas)<br> | - Product Backlog → Product Goal<br>- Sprint Backlog → Sprint Goal<br>- Increment → Definition of Done<br><br><br> |

## ★ SQA
- Métricas **estáticas** de qualidade
   - Tamanho do código
   - Complexidade ciclomática
      - V(G)=E−N+2P
   - Número de funções
     - fan-in/fan-out
   - Profundidade de condicionais
- Métricas **dinâmicas** de qualidade
   - Número de relatórios de bugs
   - Tempo de inicialização
   - Tempo de resposta
   - Uso de memória
   - Velocidade
- **SLI** (Indicador de Nível de Serviço)
   - **MTTF** (*Mean Time to Failure*): tempo médio até a primeira falha de um sistema ou componente
   - **MTBF** (*Mean Time Between Falire*): tempo médio entre falhas sucessivas
   - **MTTR** (*Mean Time To Repare*):  tempo médio para reparar
   - **Uptime** (Disponibilidade): tempo em que o sistema está disponível para o usuário
   - **Response Time** (Latência): tempo necessário para o servidor responder a uma solicitação
   - **Error Rate** (Taxa de Erro): proporção de requisições que resultam em falhas ou erros
   - **Success Rate** (Taxa de Sucesso): porcentagem de requisições bem sucedidas
   - **Throughput** (Carga de trabalho): quantidade de trabalho ou número de operações executadas por unidade de tempo
   - **Recovery Time** (Tempo de recuperação): tempo necessário para restaurar o serviço após uma falha
- Atividades de **SQA** (*Software Quality Assurance*)
   - (1) aplicação de métodos técnicos
   - (2) realização de revisões técnicas formais
   - (3) atividades de testes de software
   - (4) aplicação de padrões e procedimentos
   - (5) controle de mudanças
   - (6) medição
   - (7) anotação e manutenção de registros
- **ISO/IEC 9126**
   - Norma ISO para qualidade de produto de software. Ela define um conjunto de **parâmetros** com o objetivo de padronizar a avaliação da qualidade de software
     -  **Funcionalidade**: funções para satisfazer necessidades explícitas e implícitas
     -  **Confiabilidade**: capacidade do software de manter o seu nível de desempenho dentro de condições estabelecidas por um dado período de tempo
     -  **Usabilidade**: facilidade de uso e de aprendizagem
     -  **Eficiência**: relação entre os resultados obtidos e os recursos empregados
     -  **Manutenibilidade**: facilidade para fazer alterações
     -  **Portabilidade**: facilidade de ser portado para outro ambiente

## ★ Secure SDLC
- **Programação Segura**: Conjunto de práticas e técnicas usadas durante a codificação para prevenir que o software introduza vulnerabilidades conhecidas
- **Práticas de programação segura**
   - Princípios chave:
     - **Princípio do privilégio mínimo**: permissões necessárias apenas para realizar suas funções
     - **Defesa em profundidade**: utilizar múltiplas camadas de segurança
     - **Fail Securely (Falha segura)**: em caso de erro ou falha, o sistema deve entrar em um estado mais restritivo e seguro

- **Revisão de Código** (*Code Review*): Processo essencial onde desenvolvedores examinam o código de seus pares para identificar bugs, falhas lógicas e, crucialmente, vulnerabilidades de segurança antes que o código seja mesclado ao branch principal (branch principal)

- **Controles e Testes de Segurança para Aplicações Web**
   - **SAST** (*Static Application Security Testing*): análise **estática** (código-fonte)
   - **DAST** (*Dynamic Application Security Testing*): análise **dinâmica** (aplicação em execução)
   - **IAST** (*Interactive Application Security Testing*): combina SAST e DAST
   - **Pen Test** (Teste de Penetração): análise manual e exploratória

- **Controles e Testes de Segurança para Web Services**
   - **Autenticação e Autorização**: implementar o padrão **OAuth 2.0** e protocolos como **OIDC** (*OpenID Connect*)
   - **Rate Limiting** (Limite de Requisições): Prevenir abusos e ataques de Denial of Service (DoS) limitando o número de requisições que um cliente pode fazer em um período
   - **Validação de Schema**: garantir que as cargas de dados (JSON/XML) que entram e saem da API sigam exatamente o esquema de dados esperado, prevenindo injeções
   - **Testes Específicos**: aplicação de DAST e SAST focado nos *endpoints* da API

- **Melhores práticas de codificação segura OWASP**
   - **OWASP Top 10**: É um **guia de referência** que lista as **10 vulnerabilidades** de segurança mais críticas para aplicações web
   - **OWASP SAMM** (*Software Assurance Maturity Model*): Fornece um framework para as organizações avaliarem a **maturidade** de seu processo de desenvolvimento seguro e estabelecerem um roteiro de melhoria contínua

- **Secure SDLC** e **Threat Modeling**
   - **Princípio**: *shift left*
   - **Threat Modeling**: técnica estruturada para identificar, comunicar e mitigar ameaças de segurança e vulnerabilidades em um sistema antes que o código seja escrito
     - **Framework STRIDE**
   - **Requisitos/design**: *Threat Modeling* e Definição de Requisitos de Segurança
   - **Implementação**: Revisão de Código e SAST
   - **Teste**: DAST, IAST e Teste de Penetração
   - **Implantação**: Análise de Configuração de Infraestrutura e Monitoramento
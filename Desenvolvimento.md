# Metodologias de Desenvolvimento
- **LEAN**

| Objetivo/Foco | Conceitos chave | Princípios | Desperdícios |
| --- | --- | --- | --- |
| ➔ Maximizar o valor<br>➔ Minimizar o desperdício | ✓ Kaisen<br>✓ Just-in-Time (JIT)<br>✓ Jidoka<br>✓ Poka-Yoke | • Valor<br>• Fluxo de Valor<br>• Fluxo Contínuo<br>• Produção Puxada<br>• Perfeição | ▪ Trabalho parcialmente feito<br>▪ Processamento extra<br>▪ Troca de contexto<br>▪ Espera<br>▪ Movimentação<br>▪ Defeitos<br>▪ Entrega abaixo da capacidade |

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
| - Product Owner (PO)<br>- Scrum Master<br>- Developers<br><br><br> | - Sprint (1 mês)<br>- Sprint Planning (8 horas)<br>- Daily Scrum (15 minutos)<br>- Sprint Review (4 horas)<br>- Sptrint Retrospective (3 horas)<br> | - Product Backlog → Product Goal<br>- Sprint Backlog → Sprint Goal<br>- Increment → Definition of Done<br><br><br> |

# Teste de Software
- **Testes unitários**:  validar individualmente cada função ou classe para garantir que elas funcionem conforme esperado
- **Teste de integração**: verificar se diferentes módulos ou componentes do sistema funcionam bem juntos
- **Teste de validação**: assegurar que o software atende aos requisitos e expectativas do cliente ou usuário final
- **Teste de sistema**: simular a produção para verificar a funcionalidade completa e o desempenho do software (funcionamento, segurança, usabilidade)
- **Teste de aceitação**: validar se o software está pronto para ser lançado e utilizado no ambiente real
- **Teste de Carga**: Avalia o desempenho do software sob condições específicas de **carga**, como usuários simultâneos
- **Teste de Estresse**: Mede a capacidade do software em **condições extremas**, além da carga esperada, até o ponto de falha
- **Teste de Volume**: Verifica a performance do software ao processar **grandes volumes de dados**
- **Teste de Escalabilidade**: Avalia se o software mantém desempenho ao **aumentar gradualmente carga e recursos**
- **Teste de Confiabilidade**: Mede a estabilidade do software em **uso contínuo** por um longo período
- **Teste de Pico**: Analisa a resposta do sistema a **picos súbitos de carga** ou acesso
- **Teste de Capacidade**: Determina o **número máximo de usuários ou transações** que o sistema consegue suportar
- **Teste de Regressão**: **reexecução** do mesmo subconjunto de testes que já foram executados, para assegurar que as alterações não tenham propagado efeitos colaterais indesejado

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
@CsvSource           → Fornece uma lista de valores separados por vírgula em um formato CSV para um teste parametrizado
@RepeatedTest        → Indica que um método deve ser repetido um número específico de vezes
@Timeout             → Define um limite de tempo para a execução de um teste
@TestFactory         → Indica que um método é uma fábrica de testes, que gera dinamicamente os testes em tempo de execução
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

Mock        → objeto falso que simula dependências reais
Stub         → configuração de retorno pré-definido para métodos do mock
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

# Qualidade de Software
- Métricas **estáticas** de qualidade
   - Tamanho do código
   - Complexidade ciclomática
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

# Segurança no Desenvolvimento (*Secure SLDC*)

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

- **Secure SLDC** e **Threat Modeling**
   - **Princípio**: *shift left*
   - **Threat Modeling**: técnica estruturada para identificar, comunicar e mitigar ameaças de segurança e vulnerabilidades em um sistema antes que o código seja escrito
     - **Framework STRIDE**
   - **Requisitos/design**: *Threat Modeling* e Definição de Requisitos de Segurança
   - **Implementação**: Revisão de Código e SAST
   - **Teste**: DAST, IAST e Teste de Penetração
   - **Implantação**: Análise de Configuração de Infraestrutura e Monitoramento

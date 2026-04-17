# 3.1 Fundamentos de Banco de Dados
## ● &nbsp; Modelos de Dados
- **Modelo Hierárquico**
   - Dados são armazenados em **registros**
      - **Registro Proprietário**: é o registro pai
      - **Registro Membro**: são os registros filhos
   - Cada registro é formado por **campos**
   - Os registros são conectados por ligações
   - Um registro-pai pode ter vários filhos, mas cada registro-filho só pode ter um pai
   - Permite representar relacionamentos do tipo 1:1 e 1:N, mas não consegue representar relacionamentos N:M
- **Modelo Em Rede (Modelo CODASYL)**
   - Mesma ideia do modelo hierárquico, só que elimina o conceito de hierarquia
   - Um registro-pai pode ter vários filhos e um registro-filho pode ter mais de um pai
   - Permite representar relacionamentos N:M

**Linguagem de Definição de Dados - DDL**
```
CREATE RECORD      → define um tipo de registro com seus campos
CREATE SET         → define um conjunto (relacionamento) entre registros
ALTER RECORD/SET   → modifica definições
DROP RECORD/SET    → remove tipos de registros ou conjuntos
```
**Linguagem de Manipulação de Dados - DML**
```
FIND               → localiza uma ocorrência de registro
GET                → recupera o registro atual
INSERT             → insere um novo registro em um conjunto
DELETE             → remove um registro de um conjunto
MODIFY             → altera campos de um registro
CONNECT            → conecta um registro membro a um conjunto
DISCONNECT         → desconecta um registro membro de um conjunto
NAVIGATE           → comandos para percorrer conjuntos (ex.: FIND OWNER, FIND NEXT, FIND PRIOR)
```
- **Modelo Orientado a Objetos (ODMS)**
   - **OQL** (*Object Query Language*)
   - Um objeto é composto por **5 aspectos**
      - Identificador (*Object Identifier - OID*)
         - Gerado pelo sistema
         - **Swizzling** = troca do OID por um endereço na memória principal e viceversa
      - Nome
      - Tempo de vida
         - Persistente
         - Transiente
      - Estrutura
      - Criação
   - **Mecanismos de Persistência**
      - Nomeação (*Naming*)
      - Alcançabilidade (*Reachability*)

## ● &nbsp; Normalização
## ● &nbsp; Transações
## ● &nbsp; Otimização

# 3.2 SQL e Programação
## ● &nbsp; SQL
```
-------                                           -----------                        -------
| DCL |                                           | DTL/TCL |                        | DDL |
-------                                           -----------                        -------
GRANT <permissão> ON <tabela> TO <usuario>;       WITH GRANT OPTION;                 CREATE TABLE tabela (
REVOKE <permissão> ON <tabela> FROM <usuário>;    COMMIT;                               coluna1 tipo1,
DENY <permissão> ON <tabela> TO <usuario>;        ROLLBACK;                             coluna2 tipo2,
                                                  SAVEPOINT <nome_ponto>;               coluna3 tipo3
                                                  RELEASE SAVEPOINT <nome_ponto>;    );
                                                                                     ALTER TABLE
                                                                                     DROP TABLE <tabela>
-------                                           -------
| DML |                                           | DQL |
------                                            -------
INSERT INTO tabela (coluna1, coluna2...)          SELECT <colunas>
VALUES (valor1, valor2...);                       FROM <tabela>
                                                  WHERE <condição>
UPDATE tabela
SET coluna = valor
WHERE condição;

DELETE FROM tabela
WHERE condição;
```
Lista de privilégios aplicáveis:<br>
SELECT, INSERT, UPDATE, DELETE, REFERENCES, USAGE, TRIGGER, EXECUTE


Níveis de isolamento:<br>
-> READ UNCOMMITED (leitura não confirmada): pode gerar leitura suja<br>
-> READ COMMITED (leitura confirmada): não possibilita leitura repetível<br>
-> REPEATABLE READ (leitura repetível): pode gerar leitura fantasma<br>
-> SERIALIZABLE (serializable): maior seguranla, menor velocidade<br>

## ● &nbsp; PL/SQL
- **SQLPlus**: ferramenta de linha de comando fornecida pela Oracle para interagir com bancos de dados Oracle
- **Comentários**
```
-- Comentário
```
- **Estrutura básica**
```
DECLARE                              → Declaração de variáveis, constantes, cursores
BEGIN                                → Parte executável (comandos SQL e PL/SQL)
EXCEPTION                            → Tratamento de erros e exceções
END;                                 → Finalização do bloco
```
- **Atribuição e variáveis**
```
:=                                   → Operador de atribuição
CONSTANT                             → Declara constantes
TYPE/SUBTYPE nome IS tipo();         → Declara tipos e subtipos de dados personalizados
```
- **Controle de fluxo**
```
IF ... THEN ... ELSE ... END IF;     → Estruturas condicionais
CASE ... WHEN ... THEN ... END CASE; → Alternativa ao IF
LOOP ... END LOOP;                   → Laço genérico
WHILE ... LOOP ... END LOOP;         → Laço com condição
FOR i IN 1..10 LOOP ... END LOOP;    → Laço controlado por contador
EXIT / EXIT WHEN                     → Sai de loops
NULL;                                → Não executa nenhuma ação
GOTO                                 → Desvio incondicional (pouco usado)
```
- **Manipulação de dados**
```
SELECT ... INTO                      → Atribui valores de consulta a variáveis
CURSOR                               → Declara e manipula conjuntos de registros
OPEN, FETCH, CLOSE                   → Operações sobre cursores
```
- **Programação modular**
```
PROCEDURE                            → Criação de procedimentos armazenados
FUNCTION                             → Criação de funções que retornam valores
PACKAGE                              → Agrupamento de procedimentos, funções e variáveis
TRIGGER                              → Executa automaticamente em resposta a eventos (INSERT, UPDATE, DELETE)
```
**Utilitários internos**
```
DBMS_OUTPUT.PUT_LINE                 → Exibe mensagens no console
RAISE                                → Lança exceções definidas pelo usuário
```
- **Tratamento de exceções**
```
WHEN NO_DATA_FOUND THEN...
WHEN TOO_MANY_ROWS THEN...
WHEN ZERO_DIVIDE THEN...
WHEN OTHERS THEN...
```
- **Diretivas**
```
PRAGMA AUTONOMOUS_TRANSACTION        → Permite que um bloco PL/SQL execute transações independentes (commit/rollback sem afetar a transação principal)
PRAGMA EXCEPTION_INIT                → Associa um código de erro Oracle a uma exceção nomeada
PRAGMA INLINE                        → Sugere ao compilador que insira o corpo de uma função/procedimento diretamente no ponto de chamada (otimização)
PRAGMA RESTRICT_REFERENCES           → Usada em funções dentro de packages para indicar restrições de acesso a variáveis/tabelas (garantindo pureza)
PRAGMA SERIALLY_REUSABLE             → Indica que variáveis globais de um package podem ser reutilizadas entre chamadas, liberando memória após cada execução
PRAGMA UDF                           → Marca uma função como “User Defined Function” para otimização em consultas SQL
PRAGMA EXCEPTION_INIT                → Permite mapear erros específicos para exceções personalizadas
NOCOPY                               → Otimiza a passagem de variáveis grandes (passagem por referência)
```
# 3.3 SGBDs (Tecnologias)
## ● &nbsp; Conceitos de SGBDs
- **Características básicas**
   - Natureza autodescritiva de um sistema de banco de dados, i.e, os metadados
   - Isolamento entre programas e dados, e abstração de dados
   - Suporte a múltiplas visões de dados
   - Compartilhamento de dados e processamento de transações
- **Papéis**
   - **DBA** (Administrador de Banco de Dados)
   - **AD** (Administrador de Dados)

| **CONCEITOS / FERRAMENTAS** | **COMPONENTES** | **SGBDs RELACIONAIS** |
| --- | --- | --- |
| Controle de Concorrência | Pré-compiladores | MySQL |
| Controle de Transação | Compiladores | PostGreSQL |
| Controle de Consistência | Interpretadores | Microsoft SQL Server |
| Otimização de Consultas | Processador de consultas | Oracle |
| Manutenção do Catálogo dos Metadados | Otimizador de consultas |  |
| Triggers | Gerenciador de Transações |  |
| Stored Procedures | Gerenciador de Arquivos |  |
| Failover / Failback | Gerenciador de Recuperação e Backup |  |
| Rollback | Interface de Usuário |  |
| Balanceamento de Cargas | Gerenciador de Buffer |  |
| Cursores |  |  |

- Problemas de **inconsistência**:
   - **Lost Update** (Atualização Perdida)
   - **Dirty Read** (Leitura Suja)
   - **Non-Repeatable Read** (Leitura Não-Repetível)
   - **Phantom Read** (Leitura Fantasma)
- Técnicas de Controle de Consistência:
   - **2PC** (*Two-phase commit*)
     - Preparação e Comprometimento ou Desistência
   - **3PC** (*Three-phase commit*)
     - Preparação, Pré-compromentimento e Compromentimento ou Desistência
- Técnicas de Controle de Concorrência:
   - **Bloqueio** (*Locking*)
     - **Bloqueio exclusivo**
     - **Bloqueio compartilhado**
   - **Controle de concorrência por versão** (*Multiversion Concurrency - MVCC*)
   - **Timestamping**
   - **Isolamento de Níveis** (*Isolation Level*)
     - Read Uncommitted
     - Read Committed
     - Repeatable Read
     - Serializable
   - **Filas de Espera** (*Wait-Die* e *Wound Wait*)
   - **Controle de Concorrência Concorrente** (CC-CC)
- Técnicas de balanceamento de carga:
   - **Round Robin**
   - **Least Connections**
   - **Algoritmos Ponderados**
   - **Baseado em Conteúdo ou Consulta**

## ● &nbsp; Microsoft SQL Server
- Linguagem: T-SQL (*Transact SQL*)
- Edições: *Express*, *Standard*, *Enterprise*
- Organização física:
   - Arquivo primário: .mdf
   - Arquivo secundário: .ndf
   - Log de transações: .ldf
- Componentes:

## ● &nbsp; Oracle

# 3.4 NoSQL e Distribuição
## ● &nbsp; NoSQL
- **Características**:
   - **Escalabilidade**
     - **Escalabilidade horizontal**
       - *Sharding* (particionamento horizontal de tabelas em nós distribuídos)
         - *Chunks*: menor unidade de distribuição em um *sharding*
   - **Flexibilidade** (*schemaless*)
   - **Disponibilidade** (*clustering*)
   - **Baixo custo** (*open source*)
   - **Recursos específicos** (Framework *Spark*)
   - **Persistência poliglota**
- **Princípios**
   - **BASE**
     - *Basically Available*
     - *Soft State*
     - *Eventually Consistent*
   - **CAP**
     - *Consistency* (opcional)
     - *Availability* (opcional)
     - *Partition Tolerance* (obrigatório)

| TIPOS | BD | APLICABILIDADE |
| --- | --- | --- |
| Chave-Valor | REDIS, AWS DynamoDB, Riak | jogos, publicidade on-line, IoT |
| Orientado a Documentos | MongoDB, CouchDB | Documentos, dados semiestruturados |
| Orientado a Grafos | Neo4j, Giraph, Property Graph, RDF | redes sociais, detec. fraudes, gráficos de conhecimento |
| Orientado a Colunas | Cassandra, Hbase | consultas analíticas, otimização de leitura e gravação |
| Orientado a Pesquisas | Amazon ES, Expedia | (indexação, agregação, dados semiestruturados) |

## ● &nbsp; Bancos Distribuídos (DDB)
- **Fragmentação**
   - Horizontal: separação por **linhas** (aumenta o número de nós)
   - Vertical: separação por **colunas** (aumenta a performance)
   - Híbrida
- **Distribuição**
   - Homogênea: mesmo SGBD
   - Heterogênea: diferentes SGBDs (federados)
- **Replicação**
   - Síncrona (*strict consistency*)
   - Assíncrona (*lazy propagation*)
   - Unidirecional (*master-slave*)
   - Bidirecional (multimaster ou *update-anywhere*)
   - *Full-volume Mirroring*
   - *Pointer-based Virtual Replication*
- **Transparência de dados**
   - Localização, fragmentação, replicação, falhas, concorrência, desempenho
- **Teorema CAP** (Teorema de Brewer)
   - **C**onsistency
   - **A**vailability
   - **P**artition Tolerance
- **Princípios BASE**
   - **B**asic **A**vailability (Disponibilidade Básica)
   - **S**oft State (Estado Flexível)
   - **E**ventual Consistency (Consistência Eventual)
- **Consenso Distribuído**
   - 3 Pilares
      - Acordo, Validade, Terminação
   - Protocolos de Consenso
      - Paxos (*Proposers, Acceptors, Learners*)
      - Raft (Líder, Seguidores, Candidatos)
      - PBFT
- **Tipos de falhas**
   - Falha de Crash: o componente para (falha abruptamente) e permanece indisponível
   - Falha de Omissão: o componente não responde a algumas entradas
   - Falha de Temporização: o componente responde muito cedo ou muito tarde
   - Falha Bizantina: o componente se comporta de forma arbitrária

# 3.5 Data Warehouse e BI
## ● &nbsp; Modelagem Dimensional
- **Tipos de esquema**
   - **Esquema em Estrela** (*Star Schema*): uma tabela fato no centro e tabelas dimensão ao redor (**desnormalizadas**)
   - **Esquema em Floco de Neve** (*Snowflake Schema*): uma tabela fato no centro e múltiplas tabelas dimensão (**normalizadas**)
   - **Esquema de Constelação** (*Galaxy Schema*): várias tabelas fato compartilhando dimensões
   - **Dimensões de Tipo Especial**
     - **Degenerada**: valores no fato
     - **Junk dimension**: atributos *misc* agrupados
     - **Mini-dimension**: usada para controle de alterações rápidas (SCD Type 4 + pontes)
- **Modelo Dimensional de Kimball**:
   - **Granularidade**: nível de detalhe do fato
   - **Fatos**: medidas numéricas
   - **Dimensões**: contexto para análise
   - **Hierarquias**: níveis de drill-down e roll-up

![Métricas BD](/marcelo-d3v/documentation/blob/main/imgs/metricas_BD.png)

## ● &nbsp; Técnicas de Otimização
- **Gerenciamento de Dimensões** (SCD – *Slowly Changing Dimensions*)
   - **Tipo 0** – mantém o valor original
   - **Tipo 1** – sobrescreve o valor
   - **Tipo 2** – historiza criando novo registro
   - **Tipo 3** – cria coluna alternativa
   - **Tipos 4** e **6** – híbridos para análises avançadas
- **Indexação**
   - B-Tree Index
     - Alta cardinalidade (igualde e intervalos)
   - Bitmap Index
     - Baixa cardinalidade (combinação de filtros)
   - Join Index
     - Chaves de tabelas (JOINs repetitivos)
   - Star Join Index
     - Dimensões + fato (JOINs em star schema)
- **Fragmentação**
   - Particionamento **vertical** (divide colunas)
   - Particionamento **horizontal** (divide linhas)
     - Intervalo (valores numéricos)
     - Lista (categorias)
     - Hash (divisão uniforme)
     - Composto (dois particionamentos aninhados)
     - **Sharding**: particionamento **distribuído**
- **Materialized Views**
   - Refresh manual
   - Refresh automático (*on schedule*): intervalos definidos
   - Refresh incremental (*fast refresh*): apenas as mudanças
- **Cubos OLAP Pré-calculados**
   - **Views materializadas em várias dimensões** ao mesmo tempo
- **Otimização de granularidade**
   - Definir o nível adequado de detalhe dos dados de modo a equilibrar desempenho, custo, espaço e flexibilidade de consulta
- **Compressão de Dados**
   - Compressão por linha (*Row Compression*)
   - Compressão por página/bloco (*Page/Block Compression*)
   - Compressão por coluna (*Columnar Compression*)
   - Compressão de índices
   - Compressão baseada em dicionário
- **Tuning para Worloads Analíticos**
   - Segmentação de fato (fatos transacionais vs. agregados)
   - Uso de surrogate keys nas dimensões
   - Pré-join de dimensões estáticas (denormalização)

## ● &nbsp; Business Inteligence
Conjunto de processos e tecnologias para **coletar**, **armazenar**, **processar**, **analisar** e **visualizar** grandes volumes de dados

![DW](/marcelo-d3v/documentation/blob/main/imgs/DW.jpg)

- Componentes de uma arquitetura de BI:  
   - Fonte de Dados
   - ETL / ELT
   - Armazenamento
   - Ferramentas de Análise
   - Camada de Apresentação (*Dashboard*)
   - Governança
- Tecnologias:  
   - **Power BI**, **Tableau**, **Qlik**
- **ETL**
   - **Extração**: Identificação, conexão à fonte de dados, extração e tratamento inicial dos dados  
   - **Transformação**: Limpeza, padronização, formatação e conversão de tipos de dados, aplicação de regras de negócio, agregação dos dados  
   - **Carga**: Definição da estrutura de destino, mapeamento e carregamento **incremental**, validação do carregamento, monitoramento e log de carga
- **ARMAZENAMENTO DE DADOS**
   - **Data Warehouse** = repositório de dados **estruturados** e históricos
      - **ODS** (*Operational Data Store*) = *staging area*
      - **Data Mart** = subconjunto de um *Data Warehouse* especializado em uma determinada **área** ou **departamento**
         - Tipos: dependente, independente e híbrido
      - **EDW** (*Enterprise Data Warehouse*)
   - **Data Lake** = repositório de **dados brutos**
- **ANÁLISE DE DADOS**
   - **Técnicas de OLAP**
     - **Roll-up**: diminui o nível de detalhe (aumenta a granularidade)
     - **Drill-down**: aumenta o nível de detalhe (diminui a granularidade)
     - **Dice**: seleciona uma ou mais dimensões do cubo que satisfazem algum critério
     - **Slice**: parecida com a operação de dice, mas permite que selecione uma única dimensão
     - **Pivot**: rotaciona a visão das dimensões
     - **Drill-across**: permite pular um nível intermediário dentro de uma mesma dimensão
     - **Drill-through**: a partir de uma determinada dimensão, passa a analisar outra dimensão
   - **Arquiteturas de OLAP**
     - **MOLAP** = Arquitetura com modelos **multidimensionais**. Requer pré-processamento
     - **ROLAP** = Arquitetura com modelos **relacionais**. Não requer pré-processamento
     - **HOLAP** = Arquitetura **híbrida**
- **Self-Service Analytics**
   - Autonomia para criar dashboards, relatórios e consultas
   - Interfaces **no-code** ou **low-code**
   - Catálogos e mecanismos de descoberta de dados
   - Governança e controle de acesso centralizados
   - Métricas padronizadas e **semantic layer** (modelo semântico) para evitar interpretações divergentes

## ● &nbsp; Data Mining
- **CRISP-DM** (*Cross Industry Standard Process for Data Mining*)
   - 1 - Entendimento do negócio: "O que o negócio precisa?"  
   - 2 - Entendimento dos dados: "Quais dados nós temos/precisamos? Estão limpos e confiáveis?"  
   - 3 - Preparação dos dados: "Como organizamos os dados para a modelagem?"  
   - 4 - Modelagem: "Quais técnicas de modelagem devemos utilizar?"  
   - 5 - Avaliação: "Quais técnicas escolhidas atingem melhor o objetivo?"  
   - 6 - Implantação: "Como transmitimos o resultado para os usuários?"  

Principais tarefas de Data Mining:

1 - **Classificação**: é a tarefa de gerar um modelo que descreve diferentes classes de dados, onde as classes são predefinidas. Como as classes são previamente conhecidas, essa tarefa também é chamada de **aprendizado supervisionado**  

2 - **Regressão**

3 - **Regras de Associação**: buscam descobrir **padrões** de ocorrência em conjuntos de itens frequentes que guardam entre si uma relação de causa e efeito (X -> Y)  
- Medida de **suporte**: é calculado dividindo a quantidade de ocorrências que satisfazem a regra (X→Y) pela quantidade total de ocorrências  
- Medida de **confiança**: é calculada dividindo a quantidade de ocorrências que satisfazem a regra (X→Y) pela quantidade de ocorrências de X  

4 - **Agrupamento**: A ideia também é gerar um modelo que descreve diferentes classes de dados, mas sem conhecer previamente as classes. Justamente por isso, essa tarefa também é chamada de **aprendizado não supervisionado**

# 3.6 Engenharia e Arquitetura de Dados
## ● &nbsp; Big Data
- **Conceito dos 5 V's**
   - **Volume**: grande quantidade de dados  
   - **Variedade**: grande variedade de tipos de dados  
   - **Velocidade**: rapidez com o que os dados são produzidos
   - **Veracidade**: qualidade dos dados  
   - **Valor**: utilidade para agregar valor  
- Tipos de análise (*Analytics*):
   - **Análise Descritiva**: entender o cenário atual  
   - **Análise Diagnóstica**: encontrar as causas de um evento  
   - **Análise Preditiva**: prever cenários futuros  
   - **Análise Prescritiva**: o que deve ser feito  
- Ecossistema Hadoop:
   - **Hadoop HDFS** (unidade de armazenamento)
   - **Hadoop MapReduce** (unidade de processamento)
   - **Hadoop YARN** (gerenciamento de recursos)

## ● &nbsp; Tratamento, Ingestão e Processamento
- **TRATAMENTO DE DADOS** (Etapa de pré-processamento)
   - **Normalização numérica**: Altera a escala de valores para um intervalo fixo
     - Min-Max Scaling (0 a 1)
     - Z-score (média ($\mu$) = 0 e desvio padrão ($\sigma$) = 1)
     - Normalização L1/L2
   - **Discretização**: Conversão de variáveis **contínuas** em **categorias**
     - *Binning* uniforme: divide o intervalo de valores de uma variável contínua em faixas (bins)
     - *Binning* por frequência (*quantis*)
     - Discretização supervisionada
   - **Tratamento de dados ausentes**
     - Remoção de linhas/colunas
     - Imputação
       - média
       - mediana (aplicação: valores numéricos e presença de outliers)
       - moda (aplicação: dados categóricos)
       - múltipla: preserva a variabilidade e a incerteza dos dados ausentes, gerando múltiplos conjuntos de dados completos e combinando seus resultados estatísticos
     - Técnicas avançadas (KNN, MICE)
     - Flags de ausência
   - **Tratameto de *outliers* e agregações** (valores atípicos)
     - Winsorização
     - IQR (*Interquartil Range*)
     - Z-Score
     - Agregação (*Group-by*, média, soma, contagem, percentis)
- **INGESTÃO DE DADOS**
   - **Batch (*lote*)**: ingestão periódica (intervalos definidos), com alta latência
   - **Streaming (*tempo real*)**: ingestão contínua, com baixa latência
   - **Full load**: ingestão completa em que todos os dados da origem são carregados integralmente para o destino
   - **Incremental**: ingestão apenas de dados novos ou alterados desde a última execução
   - **CDC** (*Change Data Capture*): identifica, rastreia e envia apenas as modificações feitas desde a última extração
     - *Log-based*
     - *Trigger-based*
     - *Timestamp-based*
- **PROCESSAMENTO DE DADOS**
   - **Massivo e Paralelo** (MPP - *Massively Parallel Processing*)
     - Divisão de um grande conjunto de dados em subconjuntos (nós) menores (frameworks Hadoop/Spark) e o processamento simultâneo desses subconjuntos por múltiplos processadores (*multicore*, GPUs ou *clusters*)
   - **MapReduce**
     - **Map**: transforma os dados brutos em **pares chave-valor**
     - **Shuffle/Sort**: junta todos os pares por chave, ordena e os distribui para o Reduce
     - **Reduce**: aplica uma função de agregação, sumarização ou computação final

## ● &nbsp; DBaaS
- Elementos centrais:
   - **Escalabilidade automática** (*auto-scaling*)
   - **Alta disponibilidade**<br>

| Aspectos  | **AWS RDS** | **Azure SQL Database** | **Google Cloud Spanner** |
| --- | --- | --- | --- |
| **Estrutura** | Relacional | Relacional | Relacional e Distribuído |
| **Mecanismos** | MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Amazon Aurora | SQL Server | Proprietário do Google |
| Escalabilidade | Vertical e Horizontal (Multi-AZ) | Elástica automatizada (DTU/vCore, elastic pools) | Horizontal nativa, global e automática |
| Segurança | Criptografia (KMS), IAM, auditoria CloudTrail | TDE, Always Encrypted, MMF, ISO/IEC 27001 e GDPR | Criptografia, IAM, isolamento por instância |
| Integrações nativas | Ecossistema AWS | Ecossistema Microsoft | Ecossistema Google Cloud |
| Diferencial principal | Variedade de BDs e facilidade de uso | Automação, segurança (TDE, MFA) e integração com soluções MS | Escala global (TrueTime), consistência forte |

## ● &nbsp; DataOps
- **Definição**: Metodologia para a **governança** dos dados através da criação e **automação** de **pipelines de dados**
- **Características**: Rastreabilidade, Reprodutibilidade, Observabilidade, Colaboração, Autoatendimento, Democratização
- **Automação e Governança de *pipelines* de dados**
   - **Orquestração**:
     - Agendamento, paralelismo, *retries* e *checkpoints*
     - Apache Airflow, Dagster, Prefect
   - **Versionamento de dados**
     - Implementação: o versionamento armazena metadados (como hashes e ponteiros) que representam o estado dos arquivos em um determinado momento
     - DVC (*Data Version Control*), Delta Lake, Apache Hudi
   - **Testes automatizados**:
     - Teste de **Schema** (visa a garantir que o esquema de entrada e saída esteja conforme o esperado)
     - Teste de **Qualidade/Integridade** (aplica regras de qualidade de dados (QD) no código de transfomação)
     - Teste de **Distribuição** (verifica se a distribuição estatística dos dados mudou drasticamente)
   - **Monitoramento contínuo**:
     - Monitoramento **Técnico** (desempenho da *pipeline*)
     - Monitoramento de **Qualidade** (*drifts* e anomalias)
     - Prometeus, Grafana

## ● &nbsp; Data Mesh / Data Fabric
- **Data Mesh**
   - Conceitos:
     - Orientação ao **domínio**
     - Dado como **produto**
     - Plataforma **self-service**
     - **Governança federada**
   - Benefícios:
     - Democratização dos dados
     - Interoperabilidade
     - Segurança e conformidade
- **Data Fabric**
   - Conceitos:
     - **Integração**
     - **Virtualização de Dados**
     - **Catálogo Unificado**
     - **Acesso Unificado**
     - **Governança Unificada**
     - **Automação inteligente**
       - Metadados ativos
       - Machine Learning

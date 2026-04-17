## Modelos de Bancos de Dados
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
## SGBDs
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

### Microsoft SQL Server
- Linguagem: T-SQL (*Transact SQL*)
- Edições: *Express*, *Standard*, *Enterprise*
- Organização física:
   - Arquivo primário: .mdf
   - Arquivo secundário: .ndf
   - Log de transações: .ldf
- Componentes:

### SQL Oracle
- Linguagem: PL/SQL

## Bancos de Dados NoSQL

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

## Bancos de Dados em Nuvem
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

## Bancos de Dados Distribuídos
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

### DataOps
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

### Data Mesh / Data Fabric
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

## Governança de Dados (DMBOK)
- **Arquitetura de Dados**
   - Define **modelos** de dados (conceitual, lógico e físico)
   - Estabelece **padrões** de dados corporativos
   - Define **integração** de dados, **interoperabilidade** e padronização
   - Dá suporte à arquitetura corporativa (TOGAF)
   - Supervisiona **linhagem** e **fluxo dos dados**
   - Define **domínios** de dados (ex.: cliente, produto, contratos)
   - Conecta-se diretamente com governança e metadados
- **Qualidade de Dados**
   - **Dimensões**:
     - Acurácia, Completude, Consistência, Integridade, Razoabilidade, Atualidade, Unicidade, Validade
   - **Técnicas**:
     - **Data Profiling** (Perfilamento): examinar dados de fontes existentes, identificando a qualidade real dos dados
     - **Data Enrichment** (Enriquecimento): adicionar valor aos dados existente
     - **Data Cleansing** (Limpeza de Dados): corrigir ou remover dados incorretos, incompletos, inconsistentes
     - **Data Matching** (Correspondência): comparar registros para identificar aqueles que representam a mesma entidade real
     - **Deduplicação**: eliminar ou mesclar dados duplicados
   - **Boas Práticas**:
     - **Data Ownership**: definição de responsabilidades
     - **KPIs**: definição de indicadores-chave de desempenho
     - **Monitoramento Contínuo**
     - **Treinamento de usuários**
- **Metadados**
   - Tipos de Metadados:
     - Metadados **Técnicos** (Tabelas, campos, tipos de dados, estruturas físicas)
     - Metadados **de Negócio** (Glossário de termos, regras de negócio, significados)
     - Metadados **Operacionais** (Logs, histórico de carga, horários de atualização)
     - Metadados **de Processo** (Fluxos, linhagem de dados)
   - Atividades:
     - **Catálogo de Metadados** (Gerenciamento do inventário)
     - **Linhagem de Dados** (Rastreamento: origem → transformações → destino)

- **Data Stewardship** (Responsabilidade dos Dados)
   - Responsabilidades:
     - Definir e aplicar a política de dados em um domínio específico
     - Qualidade
     - Documentação
     - Identificação e resolução de problemas relacionados à qualidade de dados
     - Conformidade e políticas
       - **Governança**, **Segurança** e **Privacidade** (**LGPD**)
     - Integração entre Negócio e TI
     - **Data Owner** -> **Data Steward** -> **Data Custodian**

![DMBOK](/marcelo-d3v/documentation/blob/main/imgs/dmbok.webp)

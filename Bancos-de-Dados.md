## SGBDs
- **Papéis**: <br>
**DBA** (Administrador de Banco de Dados) <br>
**AD** (Administrador de Dados) <br>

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
- Técnicas de Controle de Consistência:
   - **2PC** (*Two-phase commit*)
     - Preparação e Comprometimento ou Desistência
   - **3PC** (*Three-phase commit*)
     - Preparação, Pré-compromentimento e Compromentimento ou Desistência
- Técnicas de balanceamento de carga
   - **Round Robin**
   - **Least Connections**
   - **Algoritmos Ponderados**
   - **Baseado em Conteúdo ou Consulta**

## Governança de Dados (DAMA DMBOK)
- **Arquitetura de Dados**
   - Define **modelos** de dados (conceitual, lógico e físico).
   - Estabelece **padrões** de dados corporativos.
   - Define **integração** de dados, **interoperabilidade** e padronização.
   - Dá suporte à arquitetura corporativa (TOGAF).
   - Supervisiona **linhagem** e **fluxo dos dados**.
   - Define **domínios** de dados (ex.: cliente, produto, contratos).
   - Conecta-se diretamente com governança e metadados.
- **Qualidade de Dados** (A dimensão da **confiança**)
   - **Dimensões** de qualidade:
     - **Acurácia**: dado correto.
     - **Completude**: sem valores faltantes.
    - **Consistência**: igual em diferentes fontes.
     - **Atualidade**: atualização no tempo necessário.
     - **Confiabilidade**: origem confiável.
     - **Unicidade**: evitar duplicações.
     - **Precisão**: detalhamento adequado.
   - **Atividades**:
     - Definição de **regras de qualidade**
     - Monitoramento de **KPIs de qualidade**
     - **Avaliação** e **melhoria contínua** (data profiling, data cleansing)
     - **Gestão de incidentes** de qualidade
     - Atribuições típicas do **Data Steward**
- **Metadados** (A dimensão do **contexto**)
   - **Catálogo de Metadados** (gerenciamento do inventário)
   - **Linhagem de Dados** (rastreamento dos dados)
   - **Glossário de Negócio** (definições padrão e termos de negócio)

Controlam linhagem (origem → transformações → destino).
Evitam ambiguidades e divergências entre áreas.
São fundamentais para qualidade, catalogação, acesso e suporte ao analytics.

- **Data Stewardship** (Guardião dos Dados)
   - ***Data Steward*** é o profissional responsável pela **gestão tática e operacional dos dados**, garantindo **qualidade**, **documentação**, **conformidade**, **uso adequado** e **alinhamento entre áreas de negócio e TI**, dentro das diretrizes de **Governança de Dados**. Os Stewards trabalham sob a supervisão do **Data Owner** (Proprietário dos Dados)
   - **Responsabilidades**:
     - Qualidade dos Dados
     - Documentação e Metadados
     - Identificação e resolução de problemas relacionados à qualidade de dados
     - Conformidade e políticas
       - **Governança**, **Segurança** e **Privacidade** (**LGPD**)
     - Integração entre Negócio e TI

![DMBOK](/marcelo-d3v/documentation/blob/main/imgs/dmbok.webp)

## DataOps (Pipeline de dados)



## Data Mesh

- **Princípios**:
   - Arquitetura de dados **descentralizada**
   - Orientação ao **domínio**
   - Dado como **produto**
   - Plataforma **self-service**
   - **Governança federada**
- **Benefícios**:
   - Democratização dos dados
   - Interoperabilidade
   - Segurança e conformidade

## Data Fabric
   - **Conceito**: **integração** e **gerenciamento** de dados em ambientes **híbrido** e **multi-cloud**
   - **Técnicas**:
     - **Virtualização de Dados**
     - **Catálogo Unificado**
     - **Automação** (IA/ML)
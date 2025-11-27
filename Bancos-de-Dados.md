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

## Governança de Dados
- **Conceitos básicos**:
   - **Confiança**, **Segurança**, **Conformidade** (*Compliance*)
   - Definição das **Responsabilidades**
   - **Programa de Governança de Dados**
     - Estratégia
     - Política
     - Padrões de Qualidade
     - Supervisão
- **Arquitetura de Dados**
- **Qualidade de Dados**
   - Precisão
   - Integridade
   - Completude
   - Consistência
   - Pontualidade
- **Metadados**
   - Dados sobre os Dados (Contexto e Descrição)
     - **Catálogo de Metadados** (onde são armazenados e gerenciados)

## DataOps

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
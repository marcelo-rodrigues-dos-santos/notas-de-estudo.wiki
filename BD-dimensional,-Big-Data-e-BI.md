## BANCOS DE DADOS DIMENSIONAL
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

## **TÉCNICAS DE OTIMIZAÇÃO**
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

## BIG DATA
- **Conceito dos 5 V's**
   - **Volume**: grande quantidade de dados  
   - **Variedade**: grande variedade de tipos de dados  
   - **Velocidade**: rapidez com o que os dados são produzidos
   - **Veracidade**: qualidade dos dados  
   - **Valor**: utilidade para agregar valor  
- Tipos de análise:
   - **Análise Descritiva**: entender o cenário atual  
   - **Análise Diagnóstica**: encontrar as causas de um evento  
   - **Análise Preditiva**: prever cenários futuros  
   - **Análise Prescritiva**: encontrar as consequências de um evento  
- Ecossistema Hadoop:
   - **Hadoop HDFS** (unidade de armazenamento)
   - **Hadoop MapReduce** (unidade de processamento)
   - **Hadoop YARN** (gerenciamento de recursos)

## BUSINESS INTELLIGENCE (BI)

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

- **ETL** (área de *staging*)
   - **Extração**: Identificação, conexão à fonte de dados, extração e tratamento inicial dos dados  
   - **Transformação**: Limpeza, padronização, formatação e conversão de tipos de dados, aplicação de regras de negócio, agregação dos dados  
   - **Carga**: Definição da estrutura de destino, mapeamento e carregamento **incremental**, validação do carregamento, monitoramento e log de carga

- **ARMAZENAMENTO DE DADOS**
   - **Data Lake** = repositório de dados **não estruturados**
   - **Data Warehouse** = repositório de dados **estruturados** e históricos
      - **ODS** (*Operational Data Store*) = *staging area*
      - **Data Mart** = subconjunto de um *Data Warehouse* especializado em uma determinada **área** ou **departamento** do negócio
         - Tipos: dependente, independente e híbrido
      - **EDW** (*Enterprise Data Warehouse*)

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

## **DATA MINING**

- **CRISP-DM** (*Cross Industry Standard Process for Data Mining*)
   - 1 - Entendimento do negócio: "O que o negócio precisa?"  
   - 2 - Entendimento dos dados: "Quais dados nós temos/precisamos? Estão limpos e confiáveis?"  
   - 3 - Preparação dos dados: "Como organizamos os dados para a modelagem?"  
   - 4 - Modelagem: "Quais técnicas de modelagem devemos utilizar?"  
   - 5 - Avaliação: "Quais técnicas escolhidas atingem melhor o objetivo?"  
   - 6 - Implantação: "Como transmitimos o resultado para os usuários?"  

Principais tarefas de Data Mining:

1 - **Associação**: buscam descobrir **padrões** de ocorrência em conjuntos de itens frequentes que guardam entre si uma relação de causa e efeito (X -> Y)  
- Medida de **suporte**: é calculado dividindo a quantidade de ocorrências que satisfazem a regra (X→Y) pela quantidade total de ocorrências  
- Medida de **confiança**: é calculada dividindo a quantidade de ocorrências que satisfazem a regra (X→Y) pela quantidade de ocorrências de X  

2 - **Classificação**: é a tarefa de gerar um modelo que descreve diferentes classes de dados, onde as classes são predefinidas. Como as classes são previamente conhecidas, essa tarefa também é chamada de **aprendizado supervisionado**  

3 - **Agrupamento**: A ideia também é gerar um modelo que descreve diferentes classes de dados, mas sem conhecer previamente as classes. Justamente por isso, essa tarefa também é chamada de **aprendizado não supervisionado**  
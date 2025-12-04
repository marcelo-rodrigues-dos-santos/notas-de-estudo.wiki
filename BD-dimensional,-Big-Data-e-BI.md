## BANCOS DE DADOS DIMENSIONAL

**TÉCNICAS DE MODELAGEM DIMENSIONAL**<br>
- **Cubos de dados** (*hipercubos* ou *cubos OLAP*): são matrizes de dados multidimensionais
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

**TÉCNICAS DE GERENCIAMENTO DE DIMENSÕES** (SCD – *Slowly Changing Dimensions*)

- **Tipo 0** – mantém o valor original
- **Tipo 1** – sobrescreve o valor
- **Tipo 2** – historiza criando novo registro
- **Tipo 3** – cria coluna alternativa
- **Tipos 4** e **6** – híbridos para análises avançadas

**TÉCNICAS DE OTIMIZAÇÃO MULTIDIMENSIONAL**

- **Indexação específica para Data Warehouse**
   - Bitmap Index
   - B-Tree Index
   - Star Join Index
   - Join Index
- **Particionamento**
   - Por intervalo
   - Por hash
   - Por lista
   - Particionamento composto
- **Materialized Views**
   - Guardam resultados de agregações e junções
   - Otimizam queries que fariam cálculos pesados
   - Usadas para roll-up, drill-down e cubos pré-calculados
- **Cubos OLAP Pré-calculados**
   - ROLAP
   - MOLAP
   - HOLAP
- **Otimização de granularidade**
   - Menor granularidade ⇒ mais detalhes ⇒ maior volume ⇒ consultas mais pesadas
- **Compressão de Dados**
   - Eficiente com **bitmap indexes**
   - Melhora tempo de I/O e ocupa menos armazenamento
- **Tuning para Worloads Analíticos**
   - Segmentação de fato (fatos transacionais vs. agregados)
   - Uso de surrogate keys nas dimensões
   - Pré-join de dimensões estáticas (denormalização)

## BIG DATA

**Big Data** se caracteriza pelos **5 V's**:

- **Volume**: grande quantidade de dados  
- **Variedade**: grande variedade de tipos de dados  
- **Velocidade**: rapidez com o que os dados são produzidos
- **Veracidade**: qualidade dos dados  
- **Valor**: utilidade para agregar valor  

Tipos de análise:

- **Análise Descritiva**: entender o cenário atual  
- **Análise Diagnóstica**: encontrar as causas de um evento  
- **Análise Preditiva**: prever cenários futuros  
- **Análise Prescritiva**: encontrar as consequências de um evento  

Framework **Hadoop** e seus componentes:  
- Hadoop HDFS (unidade de armazenamento)
- Hadoop MapReduce (unidade de processamento)
- Hadoop YARN (gerenciamento de recursos)

## BUSINESS INTELLIGENCE (BI)

Conjunto de estratégias, processos e tecnologias para, a partir de grandes volumes de dados, **coletar**, **armazenar**, **processar**, **analisar**, **visualizar** e **tomar decisões**

Componentes de uma arquitetura de BI:  
- Fonte de Dados (transacionais e externos)  
- ETL
- Data Warehouse
- Camada de Metadados  
- Ferramentas de análise OLAP  
- Camada de apresentação (Dashboard)  
- Gerenciamento  

Métricas:
- **KPI** (*Key Performance Indicator*): indicador para avaliar e monitorar o desempenho dos objetivos estratégicos da organização

Camadas de informação de um **Dashboard**:  
- Monitoramento (operacional)  
- Análise (tático)  
- Gerenciamento (estratégico)  

Tecnologias e frameworks:  
- **Power BI**
- **Tableau**
- **Qlik**

## ARMAZENAMENTO DE DADOS

- **Data Lake**: é um repositório centralizado projetado para armazenar, processar e proteger grandes quantidades de dados estruturados, semiestruturados e não estruturados
- **Data Warehouse**: é um **grande repositório de dados** (multidimensionais), **não volátil** e **histórico**  

Características:

- Orientado a assunto  
- Integrado  
- Variante no tempo  
- Não volátil  

**Data Mart**: é um subconjunto de dados de um *Data Warehouse*, isto é, um repositório de dados especializado em uma determinada área ou departamento do negócio

## PROCESSAMENTO DE DADOS

**ETL** (*Extraction, Transform and Load*): é um procedimento realizado em dados provenientes de diferentes fontes (sistemas OLTP, usualmente) antes de serem carregados nos **Data Warehouses** e **Data Marts**  

- Fases:
   - **Extração**: Identificação da fonte de dados, conexão à fonte de dados, extração dos dados, tratamento inicial dos dados  
   - **Transformação**: Limpeza de dados, padronização, formatação, conversão de tipos de dados, aplicação de regras de negócio, agregação dos dados  
   - **Carga**: Definição da estrutura de destino, mapeamento dos dados, carregamento incremental, validação do carregamento, monitoramento e log de carga  

Durante o processo de ETL, é utilizado um **repositório temporário** de dados chamado *data staging area*  

## OLAP

**OLAP** (*Online Analytical Processing*) é o nome dado à **técnica de análise** dos dados que são armazenados em **data warehouses** sendo capazes de gerar **relatórios** para a tomada de decisões

Operações em ferramentas OLAP:  

1 - **Roll-up**: diminui o nível de detalhe (aumenta a granularidade)  
2 - **Drill-down**: aumenta o nível de detalhe (diminui a granularidade)  
3 - **Dice**: seleciona uma ou mais dimensões do cubo que satisfazem algum critério  
4 - **Slice**: parecida com a operação de dice, mas permite que selecione uma única dimensão  
5 - **Pivot**: rotaciona a visão das dimensões  
6 - **Drill-across**: permite pular um nível intermediário dentro de uma mesma dimensão  
7 - **Drill-through**: a partir de uma determinada dimensão, passa a analisar outra dimensão  

Arquiteturas de OLAP:  

- **MOLAP**: Arquitetura clássica, com modelos multidimensionais. Requer pré-processamento  
- **ROLAP**: Trabalha com modelos relacionais. Não requer pré-processamento  
- **HOLAP**: Arquitetura híbrida  

## Data Mining

**Data mining** (mineração de dados) é o processo de investigar uma **quantidade massiva** de dados em busca de **padrões**

**CRISP-DM** (Cross Industry Standard Process for Data Mining) é um modelo (metodologia/ciclo) de processo utilizado como guia em projetos de Data Mining  

Passos do CRISP-DM:  

1 - Entendimento do negócio: "O que o negócio precisa?"  
2 - Entendimento dos dados: "Quais dados nós temos/precisamos? Estão limpos e confiáveis?"  
3 - Preparação dos dados: "Como organizamos os dados para a modelagem?"  
4 - Modelagem: "Quais técnicas de modelagem devemos utilizar?"  
5 - Avaliação: "Quais técnicas escolhidas atingem melhor o objetivo?"  
6 - Implantação: "Como transmitimos o resultado para os usuários?"  

Principais tarefas de Data Mining:

1 - **Associação**: buscam descobrir **padrões** de ocorrência em conjuntos de itens frequentes que guardam entre si uma relação de causa e efeito (X -> Y)  
- Medida de **suporte**: é calculado dividindo a quantidade de ocorrências que satisfazem a regra (X→Y) pela quantidade total de ocorrências  
- Medida de **confiança**: é calculada dividindo a quantidade de ocorrências que satisfazem a regra (X→Y) pela quantidade de ocorrências de X  

2 - **Classificação**: é a tarefa de gerar um modelo que descreve diferentes classes de dados, onde as classes são predefinidas. Como as classes são previamente conhecidas, essa tarefa também é chamada de **aprendizado supervisionado**  

3 - **Agrupamento**: A ideia também é gerar um modelo que descreve diferentes classes de dados, mas sem conhecer previamente as classes. Justamente por isso, essa tarefa também é chamada de **aprendizado não supervisionado**  
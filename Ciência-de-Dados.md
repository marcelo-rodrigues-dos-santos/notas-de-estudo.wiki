## Tratamento, Ingestão e Processamento de Dados




- **TRATAMENTO DE DADOS** (Etapa de pré-processamento)
   - **Normalização numérica**: Altera a escala de valores para um intervalo fixo
     - Min-Max Scaling (0 a 1)
     - Z-score (média ($\mu$) = 0 e desvio padrão ($\sigma$) = 1)
     - Normalização L1/L2
   - **Discretização**: Conversão de variáveis **contínuas** em **categorias**
     - Binning uniforme: divide o intervalo de valores de uma variável contínua em faixas (bins)
     - Binning por frequência (*quantis*)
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
   - **Tratameto de *outliers* e agregações *outliers*** (valores atípicos)
     - Winsorização
     - Z-score
     - IQR (*Interquartil Range*) Agregações
       - Qualquer ponto de dados que esteja mais distante de 1,5 vezes o IQR acima do Q3 ou abaixo do Q1
     - Agregação (*Group-by*, média, soma, contagem, percentis)
- **INGESTÃO DE DADOS**
   - Ingestão de dados estruturados, semiestruturados e não estruturados
   - **Ingestão de dados em lote (*batch*)**
     - Grandes volumes de dados em **intervalos regulares** (ciclos). Possui **alta latência**
   - **Ingestão de dados em *streaming***
     - Ingestão **contínua** de dados em tempo real. Possui **baixa latência**
     - Apache Kafka e Amazon Kinesis
   - **Ingestão de dados Full x Incremental**
     - Ingestão Full: garante a **integridade** completa dos dados, mas exige alta largura de banda e **alto custo de armazenamento**
     - Ingestão Incremental: Eficiente em recursos, mas exige complexidade extra para rastrear mudanças (CDC)
   - **Ingestão de dados CDC (*change data capture*)**
     - Identifica, rastreia e envia apenas as modificações feitas desde a última extração, otimizando o uso de rede e o tempo de processamento
       - *Log-based*
       - *Trigger-based*
       - *Timestamp-based*
- **PROCESSAMENTO DE DADOS**
   - **Processamento Massivo e Paralelo** (MPP - *Massively Parallel Processing*)
     - Divisão de um grande conjunto de dados em subconjuntos (nós) menores (frameworks Hadoop/Spark) e o processamento simultâneo desses subconjuntos por múltiplos processadores (*multicore*, GPUs ou *clusters*)
   - **Processamento em lote (*batch*)**
   - **Processamento em tempo real (*real time*)**
   - **Processamento MapReduce**
     - **Map**: transforma os dados brutos em **pares chave-valor**
     - **Shuffle/Sort**: junta todos os pares por chave, ordena e os distribui para o Reduce
     - **Reduce**: aplica uma função de agregação, sumarização ou computação final

## **MLOps** (*Machine Learning Operations*)

- **Versionamento de Dados**
   - **DVC** (*Data Version Control*)
   - **LakeFS**
- **Versionamento de Modelos**
   - **Objetivo**: garantir reprodutibilidade e rastreabilidade
   - **Model Registries** (repositório de modelos, rastreador de versões):
     - Ferramentas: MLflow Model Registry, Amazon SageMaker Model Registry, KServe, TFX Model Registry
   - **Metadados**:
     - Versão do modelo
     - Hyperparâmetros
     - Dataset usado
     - Métricas obtidas
     - Autor e data
- **CI/CD para ML**
   - **CI**:
     - Teste do **código**
     - Teste dos **dados**
     - Teste do **modelo**
     - Reprodutibilidade com ambientes controlados (Poetry, Conda)
   - **CD**: empacotar o modelo, validar o modelo em ambiente de ***staging***, promover para **produção**, testar contra regressões de performance
     - Estratégias de Deployment:

| Estratégia | Tráfego para o novo modelo | Nível de risco | Uso típico |
| --- | --- | --- | --- |
| **Canary** | Uma pequena porcentagem inicial, aumentando gradualmente | Baixo | Atualizações graduais com monitoramento em produção      |
| **Blue/Green** | 100% do tráfego após testes no ambiente paralelo     | Médio | Troca rápida e controlada entre dois ambientes completos |
| **Shadow**     | 0% (tráfego duplicado; resposta não afeta o usuário) | Zero | Avaliação paralela sem impacto no ambiente de produção    |


| Estratégia     | Tráfego para o novo modelo                           | Nível de risco | Uso típico                                                   |
|----------------|--------------------------------------------------------|----------------|--------------------------------------------------------------|
| Canary         | Pequena porcentagem inicial, crescendo                | Baixo          | Atualizações graduais                                        |
| Blue/Green     | 100% após testes                                      | Médio          | Troca rápida entre ambientes                                  |
| Shadow         | 0% (tráfego duplicado, sem impacto)                   | Zero           | Avaliação paralela                                            |


- **Monitoramento de performance**
   - **Objetivo**: identificar degradação do modelo
   - **Performance** do modelo:
     - Accuracy, Precision, Recall, F1-score
     - RMSE, MAE
     - Tempo de inferência
     - Throughput
- **Drift de modelos** (O drift pode exigir retreinamento contínuo)
   - **Data Drift** (*Covariate Shift*)
     - Mudança na distribuição dos inputs ao longo do tempo
     - **Training-Serving Skew**: distorção de cálculo de *features* nos modelos em treinamento e de produção
       - Solução: **Feature Store**
   - **Concept Drift**
     - Mudança na relação entre entrada → saída
   - **Model Drift** (*Performance Drift*)
     - Perda de performance por: data drift, novos padrões, envelhecimento do modelo
     - Monitoramento de drift:
       - KS Test (Kolmogorov-Smirnov)
       - PSI (Population Stability Index)
       - Divergência KL
       - Estatísticas de distribuição (média, variância, percentis)
       - Windowing (janela móvel)
     - Ferramentas:
       - Evidently AI

## **Explainable AI - XAI**

- **Conceito**: Métodos e técnicas que visam tornar os modelos de IA **transparentes** e **interpretáveis** (compreensíveis)
- **Abordagens**: Global ou Local
- **Técnicas**:
   - **LIME** (*Local Interpretable Model-agnostic Explanations*)
     - É uma técnica **agnóstica ao modelo** que foca em explicações **locais**, identificando quais *features* contribuíram mais para um **resultado específico**
   - **SHAP** (*SHapley Additive exPlanations*)
     - É uma técnica **agnóstica ao modelo**, baseada na **Teoria dos Jogos**, que provê explicações tanto **locais** quanto **globais**. Usa **valores de Shapley** para atribuir a contribuição de cada *feature* para o resultado de uma previsão
   - **Análise de Importância de Features** (*Feature Importance*)
     - Mede a contribuição **média** de cada *feature* para o modelo e tem como resultado um **ranking** das *features* que mais influenciam o comportamento geral do modelo
- **Técnicas de XAI para *Deep Learning***
   - **Mapas de Saliência** (*Saliency Map*) e **Gradientes** (*Grad-CAM - Gradient-weighted Class Activation Mapping*)
     - Para modelos de **Visão Computacional** (CNNs), essas técnicas usam o **gradiente** para destacar os **pixels** ou **regiões da imagem** que mais contribuíram para a classificação da rede
   - **Visualização de Ativação**
     - Permite ver o que neurônios específicos ou camadas inteiras aprenderam, mostrando as *patterns* (**padrões**) que eles ativam

## **Data Ethics**

### **Ética e responsabilidade**
- **Objetivo**: garantir que o uso de algoritmos e informações siga **princípios** de justiça, transparência, responsabilidade e respeito aos direitos fundamentais. Envolve **prevenir** abusos, discriminações e usos indevidos de dados pessoais

### Viés algorítmico (*Algorithmic Bias*)
- Ocorre quando modelos de IA produzem **resultados injustos** ou **discriminatórios**
   - Dados de treinamento enviesados
   - Representação desbalanceada de grupos
   - Escolhas inadequadas de métricas ou hiperparâmetros
   - Inferências estatísticas incorretas
- Tipos comuns:
   - Viés histórico
   - Viés de representação
   - Viés de medição
   - Viés de seleção
- Mitigação:
   - Curadoria de dados
   - Rebalanceamento
   - Análise de métrica de *fairness*
   - Auditoria algorítmica e testes de impacto

### *Fairness*
-  Conjunto de métricas e técnicas usados para garantir que modelos tratem indivíduos e grupos de forma justa
- **Métricas**:
   - ***Demographic Parity***
   - ***Equal Opportunity***
   - ***Equalized odds***
- **Técnicas**:
   - **Pré-processamento** (reamostragem, correção de atributos sensíveis)
   - **In-processamento** (uso de penalidades de *fairness* na função de perda)
   - **Pós-processamento** (ajuste de decisões)

### **Privacidade diferencial** (*Differential Privacy*)
- **Técnica matemática** para garantir que a inclusão ou exclusão de um indivíduo nos dados não afete significativamente o resultado das análises
   - Adiciona “ruído controlado” para proteger a privacidade individual, controlado por um parâmetro $\epsilon$ (orçamento de privacidade), que mede o nível de privacidade

### **Governança ética de algoritmos**
- Princípios:
   - **Transparência**
   - **Auditabilidade**
   - **Explicabilidade** (XAI)
   - **Segurança**
   - **Responsabilidade**
- Mecanismos:
   - Comitês de Ética
   - Auditorias independentes
   - Documentação de modelos (modelo cards / *datasheets for datasets*)
   - Monitoramento
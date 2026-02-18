![IA - História](/marcelo-d3v/documentation/blob/main/imgs/IA_historia.png)
## *Machine Learning* (Aprendizado de Máquina)
- **Aprendizado Supervisionado**
   - **Classificação**: variáveis qualitativas
      - Nominal
      - Ordinal
   - **Regressão**: variáveis quantitativas
      - Discreta
      - Contínua
- **Aprendizado Não Supervisionado**
   - Agrupamento (*clustering*)
      - K-Means
      - DBSCAN
      - Hierarchical Clustering
      - Mean Shift
      - Gaussian Mixture Models (GMM)
   - Redução de dimensionalidade
       - PCA (Principal Component Analysis)
       - t-SNE (t-Distributed Stochastic Neighbor Embedding)
       - UMAP (Uniform Manifold Approximation and Projection)
       - Autoencoders (quando usados para compressão)
   - Regras de associação
       - Apriori
       - FP-Growth
       - Eclat
   - Detecção de anomalias (*outliers*)
       - Isolation Forest
       - One-Class SVM
       - Local Outlier Factor (LOF)
       - Elliptic Envelope
- **Aprendizado Semissupervisionado**
   - Label Propagation
   - Self-training
   - Co-training
   - Graph-based methods
- **Aprendizado Por Reforço**
   - Q-Learning
   - SARSA
   - Deep Q-Networks (DQN)
   - Policy Gradient
   - Proximal Policy Optimization (PPO)
   - Actor-Critic Methods

## Redes Neurais & Deep Learning
- **Deep Learning** é um ramo de *Machine Learning* que utiliza **redes neurais profundas** para resolver problemas complexos. Funciona através do **Aprendizado de Representações**, pelo qual se extraem as características mais relevantes dos atributos (*features*) dos dados. **Redes profundas** têm várias camadas ocultas que constroem **hierarquias de aprendizado**, com camadas iniciais aprendendo conceitos básicos e camadas profundas formando representações abstratas e complexas.<br>
- **Perceptron**: unidade básica de processamento em uma rede neural, similar a um neurônio artificial
- Arquiteturas de Redes Neurais
   - **FFNN** (*Feed-Forward Neural Network*)
     - MLP (*Multi-Layer Perceptron*)
     - CNN (*Convolutional Neural Network*)
     - RNN (*Recurrent Neural Network*) / LSTM (séries temporais, NLP)
- **Algoritmos**
   - Transformers (NLP moderno – BERT, GPT)
   - Autoencoders (representações latentes, compressão)
   - Embeddings (Word2Vec, GloVe, Node2Vec)
   - Contrastive Learning (SimCLR, MoCo)
   - Representation Learning em RL (features latentes para estados complexos)
## IA Generativa
- Modelos
   - Discriminativos: aprendem a probabilidade condicional
   - Generativos: aprendem a distribuição conjunta
- Arquiteturas
   - GANs (*Generative Adversarial Networks*)
   - Modelos de Difusão (*Stable Diffusion*, DALL-E 2)
   - VAEs (*Variational Autoencoders*)
   - Transformers generativos (GPT, BERT adaptado)
## PLN (Processamento de Linguagem Natural)
- **Fases do PLN**
   - Análise Lexical
   - Análise Sintática
   - Análise Semântica
   - Integração do Discurso
   - Análise Pragmática
- **Pré-processamento**
   - Tokenização
   - Remoção de *stop words* (presentes numa *stop list*)
   - Normalização
     - *Lemmatization*
     - *Stemming*
   - Etiquetagem morfossintática (*Part-Of-Speech* - POS) ou *tagging*
   - Remoção de pontuação
   - Remoção de números
   - Verificação e correção
   - Remoção de tags html
- **Extração de características**
   - Bag of words (BoW)
   - Term Frequency-Inverse Document Frequency (TF-IDF)
   - N-gram
   - One-hot encoding
   - Word embedding
   - GloVe (*Global Vectors for Wrod Representaion*)
- **Modelos de Linguagem**
   - N-gram
   - Transformer
   - Cabeça de Atenção
   - LLMs (*Large Language Models*)
   - RAG (*Retrieval-Augmented Generation*)

## *Federated Learning* (Aprendizado Federado)
- **Motivações** para o aprendizado federado (FL)
   - Privacidade dos dados (*Compliance*)
   - Redução do tráfego de rede
- **Conceitos básicos**
   - **Cliente** (*Client*), **Servidor Coordenador** (*Central Server*)
   - **Silos de dados**: coleção de dados acessível apenas a um grupo restrito dentro da organização, sem integração ou interoperabilidade com outros sistemas ou áreas
   - **Non-IID**: Dados não independentes e não idênticos (distribuídos de forma desigual)
   - **Training Round** (rodada de treinamento):<br>
     1 - Inicialização: definição e distribuição do modelo global, configurado com hiperparâmetros básicos<br>
     2 - Treinamento local em vários clientes (*Local Training*)<br>
     3 - Agregação global (*Aggregation*) através do recebimento das atualizações<br>
     4 - Iteração: criação de um novo modelo global a ser redistribuído<br>
         **FedAvg**: Algoritmo de agregação (média ponderada dos hiperparâmetros)<br>
- **Tipos de Aprendizado Federado - FL**:
   - Aprendizado Vertical (VFL)
   - Aprendizado Horizontal (HFL)
   - Aprendizado entre dispositivos (*Cross-Device FL*)
   - Aprendizado entre silos/instituições (*Cross-Silo FL*)
- **Técnicas** voltadas à segurança e privacidade:
   - *Differential Privacy*
   - *Secure Aggregation*
   - Criptografia Homomórfica
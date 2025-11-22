# **Data Ethics**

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
-  Conjunto de técnicas e princípios usados para garantir que modelos tratem indivíduos e grupos de forma justa
- **Métricas**:
   - ***Demographic Parity***
   - ***Equal Opportunity***
   - ***Equalized odds***
- **Técnicas**:
   - Pré-processamento: reamostragem, correção de atributos sensíveis
   - In-processamento: uso de penalidades de *fairness* na função de perda
   - Pós-processamento: ajuste das saídas do modelo
### **Privacidade diferencial** (*Differential Privacy*)
- Técnica matemática para garantir que a inclusão ou exclusão de um indivíduo nos dados não afete significativamente o resultado das análises
   - Adiciona “ruído controlado” para proteger a privacidade individual, controlado por um parâmetro $\epsilon$ (orçamento de privacidade), que mede o nível de privacidade
### **Governança ética de algoritmos**
- Políticas, processos e estruturas para garantir que modelos sejam **transparentes**, **auditáveis**, **explicáveis**, **seguros** e **responsáveis**
   - Princípios de IA responsável
   - Comitês Éticos
   - Documentação de modelos (modelo card, datasheets for datasets)
   - Monitoramento e Auditoria
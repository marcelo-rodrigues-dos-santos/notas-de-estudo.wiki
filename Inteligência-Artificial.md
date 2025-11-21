## *Machine Learning* (Aprendizado de Máquina)

### FL - *Federated Learning* (Aprendizado Federado)
- Motivações para o "aprendizado federado"
   - Privacidade dos dados
   - Redução do tráfego de rede
- **Conceitos básicos**
   - **Cliente** (*Client*)
   - **Servidor Coordenador** (*Central Server* / *Aggregator*)
   - **Silo de dados**: coleção de dados acessível apenas a um grupo restrito dentro da organização, sem integração ou interoperabilidade com outros sistemas ou áreas
   - **Aprendizado descentralizado**: aprendizado distribuído com coordenação e retorno do modelo atualizado e não dos dados)
   - **Non-IID**: Dados não independentes e não idênticos (distribuídos de forma deseigual)
   - **Training Round** (rodada de treinamento): Ciclo local + envio + agregação<br>
     1 - Inicialização: definição e distribuição do modelo global, configurado com hiperparâmetros<br>
     2 - Treinamento local em vários clientes (*Local Training*)<br>
     3 - Envio das atualizações<br>
     4 - Iteração: Agregação (*Aggregation*) e criação de um novo modelo global a ser redistribuído<br>
         **FedAvg**: Algoritmo de agregação (média ponderada dos hiperparâmetros)<br>

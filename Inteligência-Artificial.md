## *Machine Learning* (Aprendizado de Máquina)

### *Federated Learning* (Aprendizado Federado)
- Motivações para o "aprendizado federado"
   - Privacidade dos dados
   - Redução do tráfego de rede
- Conceitos básicos
   - **Silo de dados**: coleção de dados acessível apenas a um grupo restrito dentro da organização, sem integração ou interoperabilidade com outros sistemas ou áreas
   - **Aprendizado descentralizado**: aprendizado distribuído com coordenação e retorno do modelo atualizado e não dos dados)
   - **Non-IID**: Dados distribuídos de forma desigual entre os clientes
   - **Training Round** (rodada de treinamento): Ciclo local + envio + agregação<br>
     1 - Distribuição do modelo global<br>
     2 - Treinamento local em vários clientes (*Local Training*)<br>
     3 - Envio das atualizações<br>
     4 - Agregação e criação de um novo modelo global (*Aggregation*)<br>
         <pre>**FedAvg**: Algoritmo de agregação (média ponderada dos parâmetros dos clientes)</pre><br>

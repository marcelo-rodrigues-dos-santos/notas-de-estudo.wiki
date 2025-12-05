## Nuvem (*Cloud Computing*)
- **Objetivos e vantagens**:
   - Escalabilidade, elasticidade, mobilidade, redução de custos e acesso a redes privadas de alto desempenho
   - **ISO/IEC 27017**: norma específica para segurança da informação na nuvem
- **Características**
   - Autoatendimento sob demanda
   - Amplo acesso à rede
   - Agrupamento de recursos
   - Elasticidade rápida
   - Serviço medido
- **Modelos de implantação**:
   - **Nuvem Pública**: provisionada para uso do público geral (*multitenancy* - compartilhamento de recursos físicos)
     - **Multi Cloud**: mais de um provedor de nuvem pública na mesma estrutura
   - **Nuvem Privada**: provisionada para uso exclusivo por uma única organização
   - **Nuvem Híbrida**: combina duas ou mais nuvens distintas
   - **Nuvem Comunitária**: utilizada por uma comunidade de usuários que compartilham preocupações compartilhadas
- **Modelos de serviço**:
   - **SaaS**: acesso sob demanda a software de aplicativo hospedado na nuvem e pronto para uso
     - **DaaS** (*Desktop as a Service*): maneira de fornecer ambientes de desktop virtuais completos aos usuários, incluindo sistemas operacionais, aplicações, arquivos e preferências do usuário na nuvem
   - **PaaS**: oferece ambiente de desenvolvimento e execução de aplicações, fornecendo bibliotecas, frameworks, serviços e outras ferramentas suportadas
     - **Serverless**: forma avançada do modelo PaaS, sendo considerado um **FaaS** (*Function as a Service*), que permite aos clientes executar código em resposta a eventos, com modelo de precificação pay-as-you-go (PAYG, pagando apenas pelos recusos usados)
   - **IaaS**: provisiona processamento, armazenamento, redes e outros recursos
- **Estratégias de Migração "7 Rs"**:
   - **Rehosting** (*lift-and-shift*)
   - **Replatforming** (*lift-and-optimize*)
   - **Refactoring** / **Rearchitecting**
   - **Repurchasing** (*drop and shop*)
   - **Retaining**
   - **Retiring**
   - **Relocating**

## DevOps e DevSecOps
- **Práticas DevOps**
   - Automação
   - Comunicação e colaboração
   - Monitoramento e registro em log
   - Ação centrada no cliente (*feedback*)
   - Microsserviços
   - CI/CD (*Continus Integration* / *Continuous Delivery*)
     - Pipeline (fluxo)
       - Obtenção do código-fonte
       - Compilação e *build*
       - Execução de testes
       - Geração de artefatos
       - Implantação
     - Pipeline (fases)
       - Componente
       - Subsistema
       - Sistema
       - Produção
   - IaC (*Infrastructure as Code*)
     - Declarativa: define o estado desejado do sistema
     - Imperativa: define os comandos específicos necessários para a configuração desejada
- **Práticas DevSecOps**
   - *Shift Left*
   - Rastreabilidade
   - Auditabilidade
   - Visibilidade

![DevOps](/marcelo-d3v/documentation/blob/main/imgs/devops.webp)

## *Edge Computing*
- **Conceito**: Arquitetura de processamento distribuído na borda da rede
- **Fog computing** (Computação em névoa): camada intermediária entre a nuvem (*cloud*) e a borda (*edge*)
- **Casos de uso**: IoT, IIoT, sensores industriais, veículos conectados, setor de energia e petróleo, monitores de saúde, telecomunicações e redes 5G (NFV, vRAN, MEC), CDNs e ambientes remotos e críicos
- **Características**/**vantagens**:
   - Latência ultra baixa
   - Maior segurança e conformidade
   - Resiliência e consistência
   - Interoperabilidade
   - Experiência do usuário
   - Redução de custos
- **Desvantagens/desafios**:
   - Complexidade de implantação
- **Fluxos de *workloads***:
   - ***Upstream***
     - Sentido: da fonte para o núcleo
     - Foco: coleta, filtragem, análise
     - Importância: eficiência, economia, triagem
   - ***Downstream***
     - Sentido: do núcelo para a fonte
     - Foco: entrega rápida
     - Importância: Experiência do usuário

## **SASE** (***Secure Access Service Edge***)
- **Conceito**: **Convergência** de rede e segurança em uma plataforma única na nuvem
- **Componentes**:
   - **SD-WAN** (*Software-Defined Wide Area Network*): É o componente de **rede** do SASE
     - Otimização e roteamento inteligente do tráfego
     - Conexões seguras entre filiais, usuários e nuvem
     - Redução de custos comparado a MPLS
     - Priorização de aplicações (QoS)
   - **FWaaS** (*Fire Wall as a Service*): Fire Wall moderno entregue pela nuvem
     - Regras de firewall centralizadas
     - Inspeção de pacotes
     - IPS/IDS (detecção e prevenção de intrusão)
     - Proteção contra ameaças avançadas
     - Políticas uniformes para todos os pontos de acesso
   - **CASB** (*Cloud Access Security Broker*): Controla e monitora o uso de aplicações em nuvem
     - Visibilidade de apps usadas na empresa (shadow IT)
     - Controle de acesso a aplicações SaaS
     - DLP para dados em nuvem
     - Políticas de segurança por usuário, local e dispositivo
   - **ZTNA** (*Zero Trust Network Access*): Substituto moderno das VPNs tradicionais
     - Acesso com o princípio “nunca confie, sempre verifique”
     - Conexão apenas a recursos específicos (não toda a rede)
     - Autenticação contínua
     - Avaliação de contexto (usuário, dispositivo, localização, risco)
   - **SWG** (*Secure Web Gateway*): Camada de proteção para navegação web
     - Filtragem de URLs
     - Bloqueio de sites maliciosos
     - Inspeção de tráfego HTTPS
     - Proteção contra malware na web
     - Políticas de acesso por categorias

![Sase](/marcelo-d3v/documentation/blob/main/imgs/sase.png)

## Observabilidade e Monitoramento
- **Os 3 Pilares**
   - **Métricas** = **Valores numéricos** que variam com o tempo (ex.: CPU, memória, requisições/seg)
   - **Logs** = **Registros** textuais e **estruturados** de eventos
   - **Traces** = **Rastreamento** de uma requisição de **ponta a ponta** (*end-to-end*) entre serviços e componentes
- **Protocolos**
   - **SNMP** = Monitoramento de equipamentos de rede
     - **Manager** – servidor de monitoramento.
     - **Agent** – dispositivo monitorado.
     - **MIB** (Management Information Base) – base de objetos gerenciados.
     - **Versões**:
        - v1 – básica, insegura
        - V2c – performance melhor, ainda insegura (community strings)
        - v3 – adiciona autenticação e criptografia (mais segura)
     - **Comunicação**:
        - Polling: GET, GET-NEXT, GET-BULK
        - Notificações: TRAP (não confirmado), INFORM (confirmado)
   - **NetFlow**/**sFlow**/**IPFix** = Monitoramento de fluxos de tráfego
   - **ICMP** = Monitoramento de disponibilidade e latência (ping, tracerout)
   - **WMI**/**WinRM** = Monitoramento remoto de máquinas Windows
   - **Syslog** = Registro centralizado de logs (porta **514/UDP**)
- **Ferramentas**
   - **Prometheus** = Coletor de métricas por **pull** (*scraping*), *time series*, **PromQL**, exporters, alertmanager
   - **Grafana** = *Dashboards* multiplataforma para visualização (métricas, logs e traces)
   - **Elastic Stack** = Manipulação centralizada de *logs* e métricas em **tempo real**
   - **Loki** = Agregação eficiente e econômica de *logs*. Indexa apenas os **metadados** dos *logs*, chamados de ***labels***
   - **Jaeger/Zipkin** = Tracing distribuído
   - **OpenTelemetry** = **Padrão aberto** para coleta de dados de **telemetria** (métricas, logs e traces), usa o protocolo **OTLP**
- **Monitoramento de Performance de Aplicações - APM**
   - Monitorar internamente a aplicação, desde o código até a infraestrutura
   - **Funcionalidades**:
     - Tempo de resposta por endpoint
     - Rastreamento de transações
     - Monitoramento de queries SQL
     - Distributed tracing
     - Uso de CPU/memória por processo
     - Detecção de gargalos no código
     - Mapa de dependências
     - Erros e exceções 
   - **Ferramentas APM**:
     - New Relic
     - Dynatrace
     - Datadog APM
     - AppDynamics
     - Elastic APM
- **Métricas de SLI/SLO**
   - **SLI** (*Service Level Indicator*) = É uma **métrica** quantitativa que mede um aspecto específico da qualidade do serviço
   - **SLO** (*Service Level Object*) = É a **meta** ou o valor-alvo definido para um ou mais SLIs durante um período específico
- **Alerting inteligente**
   - Monitoramento avançado (baseado em **SLO**) que utiliza **automação**, **aprendizado de máquina** (ML) e **inteligência artificial** (IA) para reduzir o "ruído" de alertas irrelevantes, focar no impacto real ao usuário e prever problemas proativamente
     - Taxa de erro, tendências (algoritmos), limiares dinâmicos, SLOs, anomalias detectadas por IA

## FinOps
- **Fases**: **Informar**, **Otimizar**, **Operar**

| FASE | OBJETIVO | PRÁTICAS |
| --- | --- | --- |
| 1) Informar | Obter **visibilidade** total sobre os gastos | Alocação de Custos (Tagging/Marcação), Monitoramento em Tempo Real do consumo, Análise de Drivers de Custo (o que está gastando) |
| 2) Otimizar | Reduzir o **desperdício** e maximizar o **retorno** sobre o investimento (ROI) | Otimização de Recursos (redimensionamento de máquinas), Uso de Instâncias Reservadas (RIs) e Compromissos de Uso (CUDs), Eliminação de recursos ociosos |
| 3) Operar | Integrar a gestão de custos no fluxo de trabalho diário (DevOps/MLOps) | Estabelecimento de Orçamentos e Alertas, Implementação de Governança e automação de políticas de otimização, Práticas de Showback/Chargeback |

- **Gestão Financeira de ambientes cloud**
- **Otimização de custos**
- **Chargeback**
- **Showback**
- **Ferramentas de CCM (*Cloud Cost Management*)**
- **Práticas de Governança Financeira em Nuvem**
   - Alocação de Custos
     - **Tagging**: Uso de metadados (*tags*) nos recursos de *cloud* para identificar a qual time, projeto, centro de custo ou ambiente (Dev, Homologação, Prod) o custo pertence
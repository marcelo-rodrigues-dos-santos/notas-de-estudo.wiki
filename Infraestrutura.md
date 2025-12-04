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
- **3 pilares** da observabilidade:
   - **Métricas**: Valores **numéricos** que variam com o tempo (ex.: CPU, memória, requisições/seg)
   - **Logs**: **Registros** textuais e **estruturados** de eventos
   - **Traces**: **rastreamento** de uma requisição de **ponta a ponta** (*end-to-end*) entre serviços e componentes

- **Protocolos**:
   - Monitoramento de equipamentos de rede:
     - **SNMP** (*Simple Network Management Protocol*)
   - Monitoramento de fluxos de tráfego:
     - **NetFlow**, **sFlow**, **IPFix**
   - Monitoramento de disponibilidade e latência:
     - **ICMP** (*Internet Control Message Protocol*): ping, tracerout
   - Monitoramento remoto de máquinas Windows:
     - WMI / WinRM
   - Registro centralizado de logs:
     - **Syslog**

- **Ferramentas**:
   - Prometheus, CloudWatch, Datadog Metric
   - Elastic Stack, Loki
   - OpenTelemetry, Jaeger, Zipkin
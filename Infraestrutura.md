# Nuvem (*Cloud Computing*)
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

# DevOps e DevSecOps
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

# Borda (*Edge Computing*)
- **Conceito**: Arquitetura de processamento distribuído na borda de rede
- **Fog computing** (Computação em névoa): camada intermediária entre a nuvem (*cloud*) e a borda (*edge*)

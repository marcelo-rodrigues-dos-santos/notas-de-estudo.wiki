## Princípios e Conceitos e Princípios de Segurança da Informação
- **Princípios**:
   - | Autenticidade | Confidencialidade | Integridade | Disponibilidade | Irretratabilidade |
- **Conceitos**:
   - **Vulnerabilidade**: falha ou fraqueza em um sistema que pode ser explorada por ameaças para comprometer a segurança da informação
   - **Falha**: incidente onde as medidas de segurança falharam em proteger as informações de ameaças
   - **Ameaça**: é qualquer indicação, circunstância ou evento com potencial de causar dano ou perda
   - **Risco**: é a combinação da probabilidade de um evento e seu impacto
   - **Incidente**: evento inesperado com probabilidade de ameaçar a segurança da informação; ocorre quando uma vulnerabilidade é explorada
   - **Ataque**: <br>
     - **Ataque ativo**: modifica ativos do sistema ou afetar sua operação
     - **Ataque passivo**: descobre ou faz uso de informações do sistema, mas não afeta ativos do sistema. Ou seja, esse tipo de ataque consiste em bisbilhotar ou monitorar transmissões <br>
   - **Privacy by Design** → privacidade desde a concepção e em todo o ciclo de vida do projeto
   - **Privacy by Default** → privacidade automática, no mais alto grau, já configurada por padrão sem depender do usuário

## Tipologia de Ataques
- **Ataques em Redes**

| ATAQUES | DESCRIÇÃO | MEDIDAS |
| --- | --- | --- |
| Sniffing | Interceptação de pacotes na rede (Wireshark, tcpdump) | Uso de HTTPS, SSH e VPN, redes comutadas e segmentação, monitoramento de interfaces em modo promíscuo |
| Port Scanning | Descoberta de portas e serviços (Nmap) | Firewalls stateful, IDS/IPS, Port Knocking, Redução da superfície de ataque |
| VLAN Hopping | O atacante tenta acessar VLANs indevidas | Desabilitar trunk automático (DTP), Pruning manual de VLANs, Portas de acesso fixas |
| ARP Spoofing | Ataque de **Man-in-the-Middle** (MITM) em redes LAN para onde vincula-se o MAC do atacante a um IP legítimo da rede | ARP estático, Port Security no switch, DHCP Snooping + Dynamic ARP Inspection |
| IP Spoofing | Falsificação de endereço de origem | Filtros *ingress* e *egress*, Antispoofing em firewalls e roteadores |
| DoS/DDoS | Sobrecarga de serviços | WAF e CDN antiDoS, Ratelimiting, Blackhole routing, Scrubbing centers |
| DHCP Starvation / Rogue DHCP | Esgotamento de IPs ou inserção de servidor DHCP falso | DHCP Snooping, Switches com proteção de portas |

- **Ataques em Aplicações**

| ATAQUES | DESCRIÇÃO | MEDIDAS |
| --- | --- | --- |
| SQL Injection | Inserção de comandos SQL maliciosos | Prepared statements (biding parameters), ORM, validação de entrada |
| XSS (Cross-Site Scripting) | Inserir scripts maliciosos no navegador | Outputing encoding, Content Secury Policy (CSP), Sanitização de entradas |
| CSRF (Cross-Site Request Forgery) | Induz a vítima a enviar requisições indesejadas | Tokens CSRF, Cookies SameSite, Confirmação de ações críticas |
| SSRF (Server-Side Request Forgery) | Ataque onde o servidor faz requisições internas involuntárias | Bloquear acesso ao 127.0.0.1, allowlists de URLs, WAF |
| Broken Authentication | Erros de autenticação → sequestro de contas | MFA, senhas fortes, controle de sessão, rotação de tokens |
| Directory Traversal | Acessar arquivos do sistema via manipulação de caminhos | Sanitizar caminhos, isolar diretórios, privilégios mínimos no servidor |
| Command Injection | Execução de comandos no sistema operacional | Evitar chamadas diretas ao Shell, Executar serviços com privilégios mínimos |
| File Upload Atacks | Envio de arquivos maliciosos | Verificação de conteúdo (MIME), Armazenar arquivos fora do webroot, Extensões restritas |

- **Ataques Avançados**

| ATAQUES | DESCRIÇÃO | MEDIDAS |
| --- | --- | --- |
| MITM (Man In The Middle) | Interceptação e alteração de tráfego | TLS/HTTPS, Certificados válidos, HSTS |
| Phishing / Spear Phishing | Engenharia social para roubo de dados | Treinamento de usuários, Antispam, DMARC, DKIM, SPF |
| Ransomware | Criptografa dados e exige resgate | Backups, EDR/XDR, Segmentação de rede, Patching constante |
| APT (Advanced Persistent Threat) | Ataques avançados e persistentes, geralmente de grupos organizados | SOC 24/7, Threat Hunting, Zero Trust, Monitoramento contínuo |

## ABNT ISO/IEC 27001 (requisitos para um Sistema de Gestão de Segurança da Informação)
- **Cláusulas**
   - Contexto da Organização
   - Liderança
   - Planejamento
   - Apoio
   - Operação
   - Avaliação de Desempenho
   - Melhoria
- **Controles da Segurança da Informação**
   - Controles **organizacionais**: Relacionados a políticas, processos e governança.
   - Controles **de pessoas**: Focados em pessoas e sua conscientização sobre segurança.
   - Controles **físicos**:  Envolvem proteção de infraestrutura e ambiente físico.
   - Controles **tecnológicos**: Relacionados a medidas técnicas, como criptografia e firewalls.

![Controles de Segurança da Informação](/marcelo-d3v/documentation/blob/main/imgs/controles_seguranca_informacao.png)

## ISO 22301 (Gestão de Continuidade do Negócio)
1. **Processo de Gestão de Continuidade**
   - Documento que define diretrizes, responsabilidades e objetivos do programa de continuidade
2. **Análise de Impacto no Negócio** (BIA – *Business Impact Analysis*)
   - Identificação de Atividades Críticas
   - Avaliação de Impactos
   - Determinação de Requisitos de Continuidade:
     - MTPD: tempo máximo tolerável de indisponibilidade
     - RTO (Recovery Time Objective): tempo máximo tolerável para recuperação das atividades críticas
     - RPO (Recovery Point Objective): tempo máximo de perda de dados em uma interrupção
     - Requisitos de Recursos: Identificar recursos necessários para a continuidade (tecnológicos, humanos, financeiros)
   - Avaliação de Riscos (ISO 27005)
3. **Estratégias de Continuidade**
   - Redundância de sistemas
   - Sites alternativos (quente, morno, frio)
   - Backup e replicação
   - Substituição de fornecedores
   - Trabalho remoto emergencial
4. **Planos de Continuidade do Negócio** (PCN)
   - Plano de Prevenção de Incidentes (PVI)
   - Plano de Administração de Crises (PAC)
   - Plano de Recuperação de Desastres (PRD)
   - Plano de Comunicação (PC)
   - Plano de Continuidade Operacional (PCO)
5. **Testes, Exercícios e Simulações**
   - Teste de mesa
   - Simulação parcial
   - Simulação completa
   - Teste técnico (ex.: failover)
6. **Melhoria Contínua**

![ISO 22301](/marcelo-d3v/documentation/blob/main/imgs/ISO_22301.png)

![Benefícios GCN](/marcelo-d3v/documentation/blob/main/imgs/beneficios_GCN.png)

## ABNT ISO/IEC 27005 (Gestão de Riscos)
- Ciclos:
   - Estratégico
   - Operacional
- Processos:
   - **Definição do contexto**
     - Objetivos do SGSI
     - Escopo
     - Critérios de risco
     - Ambiente interno e externo
   - **Processo de avaliação de riscos da segurança da informação**
     - **Identificação dos riscos**
       - Abordagem baseada em **eventos**: identificação de **cenários estratégicos**
       - Abordagem baseada em **ativos**: identificação de **cenários operacionais**
         - Identificação de ativos, ameaças, vulnerabilidades, controles existentes e impactos
     - **Análise dos riscos**
       - Abordagens: **qualitativa**, **quantitativa** ou **semi-quantitativa** (híbrida)
       - Determinação: probabilidade x impacto
     - **Avaliação dos riscos**
       - Comparação: riscos analisados x critérios definidos
       - Determinação: riscos aceitáveis x riscos que exigem tratamento
   - **Tratamento do risco de segurança da informação**
     - Evitar (descontinuar)
     - Modificar (mitigar)
     - Reter (aceitar)
     - Compartilhar (terceirizar)
   - **Aceitação do risco de segurança da informação**
   - **Comunicação e consulta do risco de segurança da informação**
   - **Monitoramento e análise crítica de riscos de segurança da informação**

![ISO 27005](/marcelo-d3v/documentation/blob/main/imgs/iso27005.webp)

## Gestão de Identidade e Acesso - IAM
- Princípios
   - Menor privilégio
   - Separação de funções (controle dual)
   - Responsabilidade e rastreabilidade
   - *Just-In-Time Access*
- Conceitos
   - **Identidade**: conjunto de atributos que distinguem um usuário
   - **Identificação**: processo de apresentar-se ao sistema
   - **Autenticação**: verifica se a identidade é verdadeira
   - **Autorização**: define o que o usuário pode fazer
   - **Auditoria**: registro das ações realizadas pelos usuários
   - **Token de acesso**: objeto que permite acesso controlado
   - **SSO** (*Single Sign-On*): login único para múltiplos sistemas
   - **Provimento**: criação/atribuição de contas e acessos
   - **Desprovimento**: revogação de acessos
- Modelos
   - **DAC**: Controle de Acesso Discricionário
   - **MAC**: Controle de Acesso Obrigatório
   - **ABAC**: Controle de Acesso Baseado em atributos
   - **RBAC**: Controle de Acesso Baseado em funções/papéis
      - RBAC 0: Modelo básico com definição de papéis e permissões para usuários
      - RBAC 1: Adiciona hierarquias de papéis, permitindo que papéis herdem permissões
      - RBAC 2: Introduz restrições e relacionamentos dinâmicos baseados em eventos
      - RBAC 3: Combina hierarquias e restrições dos níveis RBAC 1 e 2
- Mecanismos
   - **ACLs** (*Access Control List*): baseado em listas de permissão
   - **Firewall**: baseado em regras da rede
   - **Sistemas IAM** (Active Directory, Azure AD, Okta): gerenciam identidade, autenticações e permissões
   - **Autenticação Multifator** (MFA): algo que você sabe, que você tem e/ou o que você é
- Tecnologias e protocolos
   - **NAC** (*Network Access Control*)
     - Implementações: *Agent-Based* (instalação de software no endpoint) e *Agent-less* (uso de protocolos de rede(SNMP ou SSH) e sem instalção de software)
   - LDAP, RADIUS e TACACS, Kerberos, OAuth 2.0/OpenID Connect, SAML, Keycloack

## Identificação, Análise e Correção de "Vulnerabilidades"
- Identificação
   - Inventário de ativos
     - CMDB - *Configuration Management Database*
   - Escaneamento/varredura
     - Scanners de vulnerabilidade - Nessus, Qualys, OpenVAS
   - Testes de penetração
     - Metasploit, Burb Suite
   - SAST/DAST
- Análise
   - Classificação de vulnerabilidades
   - Existência de *exploits* conhecidos
   - Exposição do ativo (interno, externo, crítico)
   - Avaliação dos riscos: probabilidade x impacto, priorização
- Correção
   - Aplicação de *patches*
   - *Hardening*

## Arquitetura "Zero Trust" (NIST 800-207)
- **Conceito fundamental**: "*Never Trust, Always Verify*"
- **Princípios**: <br>
   - Verificação Explícita (*Explicitly Verify*)<br>
   - Acesso de Privilégio Mínimo (*Least Privilege Access*)<br>
   - Assumir Violação (*Assume Breach*)<br>
- **Componentes**:<br>
   - *Policy Engine* (PE): é o "cérebro" do Zero Trust (ZT), que avalia e decide se o acesso deve ser ou não concedido<br>
   - *Policy Administrator* (PA): gerencia, distribui e atualiza a política para o PE<br>
   - *Policy Enforcement Point* (PEP): age como um gateway ou proxy de acesso que inspeciona o tráfego e aplica as decisões (permitir/negar) recebidas do Policy Engine<br>
   - *Policy Informationa Point* (PIP) ou *Data Source* (DA): fornece os dados contextuais necessários para o PE tomar decisões informadas e dinâmicas<br>
- **Tecnologias / práticas**:<br>
   - Microssegmentação da rede
   - *Zero Trust Network Access* (ZTNA)
   - Monitoramento Contínuo em Tempo Real
   - Autenticação Multifator (MFA)
   - mTLS
   - Gerenciamento de Identidade, Credencial e Acesso (ICAM)<br><br>
![Arquitetura Zero Trust](/marcelo-d3v/documentation/blob/main/imgs/zerotrust.png)

## Monitoramento de Comportamento em Redes (NBA - *Network Behavior Analysis*)
- **Conceitos fundamentais**:
   - **Linha de Base** (*Baseline*): **padrão normal de comportamento** (volume de tráfego, tipos de protocolo, conexões mais frequentes, horários de pico, etc.) para a rede. É o ponto de referência para identificar anomalias
   - **Anomalia**: qualquer desvio significativo da linha de base estabelecida. É um indicador primário de possível atividade maliciosa (ex: picos de tráfego incomuns, uso de portas atípicas, comunicação com IPs suspeitos)
   - **Análise de Fluxo** (*Flow Analysis*): monitoramento e registro dos **metadados** das conversações de rede (quem falou com quem, quando, por quanto tempo, volume de dados, etc.), em vez do conteúdo completo dos pacotes. É mais escalável para grandes redes. Tecnologias como *NetFlow*, *IPFIX* e *sFlow* são amplamente utilizadas
   - **Análise de Comportamento de Usuário e Entidade - UEBA** (*User and Entity Behavir Analytics*): estabelece uma linha de base do comportamento normal de usuários e dispositivos para identificar desvios sutis que possam indicar ameaças internas ou contas comprometidas
   - **DPI** (*Deep Packet Inspection*): a técnica de examinar o **conteúdo** (*payload*) e os cabeçalhos dos pacotes de dados, indo além da simples análise de cabeçalhos IP e de transporte. Essencial para identificar aplicações, malware e padrões de ataque
   - **SIEM** (*Security Information and Event Management*): sistema que centraliza dados de **logs** e **eventos** de segurança de diversos dispositivos de rede e sistemas operacionais
   - **Detecção Baseada em Assinatura** (*Signature-based Detection*): identifica ameaças comparando o tráfego com um banco de dados de padrões de ataque conhecidos (assinaturas). Rápido, mas ineficaz contra ameaças *zero-day*
   - **Detecção Baseada em Comportamento** (*Behavior-based Detection*): identifica ameaças procurando por **desvios da normalidade** (anomalias). Eficaz contra ataques desconhecidos (*zero-day*), pois foca no o que está acontecendo, e não no como
- **Protocolos e formatos de dados para análise de fluxo**:
   - **NetFlow** (Cisco): padrão original e amplamente adotado para coletar e exportar metadados de fluxo de rede a partir de roteadores e switches
   - **IPFIX** (*IP Flow Information Export*): padrão IETF baseado no NetFlow v9, destinado a ser o padrão universal para exportação de informações de fluxo
   - **sFlow**: protocolo alternativo ao NetFlow/IPFIX, baseado em amostragem (coleta uma fração do tráfego) para maior escalabilidade e menor impacto no desempenho do equipamento
- **Ferramentas de coleta e análise**:
   - **Sensores de rede** (*Probes*): dispositivos ou softwares que capturam o tráfego em pontos estratégicos da rede (utilizando SPAN/Mirror Ports ou TAPs - Test Access Points) para análise
   - **Analisadores de Protocolo** (*Packet Sniffers*): ferramentas como **Wireshark** ou **tcpdump** que capturam e decodificam pacotes individuais para análise manual ou detalhada
   - **IDS** (*Intrusion Detection System*): detecção e alerta de intrusão (*modo passivo*). Pode ser baseado em assinatura ou comportamento (anomalia)
   - **IPS** (*Intrusion Prevention System*): similar ao IDS, mas com a capacidade de tomar ações (*modo ativo*) para bloquear o tráfego malicioso em tempo real (ex: fechar a conexão, bloquear o IP de origem)
- **Ferramentas de monitoramento de desempenho e gerenciamento**:
   - **SNMP** (*Simple Network Management Protocol*): protocolo fundamental para gerenciamento e monitoramento. Permite a coleta de métricas (utilização de CPU/Memória, tráfego de interface, status de portas) de dispositivos de rede por meio de um Agente e um Gerenciador (utilizando a **MIB** - *Management Information Base*)
   - **Zabbix**, **Nagios**, **PRTG**: ferramentas populares que utilizam SNMP, ICMP (Ping) e outras técnicas para monitorar a saúde e o desempenho dos ativos de TI<br>

## Controles de Segurança do CIS v8
- ***Implementation Groups***:
   - **IG1**: Controles Essenciais (implementação básica - 56 medidas), chamado também de *Basic Cyber Hygiene*
   - **IG2**: Controles Avançados (proteção aprimorada - 74 medidas)
   - **IG3**: Controles de Segurança para Empresas Críticas (23 medidas)

| CONTROLE | DESCRIÇÃO |
| --- | --- |
| 1) Inventário e Controle de Ativos Corporativos | Identificar e gerenciar todos os dispositivos conectados à rede |
| 2) Inventário e Controle de Ativos de Software| Identificar e gerenciar todos os softwares aprovados e instalados |
| 3) Proteção de Dados | Implementar processos e ferramentas para proteger dados sensíveis |
| 4) Configuração Segura de Ativos Corporativos e Software | Estabelecer e manter configurações seguras (*hardening*) |
| 5) Gestão de Contas | Gerenciar o ciclo de vida e a segurança de contas de usuários e serviços |
| 6) Gestão de Controle de Acesso | Usar o princípio do privilégio mínimo para acesso a sistemas e dados |
| 7) Gestão Contínua de Vulnerabilidades | Identificar, priorizar e remediar vulnerabilidades de forma contínua |
| 8) Gestão de Logs de Auditoria | Coletar analisar e reter logs para detectar, investigar e recuperar-se de incidentes |
| 9) Proteções de E-mail e Navegador Web | Implementar controles para minimizar riscos de e-mail e navegação |
| 10) Defesas Contra Malware | Prevenir, detectar e remediar a atividade de malware |
| 11) Recuperação de Dados | Estabelecer e manter processos de backup para garantir a recuperação de dados críticos |
| 12) Gestão da Infraestrutura de Rede | Estabelecer, implementar e gerenciar dispositivos de rede ativamente |
| 13) Monitoramento e Defesa da Rede | Implementar sistemas de defesa e monitoramento de rede (IDS/IPS/DLP) |
| 14) Conscientização sobre Segurança e Treinamento de Competências | Treinar o pessoal para reconhecer e evitar ataques cibernéticos |
| 15) Gestão de Provedor de Serviços | Avaliar e gerenciar os riscos de segurança introduzidos por provedores terceirizados (nuvem, SaaS) |
| 16) Segurança de Aplicações | Gerenciar a segurança do ciclo de vida de desenvolvimento de aplicações (DevSecOps) |
| 17) Gestão de Respostas a Incidentes | Desenvolver e manter um plano de resposta a incidentes |
| 18) Testes de Invasão (*Penetration Testing*) | Realizar testes de segurança periódicos contra os ativos críticos |

## Gerenciamento, análise e correlacionamento de *logs* e *eventos*
O objetivo principal do **SIEM** (*Security Information and Event Management*) é centralizar **dados**, fornecer visibilidade em **tempo real** e permitir a detecção proativa de ameaças complexas por meio da **correlação**. Fornece dois resultados principais: **relatórios** e **alertas**.
- Etapas do SIEM:
  - Coleta e Agregação
  - Normalização
  - Análise e Correlação
  - Alerta e Notificação
  - Retenção e Análise Forense

![SIEM](/marcelo-d3v/documentation/blob/main/imgs/siem.png)

## Data Loss Prevention (DLP)
- **Definição**: solução integrada que usa **classificação avançada** para proteger **dados sensíveis** ou **confidenciais**
- **Conceitos**:
   - Dados sensíveis (**PII**: Informação de Identificação Pessoal)
   - Classificação dos dados: **público**, **confidencial**, **restrito**
- **Tipos de perda de dados**:
   - **Violação de dados**: incidente que resulte em acesso não autorizados a informações sensíveis ou confidenciais
   - **Vazamento de dados** (*Data Leak*): exposição acidental de dados
   - **Exfiltração de dados** (*Data Exfiltration*): roubo ou transferência não autorizada
- **Dados em repouso** (*Data at Reset*)
   - Função: descobrir dados sensíveis não classificados ou armazenados inadequadamente
   - Tecnologia: scanners de conteúdo que analisam o armazenamento em busca de padrões
- **Dados em trânsito** (*Data in Motion*)
   - Função: previne a saída de dados confidenciais da rede
   - Tecnologia: instalada em *gateways* para inspecionar pacotes de dados e bloquear/redirecionar comunicações que violem as políticas
- **Dados em uso** (*Data in Use*)
   - Função: controla a interação do usuário com os dados sensíveis
     - Ex.: impede cópia para USB, impressão, captura de tela, colagem em aplicações não autorizadas
   - Tecnologia: agentes instalados nos dispositivos dos usuários
- **Tipos de implementação de DLP**:
   - **DLP de rede**
   - **DLP de endpoint**
   - **DLP na nuvem**

## Segurança de *Endpoints*
- **Conceitos tradicionais**:
   - Antivírus, Antimalware, Antispayware, Firewall de Host, Controle de Dispositivos, Patch Management
- **EDR** (*Endpoint Detection and Response*)
Evolução da segurança tradicional → foco em **detecção avançada**, **telemetria** e **resposta ativa**
   - **Caraterísticas e funcionalidades**
     - Coleta contínua de eventos (*Continuous Monitoring*)
     - Análise comportamental
     - Detecção de ataques modernos (*Zero-day*, *Fileless malware*, *Ransonware*)
       - *Analytics*, IA, correlação de evento
     - Telemetria enviada a servidor central
     - Resposta automatizada (isolamento de máquina, finalização de processos maliciosos, quarentena de arquivos)
     - Investigação forense (*timeline*, visualização da cadeia de ataque)
   - **Benefícios**
     - Redução de tempo de detecção (MTTD)
     - Resposta automatizada (MTTR)
     - Ampla visibilidade de endpoints
- **XDR** (*Extended Detection and Response*)
Integra **múltiplas camadas** de segurança além dos endpoints
   - **Fontes integradas**:
     - EDR (endpoints)
     - NDR (rede)
     - SIEM / Logs
     - E-mail security
     - **Cloud security**
   - **Características e funcionalidades avançadas**:
     - Telemetria unificada e correlacionada
     - Plataforma única cpm visão holística
     - Resposta coordenada (bloqueio de conta, política de rede, contenção de máquina, bloqueio de e-mail malicioso)
     - Investigações centralizadas e análises avançadas + IA
     - Detecção baseada em contexto global

![EDR XDR](/marcelo-d3v/documentation/blob/main/imgs/antivirus_EDR_XDR.webp)

## Técnicas de testes de segurança em aplicações e sistemas
- **SAST** (*Static Application Security Testing*)
   - Analisar o código-fonte de forma estática (**sem executá-lo**) para identificar vulnerabilidades e padrões de codificação inseguros
- **DAST** (*Dynamic Application Security Testing*)
   - Testar o sistema ou aplicação em **tempo de execução**, simulando ataques de fora (como um invasor). Analisa a resposta da aplicação a entradas maliciosas
- **SCA** (*Software Composition Analysis*)
   - Analisar o uso de componentes de código aberto (bibliotecas de terceiros) para verificar vulnerabilidades conhecidas e problemas de licença
- **Penetration Test** (*Pentest*)
   - Simular um ataque real por um profissional (*pentester*)

## Infraestrutura de Chaves Públicas (PKI) & Certificação Digital
- **Componentes**
   - **Autoridade Certificadora Raiz** (AC-Raiz)
     - ITI: Credencia e audita as demais entidades
   - **Autoridades Certificadoras** (AC)
     - Emitem, renovam e revogam certificados
   - **Autoridades de Registro** (AR)
     - Fazem a identificação presencial ou remota do titular
   - **Autoridades de Carimbo do Tempo** (ACT)
     - Garantem a data e hora exata de uma assinatura digital
- **Certificação Digital**
   - Baseado em **criptografia assimétrica** (chave pública + chave privada)
     - Permite autenticação, assinatura digital, sigilo e não repúdio
   - Tipos:
     - A1 (armazenado em software - validade: **1 ano**)
     - A3 (armazenado em hardware: **token USB**, **smartcard** ou **HSM** - validade: **até 5 anos**)
     - Série S (sigilo)
     - Série T (carimbo de tempo)
   - Assinatura Digital:
     - Utiliza a **chave privada** do titular para assinar documentos eletrônicos

## Segurança em Cloud-Native
- **Cloud Security Posture Management (CSPM)**
   - Ferramentas e práticas para avaliar e corrigir **configurações de segurança** e ***compliance***
     - Detecção de misconfigurations
     - Verificação contínua de conformidade (CIS, NIST, ISO)
     - Alertas de exposição pública
     - Recomendações de correção
- **Cloud Workload Protection Platform (CWPP)**
   - Plataforma voltada à proteção das **cargas de trabalho** executadas na nuvem
     - Detecção de malware
     - Controle de integridade
     - Análise de comportamento
     - Proteção em tempo de execução (*runtime protection*)
- **Cloud Native Application Protection Platform (CNAPP)**
   - Plataforma integrada que consolida **CSPM** + **CWPP** + outras camadas de segurança *cloud-native*
     - CIEM (Gestão de identidades cloud)
     - Segurança de **containers** e **Kubernetes**
     - Segurança de **pipeline** (*shift-left*)

## Segurança em IA
- **AI/ML Security**
   - Proteção de dados de treinamento, modelos, *pipelines* e inferência em produção
- **Ataques adversariais** (alterações sutis nos *inputs*)
   - **Evasion attacks**: ataque na fase de inferência
   - **Adversarial examples**: pequenas perturbações nos inputs
   - **Targeted** vs. **untargeted attacks**
- **Manipulação de modelos**
   - **Model Poisoning**
     - Injeção de dados maliciosos no treinamento
   - **Backdoor/Trojan attacks**
     - Comportamento malicioso é ativado por gatilho específico
   - **Model Stealing**
     - Roubo do modelo
- **Riscos específicos de IA**
   - Ataques relacionados a dados
     - **Data Poisoning**: Inserção de dados enviesados ou maliciosos
     - **Label Flipping**: Alteração intencional dos rótulos
   - Perda de confiabilidade
   - Decisões injustas (bias)
   - Vazamento de dados sensíveis
   - Uso indevido do modelo
   - Ataques à explicabilidade
   - Ddegradação silenciosa (drift explorado)
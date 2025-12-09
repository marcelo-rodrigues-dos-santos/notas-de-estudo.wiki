## Segurança no Desenvolvimento (Secure SLDC)

- **Programação Segura**: Conjunto de práticas e técnicas usadas durante a codificação para prevenir que o software introduza vulnerabilidades conhecidas
- **Práticas de programação segura**
   - Princípios chave:
     - **Princípio do privilégio mínimo**: permissões necessárias apenas para realizar suas funções
     - **Defesa em profundidade**: utilizar múltiplas camadas de segurança
     - **Fail Securely (Falha segura)**: em caso de erro ou falha, o sistema deve entrar em um estado mais restritivo e seguro

- **Revisão de Código** (*Code Review*): Processo essencial onde desenvolvedores examinam o código de seus pares para identificar bugs, falhas lógicas e, crucialmente, vulnerabilidades de segurança antes que o código seja mesclado ao branch principal (branch principal)

- **Controles e Testes de Segurança para Aplicações Web**
   - **SAST** (*Static Application Security Testing*): análise **estática** (código-fonte)
   - **DAST** (*Dynamic Application Security Testing*): análise **dinâmica** (aplicação em execução)
   - **IAST** (*Interactive Application Security Testing*): combina SAST e DAST
   - **Pen Test** (Teste de Penetração): análise manual e exploratória

- **Controles e Testes de Segurança para Web Services**
   - **Autenticação e Autorização**: implementar o padrão **OAuth 2.0** e protocolos como **OIDC** (*OpenID Connect*).
   - **Rate Limiting** (Limite de Requisições): Prevenir abusos e ataques de Denial of Service (DoS) limitando o número de requisições que um cliente pode fazer em um período.
   - **Validação de Schema**: Garantir que as cargas de dados (JSON/XML) que entram e saem da API sigam exatamente o esquema de dados esperado, prevenindo injeções.
   - **Testes Específicos**: Aplicação de DAST e SAST focado nos *endpoints* da API.
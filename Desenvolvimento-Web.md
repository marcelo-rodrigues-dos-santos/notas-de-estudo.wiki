# Java EE (J2EE)
- Instalação do Java
```
$ sudo apt install default-jre
$ sudo apt install default-jdk
$ java --version
$ javac --version
```
- Configuração da variável de ambiente:
```
$ sudo nano ~/.bashrc
$ export JAVA_HOME=/diretório/do/jdk
$ echo $JAVA_HOME
```
- Gerenciamento/troca da versão padrão do Java:
```
$ sudo update-alternatives --config java
```

- **Arquitetura de Componentes**
   - **Camada Cliente**: Web Browsers, Applets
   - **Camada Web**: Servlet, JSP, JSF, Portlets, Filters, Listeners
   - **Camada de Negócio**: EJB, CDI, *Managed Beans*
   - **Camada de Persistência**: JDBC, JPA
   - **Camada de Integração**: JMS, JavaMail API, JCA, JAX-WS, JAX-RS
   - **Camada de Infraestrutura**: JAAS, JTA, JNDI, *Concurrency Utilities*
   - **Containers**
      - **Application Client Container**
      - **Web Container**
         - **Containers Servlet** (Tomcat, Jetty)
         - **Application Server** (JBoss AS/Wildfly, JEUS, GlassFish, WebLogic Server, WebSphere, TomEE)
      - **EJB Container**
- **Papéis**
   - *Application Component Provider*
   - *Application Assembler*
   - *Deployer*
   - *System Administrator*
   - *Tool Provider*
   - *Platform Provider*
- **Deployment**
   - Descritor de implantação: **web.xml**
   - Formato de empacotamento: **EAR** (*Enterprise Archive*): módulos .jar, .war, .rar integrados
- **Ferramentas/Tecnologias**
   - BIRT: visualização de dados e relatórios
   - IReport: designer para relatórios a JasperReports, layouts sofisticados
   - StAx e JAXP: processamento de XML
   - JSON-P: processamento de JSON
   - JSTL (*JavaServer Pages Standard Tag Library*): biblioteca de tags padrão para JSP
   - JMX: monitoramento e gerenciamento aplicações Java
      - Camada de Instrumentação
      - Camada do Agente
      - Camada de Gerenciamento
### **JSP** e Servlets
- **Objetos implícitos** em JSP
   - request | response | out | session | applcation | config | pageContext | page | Exception
```
-------
| JSP |
-------
<%@ page language %>       = linguagem usada, normalmente "java"
<%@ page import %>         = classes a importar
<%@ page contentType %>    = tipo MIME e charset
<%@ page errorPage %>      = página de erro
<%@ page isErrorPage %>    = define se a página é de erro
<%@ page session %>        = habilita/desabilita sessão
<%@ page isThreadSafe %>   = controle de concorrência
<%@ page buffer %>         = tamanho do buffer de saída
<%@ page autoFlush %>      = se o buffer deve ser liberado automaticamente
<%@ include file %>        = caminho do arquivo a ser incluído
<%@ taglib uri prefix %>   = localização da biblioteca (arquivo TLD) de tags e prefixo usado para chamá-las

<%--  --%>                 = Comentários
<%!     %>                 = Declaração;
<%=     %>                 = Expressão
<%      %>                 = Scriptlet;
<jsp:actionName />         = Ação
${  }                      = Expression Language (EL)
```
```
------------
| SERVLETS |
------------

Class HTTPServlet
  extends     →  GenericServlet [Classe Abstrata]
  implements  →  Servlet        [Interface]

Métodos
  init()
  service()  Ciclo de vida do Servlet
  destroy()

  doGet     (HttpServletRequest req, HttpServletResponse res)
  doPost    (HttpServletRequest req, HttpServletResponse res)
  doPut     (HttpServletRequest req, HttpServletResponse res)
  doDelete  (HttpServletRequest req, HttpServletResponse res)

  getServletInfo()
  getLastModified()
  doTrace()
```
- **Escopos em Servlets/JSP (Objetos implícitos)**
   - Page = Dura apenas enquanto a página JSP está sendo processada
   - Request = Dura durante uma requisição HTTP
   - Session = Dura enquanto a sessão do usuário estiver ativa
   - Application = Dura enquanto a aplicação estiver rodando no servidor
- **Escopos em CDI**
   - @Dependent = Sem ciclo de vida próprio; o bean vive e morre junto com o objeto que o consome
   - @RequestScoped = O bean vive durante uma requisição HTTP
   - @ConversationScoed = Um escopo intermediário entre request e session
   - @SessionScoped = O bean vive durante a sessão de um usuário
   - @ApplicationScoped = O bean vive durante todo o ciclo da aplicação

### JPA e Hibernate
- **Entidade** = POJO (*Plain Old Java Object*) + anotação
- **Configurações avançadas**: persistence.xml
- **Estados do Ciclo de vida da Entidade**
```
Usuario u = new Usuario();   → Transient
entityManager.persist(u);    → Managed
entityManager.detach(u);     → Detached
entityManager.remove(u);     → Removed
```
- **Anotações**: Pacote javax.persistence.*
```
@Entity
@MappedSuperclass
@Table
@Column
@Id
@GeneratedValue(strategy = GenenerationType.) → (AUTO, IDENTITY, SEQUENCE, TABLE)
                                              → (UUID, increment, sequence-style, Hi/Lo) = Estratégias do Hibernate
@OneToOne        →  Relacionamento 1:1
@OneToMany       →  Relacionamento 1:N   (mappedBy → indica o dono do relacionamento)
@ManyToOne       →  Relacionamento N:1
@ManyToMany      →  Relacionamento N:N   (@JoinTable → define a tabela de junção)

- Tipos especiais:
@Enumerated      →  enum (STRING ou ORDINAL)
@Lob             →  grandes volumes (texto/binário)
@Transient       →  não persiste

- Objetos compostos:
@Embedded        →  inclui objeto dentro da tabela
@Embeddable      →  classe reutilizável

- Concorrência:
@Version         →  controle de versão (optimistic locking)

- Controle e comportamento:
CascadeType.     →  propaga operações (ALL, PERSIST, MERGE, REMOVE, REFRESH, DETACH)
orphanRemoval    →  remove filhos órfãos
fetchType.EAGER  →  estratégia de carregamento imediato (@OneToOne e @ManyToOne)
fetchType.LAZY   →  estratégia de carregamento sob demanda (@OneToMany e @ManyToMany)
```
- **JPQL** (*Java Persistence Query Language*)
- **CriteriaAPI** (alternativa ao JPQL)
   - CriteriaBuilder = “Fábrica” de consultas e condições (where, like, equal, etc.)
   - CriteriaQuery = A consulta em si
   - Root&lt;T&gt; = A entidade principal da query (tipo o FROM Cliente)
   - Predicates = As condições
- **Hibernate**
   - **Session**: Interface principal
   - **Transaction**: Gerenciamento de transações
   - **HQL** (*Hibernate Query Language*): Linguagem de consulta orientada a objetos
   - **Criteria API**: construção de consultas programáticas
   - **Hibernate Native SQLQuery**: interface para consultas SQL em bancos de dados
   - **Hibernate Core**: ORM e persistência
   - **Hibernate Validator**: validação de dados de entidades
   - **Hibernate Search**: indexação e busca de texto
   - **Hibernate Envers**: auditoria e versionamento automatizados de classes/entidades
      - Usa anotação @Audited na classe
      - Necessário adicionar a dependência hibernate-envers ao classpath
      - Tipos de operação: REVTYPE = 0 (inserção), REVTYPE = 1(atualização), REVTYPE = 2(remoção)
   - **Hibernate OGM**: persistência em bancos NoSQL
   - **Hibernate Spatial**: suporte a dados geoespaciais
   - **Cache**: otimização de desempenho
      - 1º nível (automático)
      - 2º nível (configurável)
   - **Dirty checking** (atualização automática do banco)
   - @Inheritance = Herança
```
Parâmetro de configuração para lidar com DDL:

hibernate.hbm2ddl.auto=validate      → valida o esquema
hibernate.hbm2ddl.auto=create-only   → criação do banco de dados
hibernate.hbm2ddl.auto=create        → cria o esquema, destruindo os dados anteriores
hibernate.hbm2ddl.auto=drop          → destruição do banco de dados
hibernate.hbm2ddl.auto=update        → atualiza o esquema
hibernate.hbm2ddl.auto=create-drop   → elimina o esquema quando o SessionFactory é fechado explicitamente
hibernate.hbm2ddl.auto=none          → não faz nenhuma mudança
```

```
<< Classe Session >>

session.persist();         → Inserção (JPA)
session.save();            → Inserção (Hibernate, retorna ID)
session.update();          → Atualização (usa o próprio objeto)
session.merge();           → Atualização (cria outro objeto)
session.saveOrUpdate();    → INSERT ou UPDATE (decisão automática)
session.delete();          → Remoção

session.get();             → Busca
session.load();            → Retorna proxy (lazy)
session.evict();           → Remove do contexto (vira Detached)
session.clear();           → Remove todas as entidades do contexto
session.contains();        → Verifica se está Managed (Persistent)
session.flush();           → Sincroniza com o banco (executa SQL)

session.beginTransaction();                  → Início da Transação
session.getTransaction().begin();            → Início da Transação (alternativa)
session.getTransaction().commit();           → Confirmação da Transação
session.getTransaction().rollback();         → Desfaz todas as transações
session.getTransaction().isActive();         → Verifica se a transação está ativa
session.getTransaction().getStatus();        → Retorna o status (ACTIVE, COMMITED, ROLLED_BACK, NOT_ACTIVE)
session.getTransaction().setRollbackOnly();  → Marca a transação para rollback (depois do commit)
session.getTransaction().getRollbackOnly();  → Verifica se foi marcado para rollback

session.createQuery();               → (HQL/JPQL)
session.createNativeQuery();         → Consulta nativa 
createCriteria();                    → Consulta legada

session.close();           → Fecha a sessão (Entidades viram Detached)
session.isOpen();          → Verifica se a sessão está aberta
```
# Web Services
- **Tecnologias/Protocolos** antigos para integração
   - **RPC**
   - **RMI**
   - **CORBA**
- **Websocket**: comunicação **bidirecional (**full duplex*) e contínua em tempo real** em uma única conexão TCP
- **Webhook**: **notificação automática** de eventos
   - **Webhook Secret**: chave compartilhada entre servidor e cliente para garantir a autenticidade da requisição recebida
- **API**: conjunto de regras, protocolos, rotinas e ferramentas para integração de sistemas
   - **Tipos**: privadas, públicas, de parceiros, compostas
   - **Endpoints**: URL específica (ou endereço de rede) que representa um recurso ou operação exposta por uma API
      - Método HTTP + URI + Parâmetros (OPCIONAL)
      - Segurança: Tokens de autentização e chaves de API
- **Postman**: plataforma de desenvolvimento e testes de APIs
- **Documentação de APIs**: Swagger, OpenAPI

### XML
- 🛡️ **Padrões** <br>
   - XML DTD
   - XML Schema
   - XML XSLT
   - XML Path
   - XML XQuery
- **Classificação**
   - XML bem formado: segue a sintaxe básica
   - XML válido: sintaxe + esquema (DTD/XSD)

### JSON
📖 **Documentação** <br>
   - **ECMA 404**: definição mínima do formato JSON como um subconjunto da linguagem ECMAScript (JavaScript) <br>
   - **RFC 8259**: definição das regras formais de sintaxe e interoperabilidade, é o padrão Internet oficial para JSON <br>
   - **JSON Schema** (json-schema.org): validação e documentação de dados JSON <br>
- **Arquivos JSON** <br>
   - Tipo de arquivo: ".json"
   - MIME Type: "application/json"
- **Sintaxe** <br>
   ◆ Os dados em JSON são representados em **pares de chave-valor**<br>
   ◆ As chaves (nomes) devem ser strings entre **aspas duplas**<br>
   ◆ A chave e o valor são separados por **dois-pontos** : <br>
   ◆ Os pares chave-valor são separados por **vírgulas** , <br>
   ◆ Os objetos JSON são delimitados por **chaves** {}<br>
   ◆ Os arrays JSON são delimitados por **colchetes** []<br>
- **Tipos** <br>
   ✓ Strings, Numbers, Objects, Arrays, Booleans, Null <br>

```
-------------------
| Strings válidas |
-------------------
\" 	Double quote
\\ 	Backslash
\/ 	Forward slash
\b 	Backspace
\f 	Form feed
\n 	Newline
\r 	Carriage return
\t 	Tab
\u 	Trailed by four hex digits
```
- **JWT** (*JSON Web Token*)
   - **Header**
      - {  "alg": "HS256",  "typ": "JWT" }
   - **Payload**
   - **Signature** <br>
      ✓ iss (issuer) quem criou o token <br>
      ✓ sub (subject) sobre quem o token se refere <br>
      ✓ aud (audience) para quem o token é esperado <br>
      ✓ exp (expiration) data de expiração <br>
      ✓ nbf (not before) a partir de quando o token é valido <br>
      ✓ iat (issued at) data de criação <br>
      ✓ jti (jwt id) identificador único <br>
```
--------------
| JavaScript |
--------------
JSON.stringify()     → Conversão de objetos JavaScript para strings JSON
JSON.parse()         → Conversão de strings JSON para objetos ou strings JavaScript

--------
| Java |
--------
<<< Biblioteca Jackson (com.fasterxml.jackson) >>>
ObjectMapper mapper = new ObjectMapper();
String json = mapper.writeValueAsString(objeto);          → Serialização
MeuObjeto obj = mapper.readValue(json, MeuObjeto.class);  → Desserialização

<<< Biblioteca Gson (com.google.gson) >>>
Gson gson = new Gson();
String json = gson.toJson(objeto);                        → Serialização
MeuObjeto obj = gson.fromJson(json, MeuObjeto.class);     → Desserialização

<<< Biblioteca JSON-B (Jakarta EE / Eclipse Yasson) >>>
Jsonb jsonb = JsonbBuilder.create();
String json = jsonb.toJson(objeto);                       → Serialização
MeuObjeto obj = jsonb.fromJson(json, MeuObjeto.class);    → Desserialização

<<< Biblioteca org.json (JSONObject) >>>
JSONObject jsonObject = new JSONObject(objetoMap);        → Serialização
String json = jsonObject.toString();
JSONObject jsonObject = new JSONObject(jsonString);       → Desserialização
String valor = jsonObject.getString("campo");
int numero = jsonObject.getInt("campoNumerico");
```
### SOAP
- 🛡️ **Padrões**
   - **XML**: linguagem base
   - **WSDL**: linguagem de descrição de serviços
      - `<message>` → define as mensagens (entrada/saída), mas não as operações
      - `<portType>` → define o conjunto de operações que o serviço oferece e quais mensagens estão envolvidas em cada operação
      - `<binding>` → especifica como essas operações e mensagens são transmitidas (protocolos, formatos)
      - `<service>` → agrupa os endpoints disponíveis
   - **UDDI**: catálogo (registro e busca) de serviços SOAP
   - **URI**: identificação do recurso
   - **BPEL**: linguagem para orquestrar Web Services SOAP em processos de negócio complexos
   - **WS- specifications**
      - WS-Policy = descreve políticas adicionais
      - WS-Security = padrão que trata da segurança em mensagens SOAP
      - WS-ReliableMessaging = garante entrega confiável de mensagens (sem perda ou duplicação)
      - WS-Addressing = adiciona informações de roteamento e endereçamento às mensagens SOAP
      - WS-Trust = define como estabelecer relações de confiança entre serviços
      - WS-Federation = trata de identidade e autenticação entre domínios diferentes
      - WS-Transaction = suporte a transações distribuídas entre serviços
- ✉️ **Estrutura**
   - **Envelope** (OBRIAGÓRIO): raiz da mensagem
   - **Header** (OPCIONAL): usado para autenticação e controle de transação
   - **Body** (OBRIAGÓRIO): corpo da mensagem
   - **Fault** (OPCIONAL): substitui o conteúdo normal do Body, não coexistindo com outras operações
```
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
  <soap:Header>
    <auth:Authentication xmlns:auth="http://exemplo.com/auth">
      <auth:Token>ABC123XYZ</auth:Token>
    </auth:Authentication>
    <trans:Transaction xmlns:trans="http://exemplo.com/trans">
      <trans:Id>7890</trans:Id>
    </trans:Transaction>
  </soap:Header>
  <soap:Body>
    <soap:Fault>
      <faultcode>soap:Client</faultcode>
      <faultstring>Requisição inválida</faultstring>
      <detail>
        <mensagem>O campo 'id' é obrigatório</mensagem>
      </detail>
    </soap:Fault>
  </soap:Body>
</soap:Envelope>
```

### REST
- ⚓ ***Constraints*** (RESTful) <br>
   - **Cliente-servidor** = separação clara entre cliente (quem consome) e servidor (quem fornece)
   - **Stateless** = o servidor não mantém contexto entre chamadas.
   - **Cacheável** = respostas devem indicar se podem ou não ser armazenadas em cache
   - **Sistema em camadas** = a arquitetura pode ter intermediários (gateways, proxies, load balancers)
   - **Interface uniforme**
      - Recursos identificados por URIs
      - Métodos HTTP usados corretamente (GET, POST, PUT, DELETE)
      - Representações padronizadas (JSON, XML)
      - Uso adequado de códigos de status HTTP
   - **Código sob demanda** (OPCIONAL) = o servidor pode fornecer código executável ao cliente (ex.: scripts)
- **Modelo de Maturidade de Richardson**
   - Níveis
      - [0] - **POX**: HTTP usado apenas como transporte; geralmente um único endpoint e só POST
      - [1] - **Recursos**: Introdução de URIs distintas para diferentes recursos. Ainda pode usar só POST
      - [2] - **Verbos HTTP**: Uso correto de métodos (GET, POST, PUT, DELETE) e códigos de status
      - [3] - **HATEOAS**: API fornece links para navegação dinâmica entre recursos, guiando o cliente

- 📑 **Estrutura dos Cabeçalhos HTTP**

```
---------        -----------------------                      -------------
| Campo |        | Exemplos de valores |                      | Descrição |
---------        -----------------------                      -------------
Host:            api.exemplo.com, localhost:8080              Servidor de destino
User-Agent:      Mozilla/5.0, curl/7.68.0                     Identificação do cliente
Accept:          application/json, application/xml, */*       Formatos aceitos pelo cliente
Accept-Language: pt-BR, en-US                                 Idiomas preferidos
Accept-Encoding: gzip, deflate, br                            Algoritmos de compressão aceitos
Authorization:   Basic dXNlcjpwYXNz, Bearer <token JWT>       Credenciais de autenticação
Content-Type:    application/json, application/xml, text/html Formato do corpo da mensagem
Content-Length:  348                                          Tamanho do corpo em bytes
Cache-Control:   no-cache, no-store, max-age=3600             Política de cache
ETag:            "abc123", "W/\"xyz789\""                     Identificador de versão do recurso
Expires:         Wed, 21 Oct 2026 07:28:00 GMT                Data de expiração
Connection:      keep-alive, close                            Controle da conexão
Location:        /usuarios/1, https://api.exemplo.com/login   URI para redirecionamento ou novo recurso
Retry-After:     120, 'Wed, 21 Oct 2026 07:28:00 GMT'         Tempo para tentar novamente
Set-Cookie:      sessionId=abc123; HttpOnly; Secure           Define cookies no cliente
Server:          Apache/2.4.41 (Ubuntu), nginx/1.18.0         Identificação do software do servidor
```
- **Retornos HTTP** (Códigos de Status)
   - **1xx Informativo**
      - `100 Continue` (cliente deve continuar a requisição)
   - **2xx Sucesso**
      - `200 OK`: requisição bem-sucedida
      - `201 Created`: recurso criado com sucesso
      - `204 No Content`: operação realizada sem corpo de resposta
   - **3xx Redirecionamento**
      - `301 Moved Permanently`: recurso mudou de endereço
      - `302 Found`: redirecionamento temporário
   - **4xx Erro do Cliente**
      - `400 Bad Request`: requisição inválida
      - `401 Unauthorized`: falta autenticação
      - `403 Forbidden`: acesso negado
      - `404 Not Found`: recurso não encontrado
   ** 5xx Erro do Servidor**
      - `500 Internal Server Error`: erro genérico no servidor
      - `503 Service Unavailable`: serviço indisponível

```
-- MAPEAMENTO DE RECURSOS
@Path              → Define o caminho do recurso (endpoint)
@ApplicationPath   → Define o path base da aplicação REST

-- MÉTODOS HTTP
@GET               → Recuperar recurso
@POST              → Criar recurso
@PUT               → Atualizar recurso (completo)
@PATCH             → Atualização parcial
@DELETE            → Remover recurso
@HEAD              → Retorna apenas headers
@OPTIONS           → Retorna métodos suportados

-- CONSUMO E PRODUÇÃO
@Consumes          → Define o formato de entrada (ex: JSON, XML)
@Produces          → Define o formato de saída

-- PARÂMETROS
@PathParam         → Parâmetro vindo da URL
@QueryParam        → Parâmetro da query string
@HeaderParam       → Parâmetro do header HTTP
@FormParam         → Dados de formulário
@CookieParam       → Cookie
@MatrixParam       → Parâmetros de matriz na URL

-- Principais parâmetros em APIs RESTful
fields             → Seleciona quais atributos retornar
filter ou q        → Filtra resultados por critérios
sort               → Ordena resultados
order              → Define direção da ordenação
limit              → Define quantidade máxima de registros
offset             → Define a partir de qual registro começar
page               → Paginação baseada em páginas
expand             → Expande relacionamentos (joins)
include            → Similar ao expand, mas pode incluir recursos extras
search             → Busca textual
lang               → Define idioma da resposta
```
### GraphQL

# FRAMEWORKS
### Struts
- Classes
   - **ActionServlet**: Trata requisições e direciona para *Actions*
   - **Action**: Contém a lógica de negócio associada a uma requisição
   - **ActionForm**: Bean usado para encapsular dados de formulários HTML
   - **ActionMapping**: Mapeamento entre requisições e classes Action
   - **ActionForward**: Representa o destino (view) para onde a requisição será encaminhada
   - **ActionController**: Envelopar uma Action na camada de controle
   - **RequestProcessor**: Processa requisições, aplicando validações e chamando Actions
- Custom tag's
   - **html**: Criação e manipulação integrada de formulários HTML
   - **logic**: Criação de estruturas de condição e repetição, além da administração do fluxo da aplicação
   - **bean**: Criação e manipulação de JavaBeans dentro da página
   - **nested**: Definição de modelos de objetos aninhados e a capacidade de representá-los e administrá-los
   - **template**: Criação de modelos dinâmicos de páginas JSP que compartilham de um formato comum

### Angular (Typescript)
```
--------------
| Typescript |
--------------

let qtde: number = 07;                         // inteiro
let nome: string = "Marcelo";                  // string
let cond: boolean = true;                      // booleano
let var1: null = null;                         // nulo
let var2: undefined = undefiened;              // indefinido
let var3: any = 3.14;                          // qualquer valor
let dado: unknown = 10;                        // unknown (exige verificação antes de usar)
type CPF = string;                             // alias

let lista: number[] = [1, 2, 3];               // Array
let tupla: [string, number] = ["João", 25];    // Tuple
let user1: object = {name:"Ana",age:20};       // Objeto
enum Cor { Vermelho, Verde, Azul };            // Enum

type A = { };
type B = { };
type C = A & B;                            // intersection
let var1: string | number;                 // union

function identidade(valor: T): T           // generics
function logar(): void                     // void
function erro(): never                     // never

interface NomeClasse() {                   // interface
}

class NomeClasse() {                          // Classe                   
}

```
### Spring
Spring é um framework baseado em  para desenvolvimento Java<br>
- **Spring Framework** (núcleo)
   - Conceitos
      - **Inversão de Controle (IoC)**
      - **Injeção de Dependência (DI)**
      - ApplicationContext
      - BeanFactory
      - @Component, @Service, @Repository, @Controller
      - @Autowired
- **Spring MVC** (web)
   - Fluxo
      - [1] Requisição chega no DispatcherServlet
      - [2] Vai para um Controller
      - [3] Controller chama serviço
      - [4] Retorna View ou JSON
   - Anotações
      - @Controller
      - @RestController
      - @RequestMapping
      - @GetMapping, @PostMapping
      - @RequestParam
      - @PathVariable
      - @RequestBody
- **Spring Boot** (produtividade/configuração)
   - Arquivo
      - **application.properties** ou **application.yml**
         - server.port=8081
         - spring.datasource.url=jdbc:mysql://localhost:3306/db
   - Características
      - Auto-configuração
      - Convention over Configuration
      - Embedded server (Tomcat, Jetty)
   - Anotações
      - @SpringBootApplication
      - @EnableAutoConfiguration
      - @ComponentScan
- **Spring Data** (persistência)
   - Módulo principal
      - Spring Data JPA
   - Interface-chave
      - public interface UsuarioRepository extends JpaRepository<Usuario, Long>
   - Responsabilidades
      - CRUD, paginação, queries por nome de método
         - List<Usuario> findByNome(String nome);
- **Spring Security** (segurança)
   - Conceitos
      - Autorização (*Authorization*)
      - Autenticação (*Authentication*)
      - *Filters*
   - Tipos de autenticação
      - In-memory
      - JDBC
      - OAuth2
      - JWT
   - Anotações
      - @EnableWebSecurity
      - @PreAuthorize
      - @Secured

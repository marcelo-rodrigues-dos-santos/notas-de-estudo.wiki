## J2EE / Java EE
- **Arquitetura de Componentes**
   - **Camada Cliente** (*Client Components*)
      - Applets
   - **Camada Web** (*Web Components*)
      - Servlet, JSP, JSF, , Portlets, Filters, Listeners
   - **Camada de Negócio** (*Business Components*)
      - EJB
      - CDI (@RequestScoped, @ApplicationScoped, @SessionScoped, @ConversationScoped e @Dependent)
      - *Managed Beans*
   - **Camada de Persistência** (*Persistence Components*)
      - JDBC, JPA
   - **Camada de Integração** (*Integration Components*)
      - JMS. JavaMail API, JCA, JAX-WS / JAX-RS
   - **Serviços Transversais** (*Platform Services*)
      - JAAS, JTA, JNDI, *Concurrency Utilities*
   - **Containers**
      - **Web Container**
         - **Containers Servlet** (Tomcat, Jetty)
         - **Application Server** (JBoss AS/Wildfly, JEUS, GlassFish, WebLogic Server, WebSphere, TomEE)
      - **EJB Container**
- **Deployment**
   - Empacotamento em arquivos .ear (módulos .jar, .war, .rar integrados)
- **JSP** (*Java Server Page*)
   - Sintaxe básica

```
<%--  --%>        → Comentários
<%@     %>        → Diretivas
<%!     %>        → Declaração;
<%=     %>        → Expressão
<%      %>        → Scriplet;
```
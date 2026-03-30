## MAVEN
- **Ciclo de vida (fases) do Build**
   - **Limpo (Clean)**
      - pre clean → executa tarefas antes da limpeza
      - clean → remove o diretório **target/**
      - post-clean → executa tarefas após a limpeza
   - **Padrão (Default - Build LifeCycle)**
      - validate → valida o projeto (pom.xml, estrutura)
         - initialize
         - generate-sources
         - process-sources
         - generate-resources
         - process-resources
      - compile → compila o código-fonte
         - process-classes
         - generate-test-sources
         - process-test-sources
         - generate-test-resources
         - process-test-resources
         - test-compile
         - process-test-classes
      - test → executa testes unitários
         - prepare-package
      - package → gera o artefato (JAR, WAR, etc.)
         - pre-integration-test
         - integration-test
         - post-integration-test
      - verify → valida qualidade do pacote
      - install → instala no repositório local **.m2**
      - deploy → envia para repositório remoto
   - **Site**
      - pre-site → preparação
      - site → gera documentação (HTML)
      - post-site → pós-processamento
      - site-deploy → publica o site
- **Escopos de dependência**
   - **compile** = escopo padrão
   - **test** = fases de compilação e execução de teste
   - **provided** = parecido com compile, mas o JDK ou contêiner fornece a dependência no tempo de execução
   - **runtime** = fase de execução
   - **system** = dependência externa local
   - **import** = suportado somente em uma dependência do tipo pom na \<dependencyManagement\>
```
------------
| Comandos |
------------
$ mvn clean     → executa o Ciclo Clean
$ mvn install   → executa o Ciclo Build (Default)
$ mvn site      → executa o Ciclo Site

-----------
| pom.xml |
-----------

<dependency>                     <!-- Declaração de dependência -->
    <groupId </groupId>
    <artifactId> </artifactId>
    <version> </version>
    <scope> </scope>
</dependency>

<distributionManagement>         <!-- Configuração de distribuição do artefato -->
    <repository>                 <!-- Repositório de releases -->
        <id> </id>
        <url> </url>
    </repository>

    <snapshotRepository>         <!-- Repositório de snapshots -->
        <id> </id>
        <url> </url>
    </snapshotRepository>
</distributionManagement>

<site>                           <!-- Site (Documentação) -->
    <id>  </id>
    <url> </url>
</site>

--------------------
| .m2/settings.xml |
--------------------

<servers>
    <server>
        <id>releases</id>
        <username>user</username>
        <password>pass</password>
    </server>
</servers>

---------------------------------------
| Instalação de Arquivos de terceiros |
---------------------------------------
mvn install:install-file -Dfile= -DgroupId= -DartifactId= -Dversion= -Dpackaging=jar
```

## GCC

- Instalação do GCC:
```
$ sudo apt-get install build-essential
$ gcc --version
```

## GIT

- Instalação do Git:
```
$ sudo apt-get install git
$ git --version
```

## JAVA

- Instalação do Java:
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


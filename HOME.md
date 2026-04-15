# GIT
- Instalação do Git:
```
$ sudo apt-get install git
$ git --version
```
- **Ambientes**
   - Diretório de Trabalho (*Working directory*)
   - Área de Staging (*Staging Area/Index*)
   - Repositório (*Git Directory/Repository*)

### Comandos
```
git version
git help
git init
git clone
git pull
git fetch
git push
git config --global user.name ""
git config --global user.email ""
git config --global core.editor "/path/editor.bin"
git status
git log
git add
git diff
git restore
git reset
git revert
git stash
git commit -m ""
git commit --amend -m ""
git tag
git branch
git checkout
git merge
git mergetool
git rebase
```
### Nomenclatura de branches
- Prefixos
   - feature/
   - fix/ ou bugfix/
   - hotfix/
   - release/
   - docs/
   - refactor/
   - test/
- ID da tarefa (Jira/Trello/Issue)

# MAVEN
- **Ciclo de vida (fases) do Build**
   - **Limpo (Clean)**
      - pre-clean
      - clean (remove o diretório **target/**)
      - post-clean
   - **Padrão (Default - *Build LifeCycle*)**
      - **validate**
      - *initialize*
      - *generate-sources*
      - *process-sources*
      - *generate-resources*
      - *process-resources*
      - **compile**
      - *process-classes*
      - *generate-test-sources*
      - *process-test-sources*
      - *generate-test-resources*
      - *process-test-resources*
      - *test-compile*
      - *process-test-classes*
      - **test**
      - *prepare-package*
      - **package**
      - *pre-integration-test*
      - *integration-test*
      - *post-integration-test*
      - **verify**
      - **install**
      - **deploy**
   - **Site**
      - pre-site
      - site (gera documentação - HTML)
      - post-site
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
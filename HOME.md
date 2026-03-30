## MAVEN
- **Ciclo de vida (fases) do Build**
   - **validate** = valida estrutura do projeto
   - **compile** = compila código fonte
   - **test** = executa testes unitários
   - **package** = gera artefato (JAR/WAR)
   - **install** = instala no repositório local
   - **deploy** = publica em repositório remoto
- **Escopos de dependência**
   - **compile** = escopo padrão
   - **test** = fases de compilação e execução de teste
   - **provided** = parecido com compile, mas o JDK ou contêiner fornece a dependência no tempo de execução
   - **runtime** = fase de execução
   - **system** = similar a *provide* dexceto que você tem que fornecer o JAR que o contém explicitamente
   - **import** = suportado somente em uma dependência do tipo pom na \<dependencyManagement\>
```
-----------------------------
| Declaração de dependência |   pom.xml
-----------------------------
<dependency>
    <groupId </groupId>
    <artifactId> </artifactId>
    <version> </version>
</dependency>

---------------------------------------
| Instalação de Arquivos de terceiros |
---------------------------------------
mvn install:install-file \
   -Dfile=<caminho-para-o-seu-jar> \
   -DgroupId=<seu-group-id> \
   -DartifactId=<seu-artifact-id> \
   -Dversion=<sua-versao> \
   -Dpackaging=jar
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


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

## MAVEN

```
------------------------------
| Instalação do Apache Maven |
------------------------------
$ sudo apt-get -y install maven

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

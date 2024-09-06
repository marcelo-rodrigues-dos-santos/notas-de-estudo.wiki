# INSTALAÇÕES E CONFIGURAÇÕES

## GIT
O **git** é um sistema para **controle de versionamento**, sendo caracterizado por colaboração, backup e ramificações dos projetos.

- Instalação do Git:
  ```
  $ sudo apt-get install git
  $ git --version
  ```

## GCC

- Instalação do GCC:
```
$ sudo apt-get install build-essential
$ gcc --version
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
O Apache **Maven** é uma ferramenta para o **gerenciamento de dependências** de projetos de software, especialmente com o Java, tendo como características a automatização da build, importação de bibliotecas, padronização de projetos e integração com outras ferramentas. Para tal, ele faz uso de um arquivo pom.xml.

- Instalação do Maven:
  ```
  $ sudo apt-get -y install maven
  $ mvn --version
  ```

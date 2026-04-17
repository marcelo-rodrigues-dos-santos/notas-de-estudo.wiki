## SQL (*Structured Query Language*)

```
-------                                           -----------                        -------
| DCL |                                           | DTL/TCL |                        | DDL |
-------                                           -----------                        -------
GRANT <permissão> ON <tabela> TO <usuario>;       WITH GRANT OPTION;                 CREATE TABLE <tabela> (
REVOKE <permissão> ON <tabela> FROM <usuário>;    COMMIT;                               coluna1 tipo1,
DENY <permissão> ON <tabela> TO <usuario>;        ROLLBACK;                             coluna2 tipo2 (tamanho),
                                                  SAVEPOINT <nome_ponto>;               coluna3 tipo3 (tamanho)
                                                  RELEASE SAVEPOINT <nome_ponto>;    };
                                                                                     ALTER TABLE
                                                                                     DROP TABLE <tabela>
-------                                           -------
| DML |                                           | DQL |
------                                            -------
INSERT INTO tabela (coluna1, coluna2...)          SELECT <colunas>
VALUES (valor1, valor2...);                       FROM <tabela>
                                                  WHERE <condição>
UPDATE tabela
SET coluna = valor
WHERE condição;

DELETE FROM tabela
WHERE condição;
```
Lista de privilégios aplicáveis:<br>
SELECT, INSERT, UPDATE, DELETE, REFERENCES, USAGE, TRIGGER, EXECUTE


Níveis de isolamento:<br>
-> READ UNCOMMITED (leitura não confirmada): pode gerar leitura suja<br>
-> READ COMMITED (leitura confirmada): não possibilita leitura repetível<br>
-> REPEATABLE READ (leitura repetível): pode gerar leitura fantasma<br>
-> SERIALIZABLE (serializable): maior seguranla, menor velocidade<br>

## PL/SQL
- **SQLPlus**: ferramenta de linha de comando fornecida pela Oracle para interagir com bancos de dados Oracle
- **Comentários**
```
-- Comentário
```
- **Estrutura básica**
```
DECLARE                              → Declaração de variáveis, constantes, cursores
BEGIN                                → Parte executável (comandos SQL e PL/SQL)
EXCEPTION                            → Tratamento de erros e exceções
END;                                 → Finalização do bloco
```
- **Atribuição e variáveis**
```
:=                                   → Operador de atribuição
CONSTANT                             → Declara constantes
TYPE/SUBTYPE nome IS tipo();         → Declara tipos e subtipos de dados personalizados
```
- **Controle de fluxo**
```
IF ... THEN ... ELSE ... END IF;     → Estruturas condicionais
CASE ... WHEN ... THEN ... END CASE; → Alternativa ao IF
LOOP ... END LOOP;                   → Laço genérico
WHILE ... LOOP ... END LOOP;         → Laço com condição
FOR i IN 1..10 LOOP ... END LOOP;    → Laço controlado por contador
EXIT / EXIT WHEN                     → Sai de loops
NULL;                                → Não executa nenhuma ação
GOTO                                 → Desvio incondicional (pouco usado)
```
- **Manipulação de dados**
```
SELECT ... INTO                      → Atribui valores de consulta a variáveis
CURSOR                               → Declara e manipula conjuntos de registros
OPEN, FETCH, CLOSE                   → Operações sobre cursores
```
- **Programação modular**
```
PROCEDURE                            → Criação de procedimentos armazenados
FUNCTION                             → Criação de funções que retornam valores
PACKAGE                              → Agrupamento de procedimentos, funções e variáveis
TRIGGER                              → Executa automaticamente em resposta a eventos (INSERT, UPDATE, DELETE)
```
**Utilitários internos**
```
DBMS_OUTPUT.PUT_LINE                 → Exibe mensagens no console
RAISE                                → Lança exceções definidas pelo usuário
```
- **Tratamento de exceções**
```
WHEN NO_DATA_FOUND THEN...
WHEN TOO_MANY_ROWS THEN...
WHEN ZERO_DIVIDE THEN...
WHEN OTHERS THEN...
```
- **Diretivas**
```
PRAGMA AUTONOMOUS_TRANSACTION        → Permite que um bloco PL/SQL execute transações independentes (commit/rollback sem afetar a transação principal)
PRAGMA EXCEPTION_INIT                → Associa um código de erro Oracle a uma exceção nomeada
PRAGMA INLINE                        → Sugere ao compilador que insira o corpo de uma função/procedimento diretamente no ponto de chamada (otimização)
PRAGMA RESTRICT_REFERENCES           → Usada em funções dentro de packages para indicar restrições de acesso a variáveis/tabelas (garantindo pureza)
PRAGMA SERIALLY_REUSABLE             → Indica que variáveis globais de um package podem ser reutilizadas entre chamadas, liberando memória após cada execução
PRAGMA UDF                           → Marca uma função como “User Defined Function” para otimização em consultas SQL
PRAGMA EXCEPTION_INIT                → Permite mapear erros específicos para exceções personalizadas
NOCOPY                               → Otimiza a passagem de variáveis grandes (passagem por referência)
```
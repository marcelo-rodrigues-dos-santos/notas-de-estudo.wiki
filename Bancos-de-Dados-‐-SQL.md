## SQL (*Structured Query Language*)
- **DDL** (*Data Definition Language*)
```
CREATE TABLE <tabela> (
   coluna1 tipo1,
   coluna2 tipo2 (tamanho),
   coluna3 tipo3 (tamanho)
);
```
```
ALTER TABLE
DROP TABLE <tabela>
```
- **DML** (*Data Manipulation Language*)
```
INSERT INTO tabela (coluna1, <coluna2...)
VALUES (valor1, valor2...);
```
```
UPDATE tabela
SET coluna = valor
WHERE condição;
```
```
DELETE FROM tabela
WHERE condição;
```
- **DQL** (*Data Query Language*)
```
SELECT <colunas>
FROM <tabela>
WHERE <condição>
```
- **DCL** (*Data Control Language*)
```
GRANT <permissão> ON <tabela> TO <usuario>;
REVOKE <permissão> ON <tabela> FROM <usuário>;
DENY <permissão> ON <tabela> TO <usuario>;
WITH GRANT OPTION;
```
Lista de privilégios aplicáveis:<br>
SELECT, INSERT, UPDATE, DELETE, REFERENCES, USAGE, TRIGGER, EXECUTE
- **DTL/TCL** (*Data Transaction Language*)
```
COMMIT;
ROLLBACK;
SAVEPOINT <nome_ponto>;
RELEASE SAVEPOINT <nome_ponto>;
```
Níveis de isolamento:<br>
-> READ UNCOMMITED (leitura não confirmada): pode gerar leitura suja<br>
-> READ COMMITED (leitura confirmada): não possibilita leitura repetível<br>
-> REPEATABLE READ (leitura repetível): pode gerar leitura fantasma<br>
-> SERIALIZABLE (serializable): maior seguranla, menor velocidade<br>

## PL/SQL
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
- **Controle de fluxo**
```
IF ... THEN ... ELSE ... END IF;     → Estruturas condicionais
CASE ... WHEN ... THEN ... END CASE; → Alternativa ao IF
LOOP ... END LOOP;                   → Laço genérico
WHILE ... LOOP ... END LOOP;         → Laço com condição
FOR i IN 1..10 LOOP ... END LOOP;    → Laço controlado por contador
```
- **Manipulação de dados**
```
SELECT ... INTO                      → Atribui valores de consulta a variáveis
INSERT, UPDATE, DELETE               → Usados dentro do bloco PL/SQL
CURSOR                               → Declara e manipula conjuntos de registros
OPEN, FETCH, CLOSE                   → Operações sobre cursores
```
- **Tratamento de exceções**
```
EXCEPTION             → Bloco para capturar erros
NO_DATA_FOUND
TOO_MANY_ROWS
ZERO_DIVIDE
OTHERS (genérica)
```
- **Programação modular**
```
PROCEDURE             → Criação de procedimentos armazenados
FUNCTION              → Criação de funções que retornam valores
PACKAGE               → Agrupamento de procedimentos, funções e variáveis
TRIGGER               → Executa automaticamente em resposta a eventos (INSERT, UPDATE, DELETE)
```
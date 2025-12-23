### SQL (*Structured Query Language*)
- **DDL** (*Data Definition Language*)
```
CREATE
ALTER
DROP
```
- **DML** (*Data Manipulation Language*)
```
INSERT
UPDATE
DELETE
```
- **DQL** (*Data Query Language*)
```
SELECT <atributos>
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
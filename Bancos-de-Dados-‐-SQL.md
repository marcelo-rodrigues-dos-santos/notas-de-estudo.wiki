### SQL (*Structured Query Language*)
- **DDL** (*Data Definition Language*)
- **DML** (*Data Manipulation Language*)
- **DQL** (*Data Query Language*)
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
```
Níveis de isolamento:<br>
-> READ UNCOMMITED (leitura não confirmada)<br>
-> READ COMMITED (leitura confirmada)<br>
-> REPEATABLE READ (leitura repetível)<br>
-> SERIALIZABLE (serializable)<br>
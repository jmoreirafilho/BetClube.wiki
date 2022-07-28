### Tabela de Usuários (users) ###
| Coluna | Tipo | Obrigatório? | Obs |
| ------ | ---- | ------------ | ------- |
| id | increments() | S |  |
| name | varchar2(255) | S |  |
| email | varchar2(255) | S |  |
| password | varchar2(255) | S |  |
| type | varchar2(30) | S | EMPRESA, CLIENTE, ADMIN |
| phone | varchar2(20) | N |  |
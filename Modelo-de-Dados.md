### Tabela de Usuários (users) ###
| Coluna | Tipo | Obrigatório? | Obs |
| ------ | ---- | ------------ | ------- |
| id | increments() | S |  |
| name | varchar2(255) | S |  |
| email | varchar2(255) | S | único |
| password | varchar2(255) | S |  |
| type | varchar2(30) | S | EMPRESA, CLIENTE, ADMIN |
| phone | varchar2(20) | N |  |
| status | varchar2(10) | N | ATIVO, INATIVO |
| indication_code | varchar2(10) | S | código de indicação, único |

### Tabela de Afiliações do Usuário (user_affiliations) ###
| Coluna | Tipo | Obrigatório? | Obs |
| ------ | ---- | ------------ | ------- |
| id | increments() | S |  |
| user_id | fk:users.id | S | id do usuário afiliado |
| affiliation_id | fk:users.id | S | id da empresa (usuário) |
| last_affiliation | date | N | data da ultima filiação |
| status | varchar2(10) | S | ATIVO, INATIVO |
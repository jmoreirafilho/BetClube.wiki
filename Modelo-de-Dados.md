### Categorias de Empresas (categories) ###
| Coluna | Tipo | Obrigatório? | Obs |
| ------ | ---- | ------------ | ------- |
| id | increments() | S |  |
| name | string(255) | S | nome da categoria |
| image_url | string(255) | S | url de um banner para a categoria |
| icon_url | string(255) | S | url do icone do menu para a categoria |
| status | string(10) | S | ATIVO, INATIVO |

### Tabela de Usuários (users) ###
| Coluna | Tipo | Obrigatório? | Obs |
| ------ | ---- | ------------ | ------- |
| id | increments() | S |  |
| name | string(255) | S |  |
| email | string(255) | S | único |
| password | string(255) | S |  |
| type | string(30) | S | EMPRESA, CLIENTE, ADMIN |
| scores | integer | S | dafault: 0 |
| phone | string(20) | N |  |
| status | string(10) | N | ATIVO, INATIVO |
| indication_code | string(10) | S | código de indicação, único |
| category_id | fk:categories.id | N | id da categoria do afiliado |

### Tabela de Afiliações do Usuário (user_affiliations) ###
| Coluna | Tipo | Obrigatório? | Obs |
| ------ | ---- | ------------ | ------- |
| id | increments() | S |  |
| user_id | fk:users.id | S | id do usuário afiliado |
| affiliation_id | fk:users.id | S | id da empresa (usuário) |
| last_affiliation | date | N | data da ultima filiação |
| status | varchar2(10) | S | ATIVO, INATIVO |
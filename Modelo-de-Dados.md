### Categorias de Empresas (categories) ###
| Coluna | Tipo | Obrigatório? | Obs |
| ------ | ---- | ------------ | ------- |
| id | increments() | S |  |
| name | string(255) | S | nome da categoria |
| image_url | string(255) | S | url de um banner para a categoria (futebol, basquete, cantos, ...) |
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

### Tabela de Empresas (companies) ###
| Coluna | Tipo | Obrigatório? | Obs |
| ------ | ---- | ------------ | ------- |
| id | increments() | S |  |
| name | string(255) | S |  |
| description | text(3000) | N | |
| responsible_id | fk:users.id | S | ID do usuário responsável |
| color | string(255) | S | cor tema da empresa |
| phone | string(20) | N | telefone da empresa |
| whatsapp | string(20) | N | whatsapp da empresa |
| telegram | string(20) | N | telegram da empresa |
| discord_url | string(255)  | N | url do discord da empresa |
| site_url | string(255) | N | url do site da empresa |
| email | string(255) | N | email da empresa |

### Tabela de Afiliações da Empresa (company_affiliations) ###
| Coluna | Tipo | Obrigatório? | Obs |
| ------ | ---- | ------------ | ------- |
| id | increments() | S |  |
| user_id | fk:users.id | S | id do usuário afiliado |
| company_id | fk:companies.id | S | id da empresa |
| last_affiliation | date | N | data da ultima filiação |
| status | string(10) | S | ATIVO, INATIVO |

### Tabela de Imagens da Empresa (company_images) ###
| Coluna | Tipo | Obrigatório? | Obs |
| ------ | ---- | ------------ | ------- |
| id | increments() | S |  |
| company_id | fk:companies.id | S | id da empresa |
| url | string(255) | S | url da imagem |
| type | string(10) | S | BANNER (aparece menor), HEADER (aparece ao abrir a empresa) |

### Tabela de Prêmios da Empresa (company_gifts) ###
| Coluna | Tipo | Obrigatório? | Obs |
| ------ | ---- | ------------ | ------- |
| id | increments() | S |  |
| company_id| fk:companies.id | S | id da empresa |
| image_1_url | string(255) | S | imagem do prêmio |
| image_2_url | string(255) | N | imagem do prêmio |
| image_3_url | string(255) | N | imagem do prêmio |
| price | integer | S | valor do premio |
| description | text(1500) | N | descrição do prêmio |
| status | string(10) | S | ATIVO, INATIVO |
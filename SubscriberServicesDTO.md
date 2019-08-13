Este objeto representa os dados referentes aos atributos de serviços de um assinante do sistema, sendo utilizado no serviço que atualiza as informações do mesmo. 

Atributos

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| username     | String   | Login do assinante                  | SIM        |
| domain       | String   | Domínio do assinante na plataforma  | SIM        |
| email        | String   | E-mail                              | NÃO        |
| countryCode  | String   | Código do País                      | NÃO        |
| areaCode     | String   | Código de Área                      | NÃO        |
| cityCode     | String   | Código da Localidade                | NÃO        |
| localArea    | String   | Sigla da Localidade                 | NÃO        |
| rpid         | String   | Id da Chamada                       | NÃO        |
| callLimit    | Integer  | Chamadas Simultâneas                | NÃO        |
| cps          | Int      | Chamadas por Segundo                | NÃO        |
| keepAlive    | Int      | Keep Alive                          | NÃO        |
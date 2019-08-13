Este objeto representa os dados de Classe V de um assinante do sistema, sendo utilizado no serviço que atualiza as informações do mesmo.

Atributos

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| username       | String   | Login do assinante                  | SIM        |
| domain         | String   | Domínio do assinante na plataforma  | SIM        |
| callFwd        | String   | Siga-me                             | NÃO        |
| fwdBusy        | String   | Siga-me ocupado                     | NÃO        |
| noAnswer       | String   | Siga-me Não Atende                  | NÃO        |
| callGroup      | Integer  | Call Group                          | NÃO        |
| pickupGroup    | String   | Pickup Group                        | NÃO        |
| pinCode        | String   | Código PIN do assinante             | NÃO        |
| bossSecretary  | String   | Serviço Chefe/Secretária            | NÃO        |
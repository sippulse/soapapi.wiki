Este objeto representa os dados de bilhetagem de um assinante do sistema, sendo utilizado no serviço que atualiza as informações do mesmo.  

Atributos

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| username        | String  | Login do assinante                  | SIM        |
| domain          | String  | Domínio do assinante na plataforma  | SIM        |
| contractNumber  | String  | Número de contrato do assinante     | NÃO        |
| firstName       | String  | Nome                                | NÃO        |
| lastName        | String  | Sobrenome                           | NÃO        |
| document        | String  | CPF/CNPJ                            | NÃO        |
| address         | String  | Endereço                            | NÃO        |
| number          | String  | Número                              | NÃO        |
| complement      | String  | Complemento                         | NÃO        |
| quarter         | String  | Bairro                              | NÃO        |
| city            | String  | Cidade                              | NÃO        |
| state           | String  | Estado                              | NÃO        |
| zip             | String  | CEP                                 | NÃO        |
| phone           | Long    | Telefone                            | NÃO        |
| mobile          | Long    | Celular                             | NÃO        |
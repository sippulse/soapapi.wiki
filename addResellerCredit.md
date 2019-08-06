Adicionar créditos na conta de uma revenda: ResellerCredit

URL de Serviço

http://189.90.58.142:8080/SipPulse/ResellerWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| resellerName  | String         | Nome da Revenda.                                                                                   | SIM        |
| Domain        | String         | Domínio da Revenda.                                                                                | SIM        |
| Value         | Double         | Valor do crédito que será adicionado na conta da revenda.                                          | SIM        |
| Obs           | String         | Descrição da transação de inclusão de crédito                                                      | SIM        |
| Principal     | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
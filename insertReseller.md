Incluir uma nova Revenda (Reseller): Reseller

URL de Serviço

http://189.90.58.142:8080/SipPulse/ResellerWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                         
|:----------|:---------------|:---------------------------------------------------------------------------------------------------|:------------| 
| domain    | String        | Domínio da revenda. | SIM       |                                                                               
| name      | String        | Nome da Revenda.    | SIM       |                                                                              
| manager   | String        | Nome do responsável pela Revenda   | SIM       |                                                               
| email     | String        | E-mail do responsável pela Revenda. | SIM       |                                                              
| phone     | String        | Telefone do responsável pela Revenda. | NÃO       |                                                             
| mobile    | String        | Telefone Móvel do responsável pela Revenda. | NÃO       |                                                      
| username  | String        | Usuário de acesso ao portal de revendas.  | SIM       |                                                        
| password  | String        | Senha de acesso ao portal das revendas. | SIM       |                                                           
| credit    | Double        | Valor do Crédito da Revenda (Planos Pré-pagos). Valor Default ZERO. | NÃO       |                               
| principal | UserPrincipal | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo). | SIM       | 
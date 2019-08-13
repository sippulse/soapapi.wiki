Excluir um huntgroup: HuntGroups

URL de Serviço

http://189.90.58.142:8080/SipPulse/HuntGroupWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| id         | Integer        | Deverá ser informado no momento da exclusão.                                                       | SIM        |
| domain     | String         | Dominio do assinante                                                                               | SIM        |
| Principal  | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
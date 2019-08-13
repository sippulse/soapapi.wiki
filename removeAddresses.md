Excluir autenticações por IP de um assinante: Addresses

URL de Serviço

http://189.90.58.142:8080/SipPulse/AddressesWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| domain     | String         | Domínio do registro de atuenticação por ip.                                                        | SIM        |
| Id         | Integer        | Identificador único do registro.                                                                   | SIM        |
| Principal  | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
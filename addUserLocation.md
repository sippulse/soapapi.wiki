Adicionar um registro permanente para um assinante: UserLocation

URL de Serviço

http://189.90.58.142:8080/SipPulse/UserLocationWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| username   | String         | Login do assinante                                                                                 | SIM        |
| domain     | String         | Dominio do assinante                                                                               | SIM        |
| contact    | String         | Endereço do registro do assinante. Ex.: sip:[username]@[ipaddress]:port                            | SIM        |
| principal  | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
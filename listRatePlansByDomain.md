Listar o Plano de Tarifas associados a um domínio: RatePlansByDomain

URL de Serviço

http://189.90.58.142:8080/SipPulse/RatePlanWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| domain     | String         | Domínio do assinante                                                                               | SIM        |
| principal  | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
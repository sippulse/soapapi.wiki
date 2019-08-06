Listar as Tarifas de Venda de um domínio: RatesByParams

URL de Serviço

http://189.90.58.142:8080/SipPulse/RatePlanWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| Domain      | String         | Domínio das tarifas de venda.                                                                      | SIM        |
| Descripion  | String         | Filtro pela descrição da tarifa.                                                                   | NÃO        |
| RateId      | Integer        | Filtro pelo RateId da tarifa.                                                                      | NÃO        |
| Prefix      | String         | Filtro pelo prefixo da tarifa.                                                                     | NÃO        |
| Principal   | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
Excluir todas as Tarifas de Venda associadas a um RateId: AllRatesByRateId

URL de Serviço

http://189.90.58.142:8080/SipPulse/RateWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| Domain     | String         | Domínio das Tarifas de Venda que serão excluídas.                                                  | SIM        |
| RateId     | Integer        | RateId das Tarifas de Venda que serão excluídas.                                                   | SIM        |
| Principal  | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
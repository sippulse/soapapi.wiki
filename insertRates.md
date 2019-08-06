Incluir novas Tarifas de Venda (em lote) em um domínio: Rate

URL de Serviço

http://189.90.58.142:8080/SipPulse/RateWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| Rate       | List<RateDTO>  | Lista com as Tarifas de Venda que serão incluídas (descrito mais abaixo).                          | SIM        |
| Principal  | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
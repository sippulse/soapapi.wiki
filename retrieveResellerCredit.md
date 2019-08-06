Mostrar saldo de uma revenda: ResellerCredit

URL de Serviço

http://189.90.58.142:8080/SipPulse/ResellerWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| resellerId  | Integer        | Identificador da revenda.                                                                          | SIM        |
| principal   | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
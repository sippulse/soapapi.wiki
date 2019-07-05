Alterar os dados de bilhetagem de um assinante: Alteração de Dados de Bilhetagem do Assinante

URL de Serviço

http://189.90.58.142:8080/SipPulse/SubscriberWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| subscriber  | SubscriberBillingInfoDTO  | Objeto que contém os dados de bilhetagem (descrito mais abaixo).                                   | SIM       |
| principal   | UserPrincipal             | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM       |
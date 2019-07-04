Desativar o recebimento de chamadas: Desativar Recebimento de Chamadas

URL de Serviço

http://189.90.58.142:8080/SipPulse/SubscriberWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| username  | String  | Username do assinante.                                       | SIM       |
| domain    | String  | Domínio do assinante.                                        | SIM       |
| value     | Double  | Valor do crédito que será adicionado na conta do assinante.  | SIM       |
| obs       | String  | Descrição da transação de inclusão de crédito                | SIM       |
Alterar as informações de quota diária de um assinante: DailyQuota

URL de Serviço

http://189.90.58.142:8080/SipPulse/SubscriberWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| username            | String         | Username do assinante.                                                                                                            | SIM        |
| domain              | String         | Domínio do Assinante                                                                                                              | SIM        |
| dailyQuota          | Boolean        | Flag que indica a ativação ou não do recurso                                                                                      | SIM        |
| dailyQuotaType      | String         | Tipo de controle de quota diária.  Valores possíveis: M: Limita a quota diária em minutos. V:  Limita a quota diária em valores.  | SIM        |
| dailyQuotaLimit     | Double         | Valor limite de uso diário, com base no tipo definido acima.                                                                      | SIM        |
| dailyQuotaConsumed  | Double         | Valor da quota consumido até o momento.                                                                                           | SIM        |
| principal           | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).                                 | SIM        |
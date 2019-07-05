Ativar o voicemail de um assinante: Ativar Voicemail do Assinante

URL de Serviço

http://189.90.58.142:8080/SipPulse/SubscriberWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| username           | String         | Username do assinante.                                                                             | SIM       |
| domain             | String         | Domínio do usuário.                                                                                | SIM       |
| voicemailPassword  | Long           | Senha numérica do voicemail do assinante.                                                          | SIM       |
| principal          | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM       |
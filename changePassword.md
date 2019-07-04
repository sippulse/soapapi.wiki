Trocar a senha de um assinante: Trocar senha de Assinantes

URL de Serviço

http://189.90.58.142:8080/SipPulse/SubscriberWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| username            | String        | Username do assinante.                                                                             | SIM       |
| domain              | String        | Domínio do assinante.                                                                              | SIM       |
| actualPassword      | String        | Senha atual do assinante.                                                                          | SIM       |
| newPassword         | String        | Nova senha a ser atribuída ao assinante.                                                           | SIM       |
| confirmNewPassword  | String        | Confirmação da nova senha.                                                                         | SIM       |
| principal           | UserPrincial  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM       |
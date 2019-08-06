Trocar a senha  de um assinante: CustomerPassword

URL de Serviço

http://189.90.58.142:8080/SipPulse/CustomerWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| username            | String  | Login do assinante                        | SIM        |
| domain              | String  | Domínio do assinante na plataforma        | SIM        |
| actualPassword      | String  | Senha atual de autenticação do assinante  | SIM        |
| newPassword         | String  | Nova senha do assinante                   | SIM        |
| confirmNewPassword  | String  | Confirmação da nova senha do assinante    | SIM        |
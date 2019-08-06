Autenticar um assinante da plataforma: Authenticate

URL de Serviço

http://189.90.58.142:8080/SipPulse/CustomerWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| username   | String         | Login do assinante                                                                                 | SIM        |
| domain     | String         | Domínio do assinante na plataforma                                                                 | SIM        |
| password   | String         | Senha de autenticação do assinante                                                                 | SIM        |
| Principal  | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
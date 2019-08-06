Inserir as autenticações por IP de um assinante: Addresses

URL de Serviço

http://189.90.58.142:8080/SipPulse/AddressWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| accountcode  | String         | Accountcode do assinante. Ex.: username@domain                                                     | SIM        |
| contextinfo  | String         | [não obrigatório, gerado pelo sistema]                                                             | NÃO        |
| domain       | String         | Domínio do assinante                                                                               | SIM        |
| group        | String         | [não obrigatório, gerado pelo sistema]                                                             | NÃO        |
| Id           | Integer        | [não obrigatório, gerado pelo sistema no evento de inclusão]                                       | NÃO        |
| ipAddress    | String         | endereço ip para autorização                                                                       | SIM        |
| mask         | Integer        | máscara que será aplicada ao endereço ip,normalmente o valor 32.                                   | SIM        |
| method       | String         | pode ser informado os seguintes valores [iponly, techprefix, ip+cpt, ip+cli]                       | SIM        |
| pattern      | String         | [não obrigatório, gerado pelo sistema no evento de inclusão]                                       | NÃO        |
| port         | Integer        | porta padrão para autenticação, para liberar todas, informe o valor 0 (zero).                      | SIM        |
| protocol     | String         | pode ser informado os seguintes valores [tcp, udp, tls, any] normalmente usa-se any.               | SIM        |
| username     | String         | Username do assinante                                                                              | SIM        |
| techprefix   | String         | é obrigatório quando usa-se os methods techprefix e ip+cpt.                                        | SIM        |
| Principal    | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
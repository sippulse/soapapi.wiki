Alterar autenticações por IP de um assinante: Addresses

URL de Serviço

http://189.90.58.142:8080/SipPulse/AddressesWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| Accountcode  | String         | Accountcode do assinante. Ex.: username@domain                                                     | SIM        |
| Contextinfo  | String         | [não obrigatório, gerado pelo sistema]                                                             | NÃO        |
| Domain       | String         | Domínio do assinante                                                                               | SIM        |
| Group        | String         | [não obrigatório, gerado pelo sistema]                                                             | NÃO        |
| Id           | Integer        | Identificador único do registro, deve ser informado no momento da alteração                        | SIM        |
| ipAddress    | String         | endereço ip para autorização                                                                       | SIM        |
| Mask         | Integer        | máscara que será aplicada ao endereço ip,normalmente o valor 32.                                   | SIM        |
| Method       | String         | pode ser informado os seguintes valores [iponly, techprefix, ip+cpt, ip+cli]                       | SIM        |
| Pattern      | String         | [não obrigatório, gerado pelo sistema no evento de inclusão]                                       | NÃO        |
| Port         | Integer        | porta padrão para autenticação, para liberar todas, informe o valor 0 (zero).                      | SIM        |
| Protocol     | String         | pode ser informado os seguintes valores [tcp, udp, tls, any] normalmente usa-se any.               | SIM        |
| Username     | String         | Username do assinante                                                                              | SIM        |
| Techprefix   | String         | é obrigatório quando usa-se os methods techprefix e ip+cpt.                                        | SIM        |
| Principal    | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
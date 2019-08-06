Excluir um DID associado a um assinante: Did

URL de Serviço

http://189.90.58.142:8080/SipPulse/DidWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| didId      | Integer        | Identificador do DID que será excluído.                                                            | SIM        |
| principal  | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
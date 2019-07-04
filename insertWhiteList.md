Incluir um novo número na whitelist: WhiteList

URL de Serviço

http://189.90.58.142:8080/SipPulse/WhiteListWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------| 
| username  | String        | Identificação do Assinante.                                                                       | SIM       | 
| domain    | String        | Domínio do Assinante.                                                                             | SIM       | 
| prefix    | String        | Número que será cadastrado na whitelist.                                                          | SIM       | 
| principal | UserPrincipal | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo). | SIM       | 
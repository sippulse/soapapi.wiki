Inserir usuário: SubscriberWS 

URL de Serviço

http://189.90.58.142:8080/SipPulse/DBAliasesWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

| Parâmetro | Tipo          | Descrição                                | Requerido |                                                                                
|:----------|:--------------|:-----------------------------------------|:----------| 
| dbAliases | DbAliases     | Contém os dados do alias de um assinante.| SIM       |                                                         
| principal | UserPrincipal | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo). | SIM       | 
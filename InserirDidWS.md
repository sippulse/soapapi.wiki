Inserir Número Entrante (DID): DidWS

URL de Serviço

http://189.90.58.142:8080/SipPulse/DidWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro            | Tipo          | Descrição                                  | Requerido   |   
|:---------------------|:--------------|:-------------------------------------------|:------------| 
| accountCode          | String        | Conta do assinante que possui o Did.       | SIM         |
| aliasUsername        | String        | Número recebido da operadora. E164 ou N10. | SIM         |                             
| username             | String        | Usuário associado ao DID.                  | SIM         |                                         
| domain               | String        | Domínio de destino do DID.                 | SIM         |                                               
| monthlySubscription  | Double        | Valor da mensalidade do Did, caso exista.  | SIM         |                                                      
| reverseBilling       | Boolean       | Flag que ativa a bilhetagem reversa.       | SIM         |                          
| principal            | UserPrincipal | Objeto com as credenciais de login do SOAP.| SIM         |
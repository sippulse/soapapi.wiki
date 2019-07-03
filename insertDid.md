Inserir usuário: SubscriberWS 

URL de Serviço

http://189.90.58.142:8080/SipPulse/DidWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro           | Tipo          | Descrição                                                                            
| Requerido | 

|:---------------------|:---------------|:---------------------------------------------------------------------------------------------------|:-----------:| 

| accountCode         | String        | Account Code do assinante que possui o Did.                                                       | SIM       | 

| aliasUsername       | String        | Número do Did que será utilizado na rede pública. Ex: 1130258080.                                 | SIM       | 

| username            | String        | Usuário de destino de entrega da chamada ao Did.                                                  | SIM       | 

| domain              | String        | Domínio de destino de entrega da chamada ao Did.                                                  | SIM       | 

| monthlySubscription | Double        | Valor da mensalidade do Did, caso exista.                                                         | NÃO       | 

| reverseBilling      | Boolean       | Flag que ativa a bilhetagem reversa. Utilizado apenas para números 0800.                          | NÃO       | 

| principal           | UserPrincipal | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo). | SIM       | 
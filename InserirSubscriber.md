Inserir usuário: SubscriberWS 

URL de Serviço

http://189.90.58.142:8080/SipPulse/SubscriberWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetros          | Tipo    | Descrição                                                         | Mandatorio      | 
|:--------------------|:--------|:------------------------------------------------------------------|:---------|
|username             |String   | Username do assinante                                             | SIM      |
|domain               |String   | Domínio do assinante(Recuperar via serviço DomainWS               | SIM      |
|password             |String   | Senha do Assinante                                                | SIM      |
|profile              |String   | Perfil do assinante do sistema(recuperar via ProfileWS)           | SIM      |
|ratePlanId           |Integer  | Identificador do plano de tarifas do assinante                    | SIM      |
|emailAddress         |String   | E-mail do assinante                                               | SIM      |
|countryCode          |String   | Código de País                                                    | SIM      |
|areaCode             |String   | Código de área ou Código Nacional CN                              | SIM      |
|callLimit            |Integer  | Limite de chamadas simultâneas                                    | SIM      |
|voicemail            |boolean  | Correio de voz ativo ou não                                       | SIM      |
|resellerId           |Integer  | Id da revenda associada ao assinante. Caso não existir passar 0   | SIM      |
|passwordPortal       |String   | String da senha do password do portal                             | SIM      |
|contractNumber       |String   | Numero de contrato do assinante                                   | NÃO      |
|firstName            |String   | Nome do Assinante                                                 | NÃO      |
|lastName             |String   | Sobrenome do assinante                                            | NÃO      |
|document             |String   | Número do Documento do Assinante. Normalmente o CPF               | NÃO      |
|address              |String   | Endereço do Assinante                                             | NÃO      |
|number               |String   | Número do Endereço do Assinante                                   | NÃO      |
|complement           |String   | Complemento do Endereço do Assinante                              | NÃO      |            
|quarter              |String   | Bairro do Endereço do Assinante                                   | NÃO      |   
|city                 |String   | Cidade do Endereço do Assinante                                   | NÃO      |
|state                |String   | Estado do Endereço do Assinante                                   | NÃO      |
|zip                  |String   | CEP do Endereço do Assinante                                      | NÃO      |
|phone                |String   | Telefone de Contato do Assinante                                  | NÃO      |
|mobile               |String   | Telefone Celular de Contato do Assinante                          | NÃO      |
|voicemailPassword    |String   | Senha para o serviço de correio de voz                            | NÃO      |
|resellerBillingType  |String   | Tipo de bilhetagem. 0 Markup / 1 Plano de tarifas Default 0.      | NÃO      |
|resellerMarkup       |Double   | Valor de Markup caso a conta seja revenda com Mkp. Default 0.0    | NÃO      |
|resellerRateplanId   |Integer  |                                                                   | NÃO      |
|rpid                 |String   | Número de Identificação para chamadas originadas pelo Assinante   | NÃO      |
|callFwd              |String   | Número siga-me Incondicional. Ex.: sip:1000@sippulse.com          | NÃO      |
|fwdBusy              |String   | Número siga-me Ocupado. Ex.: sip:1000@sippulse.com                | NÃO      |
|noAnswer             |String   | Número siga-me Não disponível. Ex.: sip:1000@sippulse.com         | NÃO      |
|activeIncomingCalls  |Boolean  | Habilitado ou não p/ receber chamadas. Default: true              | NÃO      |
|activeOutgoingCalls  |Boolean  | Habilitado ou não p/ realizar chamadas. Default: true             | NÃO      |
|blockCollectCalls    |Boolean  | Habilitado ou não p/ realizar chamadas. Default: true             | NÃO      |
|blockAnonymousCalls  |Boolean  | Habilitado ou não p/ realizar chamadas. Default: true             | NÃO      |
|lowCreditNotification|Boolean  | Habilitado ou não p/ realizar chamadas. Default: true             | NÃO      |
|lowCreditLimit       |Double   | Valor mínimo de crédito para ativação do aviso. Default 0.0.      | NÃO      |

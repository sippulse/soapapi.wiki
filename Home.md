# Bem vindo API Wiki SIPPulse.

### Operações da API:

Inserir usuário: SubscriberWS 

URL de Serviço

http://189.90.58.142:8080/SipPulse/SubscriberWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetros          | Tipo    | Descrição                                               | Mandatório |
|---------------------|:-------:|:-------------------------------------------------------:|-----------:|
|username             |String   | Username do assinante                                   | SIM        |
|domain               |String   | Domínio do assinante(Recuperar via serviço DomainWS     | SIM        |
|password             |String   | Senha do Assinante                                      | SIM        |
|profile              |String   | Perfil do assinante do sistema(recuperar via ProfileWS) | SIM        |
|rateplanId           |Integer  | Identificador do plano de tarifas do assinante          | SIM        |
|emailAddress         |String   | E-mail do assinante                                     | SIM        |
|countryCode          |String   | Código de País                                          | SIM        |
|areaCode             |String   | Código de área ou Código Nacional CN                    | SIM        |
|callLimit            |Integer  | Limite de chamadas simultâneas                          | SIM        |
|voicemail            |boolean  | Correio de voz ativo ou não                             | SIM        |
|contractNumber       |String   | Numero de contrato do assinante                         | NÃO        |
|firstName            |String   | Nome do Assinante                                       | NÃO        |
|lastName             |String   | Sobrenome do assinante                                  | NÃO        |
|document             |String   | Número do Documento do Assinante. Normalmente o CPF     | NÃO        |
|address              |String   | Endereço do Assinante                                   | NÃO        |
|number               |String   | Número do Endereço do Assinante                         | NÃO        |
|complement           |String   | Complemento do Endereço do Assinante                
|quarter              |String   |
|city                 |String   |
|state                |String   |
|zip                  |String   |
|phone                |String   |
|mobile               |String   |
|voicemailPassword
|resellerId
|resellerBillingType
|resellerMarckup
|resellerRateplanId
|rpid
|callFwd
|fwdBusy
|noAnswer
|activeIncomingCalls
|activeOutgoingCalls
|blockCollectCalls
|blockAnonymousCalls
|lowCreditNotification
|lowCreditLimit

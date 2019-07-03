# Bem vindo API Wiki SIPPulse.

### Operações da API:

Inserir usuário: SubscriberWS 

URL de Serviço

http://189.90.58.142:8080/SipPulse/SubscriberWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetros          | Tipo    | Descrição                                            | Mandatório |
|---------------------|:-------:|:----------------------------------------------------:|-----------:|
|username             |String   | Username do assinante                                | SIM        |
|domain               |String   | Domínio do assinante(Recuperar via serviço DomainWS  
|password             |String   |
|profile              |String   |
|rateplanId           |Integer  |
|emailAddress         |String   |
|contractNumber       |String   |
|firstName            |String   |
|lastName             |String   |
|document             |String   |
|address              |String   |
|number               |String   |
|complement           |String   |
|quarter              |String   |
|city                 |String   |
|state                |String   |
|zip                  |String   |
|phone                |String   |
|mobile               |String   |
|countryCode          |String   |
|areaCode             |String   |
|callLimit            |Integer  |
|voicemail            |boolean  |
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

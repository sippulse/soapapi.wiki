# WebService SIPPulse PCRT 

O WebService da SIPPulse funciona baseado no padrão [**SOAP**](https://pt.wikipedia.org/wiki/SOAP) sendo assim é necessário por parte do cliente que seu sistema ERP ou CRM seja integrado falando SOAP diretamente com o servidor de aplicação da SIPPulse.

Recomendamos o uso do [**SOAPUI**](https://www.soapui.org/downloads/soapui.html) para testes da API, ou qualquer biblioteca que fale **SOAP**.

Para que a integração funcione não é necessário nenhuma intervenção do Suporte no sistema. É necessário criar um usuário nele.

![](https://github.com/sippulse/soapapi/blob/master/images/integracao.png)

As nos exemplos de código usamos a library zeep no Python e a library soap no NodeJS.

As requisições são mediadas através da porta 8080 e a lista de operações disponíveis na API encontra se abaixo.


### Operações da API:

Inserir usuário: [**SubscriberWS**](https://github.com/sippulse/soapapi/wiki/InserirSubscriber)

Exemplo de código: [**Here**](https://github.com/sippulse/soapapi/blob/master/python3-code/api_insert_subscriber.py)

Listar os domínios ativos: [**DomainWS**](https://github.com/sippulse/soapapi/wiki/listDomains)

Listar os profiles associados a um domínio: [**ProfileWS**](https://github.com/sippulse/soapapi/wiki/listProfilesByDomain)

Ativar um assinante: [**Subscriber**](https://github.com/sippulse/soapapi/wiki/activateSubscriber)

Desativar um assinante: [**Subscriber**](https://github.com/sippulse/soapapi/wiki/blockSubscriber)

Desativar o aviso de saldo baixo: [**LowCreditNotification**](https://github.com/sippulse/soapapi/wiki/blockLowCreditNotification)

Ativar o recurso de chamadas privadas: [**PrivacyCalls**](https://github.com/sippulse/soapapi/wiki/activatePrivacyCalls)

Desativar o recurso de chamadas privadas: [**PrivacyCalls**](https://github.com/sippulse/soapapi/wiki/blockPrivacyCalls)

Ativar a execução de chamadas: [**OutgoingCalls**](https://github.com/sippulse/soapapi/wiki/activateOutgoingCalls)

Desativar a execução de chamadas: [**OutgoingCalls**](https://github.com/sippulse/soapapi/wiki/blockOutgoingCalls)

Ativar o recebimento de chamadas: [**IncommingCalls**](https://github.com/sippulse/soapapi/wiki/activateIncommingCalls)

Desativar o recebimento de chamadas: [**IncommingCalls**](https://github.com/sippulse/soapapi/wiki/blockIncommingCalls)

Bloquear o recebimento de chamadas a cobrar: [**CollectCalls**](https://github.com/sippulse/soapapi/wiki/blockCollectCalls)

Desbloquear o recebimento de chamadas a cobrar: [**CollectCalls**](https://github.com/sippulse/soapapi/wiki/activateCollectCalls)

Bloquear o recebimento de chamadas anônimas: [**AnonymousCalls**](https://github.com/sippulse/soapapi/wiki/blockAnonymousCalls)

Desbloquear o recebimento de chamadas anônimas: [**AnonymousCalls**](https://github.com/sippulse/soapapi/wiki/activateAnonymousCalls)

Ativar o recurso de ocultação de topologia para chamadas realizadas: [**TopologyHiding**](https://github.com/sippulse/soapapi/wiki/activateTopologyHiding)

Inativar o recurso de ocultação de topologia para chamadas realizadas: [**TopologyHiding**](https://github.com/sippulse/soapapi/wiki/blockTopologyHiding)

Ativar o recurso de geração de estatísticas diárias: [**DailyStatistics**](https://github.com/sippulse/soapapi/wiki/activateDailyStatistics)

Bloquear o recurso de geração de estatísticas diárias: [**DailyStatistics**](https://github.com/sippulse/soapapi/wiki/blockDailyStatistics)

Adicionar créditos na conta: [**Credit**](https://github.com/sippulse/soapapi/wiki/addCredit)

Incluir um assinante: [**Subscriber**](https://github.com/sippulse/soapapi/wiki/insertSubscriber)

Alterar os dados de um assinante: [**Subscriber**](https://github.com/sippulse/soapapi/wiki/updateSubscriber)

Consultar saldo de um assinante: [**Credit**](https://github.com/sippulse/soapapi/wiki/retrieveCredit)

Trocar a senha de um assinante: [**Password**](https://github.com/sippulse/soapapi/wiki/changePassword)

Trocar o profile de um assinante: [**Profile**](https://github.com/sippulse/soapapi/wiki/changeProfile)

Remover um assinante: [**Subscriber**](https://github.com/sippulse/soapapi/wiki/removeSubscriber)

Consultar senha de um assinante: [**Password**](https://github.com/sippulse/soapapi/wiki/retrievePassword)

Recuperar os dados de um assinante: [**Subscriber**](https://github.com/sippulse/soapapi/wiki/retrieveSubscriber)

Alterar os dados de bilhetagem de um assinante: [**SubscriberBillingInfo**](https://github.com/sippulse/soapapi/wiki/updateSubscriberBillingInfo)

Alterar os dados de Classe V de um assinante: [**SubscriberClassV**](https://github.com/sippulse/soapapi/wiki/updateSubscriberClassV)

Alterar os dados de Serviços de um assinante: [**SubscriberServices**](https://github.com/sippulse/soapapi/wiki/updateSubscriberServices)

Ativar o voicemail de um assinante: [**Voicemail**](https://github.com/sippulse/soapapi/wiki/activateVoicemail)

Desativar o voicemail de um assinante: [**Voicemail**](https://github.com/sippulse/soapapi/wiki/blockVoicemail)

Adicionar um alias a um assinante: [**DBAliases**](https://github.com/sippulse/soapapi/wiki/insertDBAliases)

Remover um alias a um assinante: [**DBAliases**](https://github.com/sippulse/soapapi/wiki/deleteDBAliases)

Recuperar as informações de quota diária de um assinante: [**DailyQuota**](https://github.com/sippulse/soapapi/wiki/retrieveDailyQuota)

Alterar as informações de quota diária de um assinante: [**DailyQuota**](https://github.com/sippulse/soapapi/wiki/updateDailyQuota)

Inserir Número Entrante (DID): [**DidWS**](https://github.com/sippulse/soapapi/wiki/InserirDidWS)

Incluir um novo DID associado a um assinante: [**Did**](https://github.com/sippulse/soapapi/wiki/insertDid)

Excluir um DID associado a um assinante: [**Did**](https://github.com/sippulse/soapapi/wiki/deleteDid)

Listar os DID's associados a um assinante: [**ByAcc**](https://github.com/sippulse/soapapi/wiki/listByAcc)

Listar os DID's disponíveis: [**AvailablesNumbers**](https://github.com/sippulse/soapapi/wiki/listAvailablesNumbers)

Incluir uma nova Revenda: [**Reseller**](https://github.com/sippulse/soapapi/wiki/insertReseller)

Excluir uma Revenda: [**Reseller**](https://github.com/sippulse/soapapi/wiki/deleteReseller)

Listar as Revendas de um domínio: [**ByDomain**](https://github.com/sippulse/soapapi/wiki/listByDomain)

Adicionar créditos na conta de uma revenda: [**ResellerCredit**](https://github.com/sippulse/soapapi/wiki/addResellerCredit)

Mostrar saldo de uma revenda: [**ResellerCredit**](https://github.com/sippulse/soapapi/wiki/retrieveResellerCredit)

Incluir um novo número na whitelist do assinante: [**WhiteList**](https://github.com/sippulse/soapapi/wiki/insertWhiteList)

Excluir um número da lista whitelist do assinante: [**WhiteList**](https://github.com/sippulse/soapapi/wiki/deleteWhiteList)

Listar os WhiteList's  associados a um assinante: [**WhiteList**](https://github.com/sippulse/soapapi/wiki/listWhiteList)

Listar o Plano de Tarifas associados a um domínio: [**RatePlan**](https://github.com/sippulse/soapapi/wiki/listRatePlansByDomain)

Incluir um Plano de Tarifas associados a um domínio: [**RatePlan**](https://github.com/sippulse/soapapi/wiki/insertRatePlan)

Alterar um Plano de Tarifas associados a um domínio: [**RatePlan**](https://github.com/sippulse/soapapi/wiki/updateRatePlan)

Remover um Plano de Tarifas associados a um domínio: [**RatePlan**](https://github.com/sippulse/soapapi/wiki/removeRatePlan)

Listar as Tarifas de Venda de um domínio: [**RatesByParams**](https://github.com/sippulse/soapapi/wiki/listRatesByParams)

Incluir novas Tarifas de Venda (em lote) em um domínio: [**Rate**](https://github.com/sippulse/soapapi/wiki/insertRates)

Excluir uma Tarifa de Venda: [**Rate**](https://github.com/sippulse/soapapi/wiki/removeRate)

Excluir todas as Tarifas de Venda associadas a um RateId: [**AllRatesByRateId**](https://github.com/sippulse/soapapi/wiki/removeAllRatesByRateId)

Listar o Plano de Discagem associado a um domínio: [**DialplansByDomain**](https://github.com/sippulse/soapapi/wiki/listDialplansByDomain)

Adicionar um Account Group: [**AccountGroup**](https://github.com/sippulse/soapapi/wiki/addAccountGroup)

Recuperar um Account Group: [**AccountGroup**](https://github.com/sippulse/soapapi/wiki/retrieveAccountGroup)

Remover um Account Group: [**AccountGroup**](https://github.com/sippulse/soapapi/wiki/removeAccountGroup)

Autenticar um assinante: [**Authenticate**](https://github.com/sippulse/soapapi/wiki/authenticate)

Trocar a senha de um assinante: [**CustomerPassword**](https://github.com/sippulse/soapapi/wiki/changeCustomerPassword)

Recuperar o crédito atual de um assinante: [**CustomerCredit**](https://github.com/sippulse/soapapi/wiki/retrieveCustomerCredit)

Listar os registros de um assinante: [**UserLocations**](https://github.com/sippulse/soapapi/wiki/listUserLocations)

Adicionar um registro permanente para um assinante: [**UserLocation**](https://github.com/sippulse/soapapi/wiki/addUserLocation)

Remover um registro permanente para um assinante: [**UserLocation**](https://github.com/sippulse/soapapi/wiki/removeUserLocation)

Listar as autenticações por IP de um assinante: [**Addresses**](https://github.com/sippulse/soapapi/wiki/listAddresses)

Inserir as autenticações por IP de um assinante: [**Addresses**](https://github.com/sippulse/soapapi/wiki/insertAddresses)

Alterar autenticações por IP de um assinante: [**Addresses**](https://github.com/sippulse/soapapi/wiki/updateAddresses)

Excluir autenticações por IP de um assinante: [**Addresses**](https://github.com/sippulse/soapapi/wiki/removeAddresses)

Listar os huntgroups associados a um domínio: [**HuntGroups**](https://github.com/sippulse/soapapi/wiki/listHuntGroups)

Inserir um novo huntgroup: [**HuntGroups**](https://github.com/sippulse/soapapi/wiki/insertHuntGroups)

Alterar um huntgroup: [**HuntGroups**](https://github.com/sippulse/soapapi/wiki/updateHuntGroups)

Excluir um huntgroup: [**HuntGroups**](https://github.com/sippulse/soapapi/wiki/removeHuntGroup)

Objeto UserPrincipal: [**Atributos**](https://github.com/sippulse/soapapi/wiki/UserPrincipal)

Objeto SubscriberBillingInfoDTO: [**Atributos**](https://github.com/sippulse/soapapi/wiki/SubscriberBillingInfoDTO)

Objeto SubscriberClassVDTO: [**Atributos**](https://github.com/sippulse/soapapi/wiki/SubscriberClassVDTO)

Objeto SubscriberServicesDTO: [**Atributos**](https://github.com/sippulse/soapapi/wiki/SubscriberServicesDTO)

Objeto RateDTO: [**Atributos**](https://github.com/sippulse/soapapi/wiki/RateDTO)
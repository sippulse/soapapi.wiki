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

Inserir Número Entrante (DID): [**DidWS**](https://github.com/sippulse/soapapi/wiki/InserirDidWS)

Incluir uma nova Revenda (Reseller): [**Reseller**](https://github.com/sippulse/soapapi/wiki/insertReseller)

Incluir um novo número na whitelist: [**WhiteList**](https://github.com/sippulse/soapapi/wiki/insertWhiteList)

Incluir um Plano de Tarifas: [**RatePlan**](https://github.com/sippulse/soapapi/wiki/insertRatePlan)

Excluir uma Tarifa de Venda: [**Rate**](https://github.com/sippulse/soapapi/wiki/insertRates)

Listar as autenticações por IP: [**Addresses**](https://github.com/sippulse/soapapi/wiki/insertAddresses)

Inserir um novo huntgroup: [**HuntGroups**](https://github.com/sippulse/soapapi/wiki/insertHuntGroups)

Listar os domínios ativos: [**DomainWS**](https://github.com/sippulse/soapapi/wiki/listDomains)

Listar os profiles associados a um domínio: [**ProfileWS**](https://github.com/sippulse/soapapi/wiki/listProfilesByDomain)

Ativar um assinante: [**Ativar Assinantes**](https://github.com/sippulse/soapapi/wiki/activateSubscriber)

Desativar um assinante: [**Desativar Assinantes**](https://github.com/sippulse/soapapi/wiki/blockSubscriber)

Desativar o aviso de saldo baixo: [**Desativar Notificação de Saldo Baixo**](https://github.com/sippulse/soapapi/wiki/blockLowCreditNotification)

Ativar o recurso de chamadas privadas: [**Ativar Chamadas Privadas**](https://github.com/sippulse/soapapi/wiki/activatePrivacyCalls)

Desativar o recurso de chamadas privadas: [**Desativar Chamadas Privadas**](https://github.com/sippulse/soapapi/wiki/blockPrivacyCalls)

Ativar a execução de chamadas: [**Ativar Execução de Chamadas**](https://github.com/sippulse/soapapi/wiki/activateOutgoingCalls)

Desativar a execução de chamadas: [**Desativar Execução de Chamadas**](https://github.com/sippulse/soapapi/wiki/blockOutgoingCalls)

Ativar o recebimento de chamadas: [**Ativar Recebimento de Chamadas**](https://github.com/sippulse/soapapi/wiki/activateIncommingCalls)

Desativar o recebimento de chamadas: [**Desativar Recebimento de Chamadas**](https://github.com/sippulse/soapapi/wiki/blockIncommingCalls)

Bloquear o recebimento de chamadas a cobrar: [**Bloquear Chamadas a Cobrar**](https://github.com/sippulse/soapapi/wiki/blockCollectCalls)

Desbloquear o recebimento de chamadas a cobrar: [**Desbloquear Chamadas a Cobrar**](https://github.com/sippulse/soapapi/wiki/activateCollectCalls)

Bloquear o recebimento de chamadas anônimas: [**Bloquear Chamadas Anônimas**](https://github.com/sippulse/soapapi/wiki/blockAnonymousCalls)

Desbloquear o recebimento de chamadas anônimas: [**Desbloquear Chamadas Anônimas**](https://github.com/sippulse/soapapi/wiki/activateAnonymousCalls)

Ativar o recurso de ocultação de topologia para chamadas realizadas: [**Ativar Ocultação de Topologia**](https://github.com/sippulse/soapapi/wiki/activateTopologyHiding)

Inativar o recurso de ocultação de topologia para chamadas realizadas: [**Bloquear Ocultação de Topologia**](https://github.com/sippulse/soapapi/wiki/blockTopologyHiding)

Ativar o recurso de geração de estatísticas diárias: [**Ativar Geração de Estatísticas Diárias**](https://github.com/sippulse/soapapi/wiki/activateDailyStatistics)

Bloquear o recurso de geração de estatísticas diárias: [**Bloquear Geração de Estatísticas Diárias**](https://github.com/sippulse/soapapi/wiki/blockDailyStatistics)

Adicionar créditos na conta: [**Adicionar Créditos para Assinantes**](https://github.com/sippulse/soapapi/wiki/addCredit)

Incluir um assinante: [**Incluir Novos Assinantes**](https://github.com/sippulse/soapapi/wiki/insertSubscriber)

Alterar os dados de um assinante: [**Alteração de Assinantes**](https://github.com/sippulse/soapapi/wiki/updateSubscriber)

Consultar saldo de um assinante: [**Consultar Saldo do Assinante**](https://github.com/sippulse/soapapi/wiki/retrieveCredit)

Trocar a senha de um assinante: [**Trocar senha de Assinantes**](https://github.com/sippulse/soapapi/wiki/changePassword)

Trocar o profile de um assinante: [**Trocar Profile do Assinante**](https://github.com/sippulse/soapapi/wiki/changeProfile)

Remover um assinante: [**Remover Assinante**](https://github.com/sippulse/soapapi/wiki/removeSubscriber)

Consultar senha de um assinante: [**Consultar Senha do Assinante**](https://github.com/sippulse/soapapi/wiki/retrievePassword)

Recuperar os dados de um assinante: [**Recuperar Dados do Assinante**](https://github.com/sippulse/soapapi/wiki/retrieveSubscriber)

Alterar os dados de bilhetagem de um assinante: [**Alteração de Dados de Bilhetagem do Assinante**](https://github.com/sippulse/soapapi/wiki/updateSubscriberBillingInfo)

Alterar os dados de Classe V de um assinante: [**Alteração de Dados Classe V do Assinante**](https://github.com/sippulse/soapapi/wiki/updateSubscriberClassV)

Alterar os dados de Serviços de um assinante: [**Alteração de Dados de Serviços do Assinante**](https://github.com/sippulse/soapapi/wiki/updateSubscriberServices)

Ativar o voicemail de um assinante: [**Ativar Voicemail do Assinante**](https://github.com/sippulse/soapapi/wiki/activateVoicemail)

Desativar o voicemail de um assinante: [**Desativar Voicemail do Assinante**](https://github.com/sippulse/soapapi/wiki/blockVoicemail)

Adicionar um alias a um assinante: [**Adicionar Alias de Assinante**](https://github.com/sippulse/soapapi/wiki/insertDBAliases)

Remover um alias a um assinante: [**Remover Alias de Assinante**](https://github.com/sippulse/soapapi/wiki/deleteDBAliases)

Recuperar as informações de quota diária de um assinante: [**Recuperar Quota Diária**](https://github.com/sippulse/soapapi/wiki/retrieveDailyQuota)
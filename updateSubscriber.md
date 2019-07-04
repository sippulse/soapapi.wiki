Alterar os dados de um assinante: Alteração de Assinantes

URL de Serviço

http://189.90.58.142:8080/SipPulse/SubscriberWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| password           | String   | Senha do assinante.                                                                                                    | SIM       |
| profile            | String   | Perfil do Assinante no sistema. (recuperar via serviço ProfileWS)                                                      | SIM       |
| rateplanId         | Integer  | Identificador do plano de tarifas do assinante. Caso não informado, o sistema utilizará o plano associado ao profile.  | NÃO       |
| emailAddress       | String   | Email do Assinante.                                                                                                    | SIM       |
| contractNumber     | String   | Número de contrato do assinante.                                                                                       | NÃO       |
| firstName          | String   | Nome do Assinante.                                                                                                     | NÃO       |
| lastName           | String   | Sobrenome do assinante.                                                                                                | NÃO       |
| document           | String   | Número do Documento do Assinante.                                                                                      | NÃO       |
| address            | String   | Endereço do Assinante.                                                                                                 | NÃO       |
| number             | String   | Número do Endereço do Assinante.                                                                                       | NÃO       |
| complement         | String   | Complemento do Endereço do Assinante.                                                                                  | NÃO       |
| quarter            | String   | Bairro do Endereço do Assinante.                                                                                       | NÃO       |
| city               | String   | Cidade do Endereço do Assinante.                                                                                       | NÃO       |
| state              | String   | Estado do Endereço do Assinante.                                                                                       | NÃO       |
| zip                | String   | CEP do Endereço do Assinate.                                                                                           | NÃO       |
| phone              | String   | Telefone de Contato do Assinante.                                                                                      | NÃO       |
| mobile             | String   | Telefone Celular de Contato do Assinante.                                                                              | NÃO       |
| countryCode        | String   | Código do país do Assinante. Ex. 55 (Brasil)                                                                           | SIM       |
| areaCode           | String   | Código de Área do Assinante. Ex. 11 (São Paulo)                                                                        | SIM       |
| callLimit          | Integer  | Número de Chamadas simultânes que o Assinante poderá executar. Ex. 1                                                   | SIM       |
| voicemail          | boolean  | Flag para ativação do serviço de correio de voz. Ex. 1 (Ativo) ou 0 (Inativo).                                         | SIM       |
| voicemailPassword  | String   | Senha para o serviço de correio de voz.                                                                                | NÃO       |
| rpid               | String   | Número de Identificação para chamadas originadas pelo Assinante.                                                       | NÃO       |
| callFwd            | String   | Endereço sip para o serviço siga-me. Ex.: sip:1000@sippulse.com                                                        | NÃO       |
| fwdBusy            | String   | Endereço sip para o serviço siga-me quando ocupado. Ex.: sip:1000@sippulse.com                                         | NÃO       |
| noAnswer           | String   | Endereço sip para o serviço siga-me quando não atende. Ex.: sip:1000@sippulse.com                                      | NÃO       |
Inserir um novo huntgroup: HuntGroups

URL de Serviço

http://189.90.58.142:8080/SipPulse/HuntGroupWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------| 
| id          | Integer       | [Não deve ser informado no momento da incluão, será gerado automaticamente pelo sistema].                                                                                                                                               | NÃO       | 
| domain      | String        | Dominio do assinante.                                                                                                                                                                                                                   | SIM       | 
| description | String        | Nome do grupo.                                                                                                                                                                                                                          | SIM       | 
| groupList   | String        | Lista de usernames separados por ; (ponto e vírgula) que fazem parte do grupo:   Ex.: joao;maria;jose.                                                                                                                                  | SIM       | 
| method      | String        | Tipo de distribuição das chamadas no grupo.   paralell: Entrega as chamadas para todos os membros do grupo de forma paralela.   serial: Entrega as chamadas para os membros do grupo de forma seqüencial, com base no timeout definido. | SIM       | 
| uri         | String        | [Não deve ser informado no momento da incluão, será gerado automaticamente pelo sistema].                                                                                                                                               | NÃO       | 
| timeout     | Integer       | Tempo para execução da entrega da chamada, com base na método de entrega definido.                                                                                                                                                      | SIM       | 
| Principal   | UserPrincipal | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).                                                                                                                                       | SIM       | 
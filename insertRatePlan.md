Incluir um Plano de Tarifas: RatePlan

URL de Serviço

http://189.90.58.142:8080/SipPulse/RatePlanWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------| 
| name                  | String        | Nome do plano de tarifas.                                                                                                                                                                                              | SIM       | 
| domain                | String        | Dominio associado ao plano de tarifas.                                                                                                                                                                                 | SIM       | 
| rateid                | Integer       | Identificador da tabela de tarifas associada ao plano (Vide Rates).                                                                                                                                                    | SIM       | 
| prepaid               | boolean       | Indica se o plano é PRE-PAGO. Em caso negativo, o plano terá o comportamento de POS-PAGO. Default false.                                                                                                               | SIM       | 
| txConnection          | Integer       | Taxa de Conexão que será aplicada para a tarifação das chamadas. Valores entre 1-60 (em segundos). Default 60.                                                                                                         | SIM       | 
| cadency               | Integer       | Cadência que será aplicada após a Taxa de Conexão para a tarifação das chamadas. Valores entre 1-60 (em segundos). Default 60.                                                                                         | SIM       | 
| freeMinutes           | Integer       | Campo meramente informativo para calculo de franquias. Utilizado por sistemas de CRM. Default 0.                                                                                                                       | NÃO       | 
| markup                | double        | Taxa de Markup que será aplicada na tabela de tarifas associada ao plano. Default 0.0.                                                                                                                                 | NÃO       | 
| blockCallsWithoutRate | boolean       | Flag que indica se o sistema irá bloquear a execução de chamadas para destinos sem uma tarifa de venda associada. Default false.                                                                                       | NÃO       | 
| limitToCreditExpires  | Integer       | Limite de validade (em dias) para os créditos adicionados a uma conta. Válido apenas para planos PRE-PAGO. Default 0.                                                                                                  | NÃO       | 
| txDelay               | Integer       | Taxa de delay (em segundos) para inicio de calculo da duração/abatimento de créditos de uma chamada. Ex. Delay = 3, a chamada será contabilizada somente após o segundo 4. Default 0.                                  | NÃO       | 
| txDiscard             | Integer       | Taxa de descarte (em segundos). O sistema irá descartar as chamadas com tempo igual ou inferior a taxa de descarte configurada. As chamadas acima da taxa de descarte, serão tarifadas com a duração total. Default 0. | NÃO       | 
| principal             | UserPrincipal | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).                                                                                                                      | SIM       | 
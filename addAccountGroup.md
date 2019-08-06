Adicionar um Account Group: AccountGroup

URL de Serviço

http://189.90.58.142:8080/SipPulse/AccountGroupWS?wsdl

IP_SERVER: Endereço do servidor que hospeda o sistema.
PORT: Porta de acesso ao serviço. Geralmente utilizamos a porta 8080.

Parâmetros:

| Parâmetro | Tipo | Descrição | Requerido |                                                                                       
|:----------|:-----|:----------|:----------|
| accountManager  | String         | Account code da conta agrupadora.                                                                  | SIM        |
| managerProfile  | String         | Profile da conta agrupadora.                                                                       | SIM        |
| accounts        | List<String>   | Lista de Account codes que serão beneficiadas pelo agrupamento.                                    | SIM        |
| Principal       | UserPrincipal  | Objeto que contém as credenciais de acesso de um administrador do sistema (descrito mais abaixo).  | SIM        |
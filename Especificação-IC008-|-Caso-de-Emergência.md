Caso de uso:

|| Caso de Uso |
| --- | --- |
| Identificador | IC008  |
| Atores | Principal: Usuário Controlador |
| Sumário | O Usuário Controlador notifica o elevador num caso de emergência |
| Complexidade | Baixa |
| Pré-Condições | Os protocolos de emergência devem estar configurados no sistema do elevador |
| Pós-Condições | O elevador irá realizar o que está programado para fazer no sistema (dependendo do protocolo de emergência) |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

Fluxo Principal do Caso de Uso:

|Fluxo principal|
| --- |
|1 - O usuário notifica o sistema com um número de protocolo de emergência |
|2 - O sistema recebe o protocolo|
|3 - O sistema compara o protocolo com os protocolos pré-cadastrados|
|4 - O elevador realiza a ação que está programado para realizar dependendo do protocolo de emergência |
 
Fluxo Alternativo do Caso de Uso:
|Fluxo Alternativo|
| --- |
|1 - Após o envio do protocolo pelo usuário controlador |
|2 - O Sistema compara com os protocolos pré-cadastrados |
|3 - Se o protocolo não foi cadastrado, o notificara o usuário controlador que não existe esse protocolo de emergência  |


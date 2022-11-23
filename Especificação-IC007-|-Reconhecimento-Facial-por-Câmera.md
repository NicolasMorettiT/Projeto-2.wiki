Caso de uso:

|| Caso de Uso |
| --- | --- |
| Identificador | IC006  |
| Atores | Principal: Elevador |
| Sumário | Reconhecer se o usuário presente no elevador é VIP |
| Complexidade | Baixa |
| Pré-Condições | O Sensor de Reconhecimento Facial (Câmera) deve estar instalado |
| Pós-Condições | O Sensor deve enviar a verificação para o sistema validar no banco de dados |
| Ponto de Inclusão | Não há |
| Ponto de Extensão | Não há |

Fluxo Principal do Caso de Uso:

|Fluxo principal|
| --- |
|1 - O usuário entra no elevador |
|2 - O sistema inicia o reconhecimento facial pelo sensor|
|3 - Envia para o Sistema validar no banco de dados|

Fluxo Alternativo do Caso de Uso:

|Fluxo Alternativo|
| --- |
|1 - Envia para o Sistema validar no banco de dados |
|2 - Na comparação entre dados o usuário não é VIP|
|3 - O Acesso ao andar VIP é negado|




|NRO. REQ. |DESCRIÇÃO                                                       | CLASSIFICAÇÃO |DEPENDÊNCIAS   |ESFORÇO  | RELEVÂNCIA | RISCO
|----------|----------------------------------------------------------------|---------------|---------------|---------|------------|---------
|1         |O usuário deve se cadastrar para poder utilizar o sistema       |     RF        | ###           | Baixo   | Alta       | Alto
|2         |O sistema deve restringir o cadastro somente a mulheres         |     RNF       | 1             | Alto    | Alta       | Alto                
|3         |O usuário deve ter uma opção para solicitar uma viagem          |     RF        | 1             | Baixo   | Alta       | Alto              
|4         |A motorista deve ter uma opção para aceitar uma viagem          |     RF        | 1,3           | Baixo   | Alta       | Alto 
|5         |O usuário deve ter uma opção para cancelar uma viagem           |     RF        | 1,3,4         | Baixo   | Alta       | Alto           
|6         |A motorista deve ter uma opção de finalizar uma viagem realizada|     RF        | 1,4           | Baixo   | Alta       | Alto              
|7         |O usuário deve poder selecionar a forma de pagamento            |     RF        | 1             | Médio   | Alta       | Alto             
|8         |O usuário deve ter a possibilidade de acompanhar o trajeto no mapa   |     RF        | 1,4           | Médio   | Alta       | Médio 
|9         |A motorista deve estar próxima ao usuário que solicitou a viagem   |     RNF        | 3           | Médio   | Média       | Médio          
|10        |O sistema deve informar quando uma viajem for aceita   |     RF        | 1,4           | Médio   | Média       | Médio                 
|11        |O sistema deve possibilitar a avaliação das viagens   |     RF        | 1,6           | Baixo   | Média      | Baixo             
|12        |O usuário pode visualizar a lista de viagens que ele já fez   |     RF        | 1,6           | Baixo   | Baixa       | Baixo 
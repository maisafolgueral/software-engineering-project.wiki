
## Casos de Teste

Método utilizado: Particionamento de equivalências <br/>
Teste: Verificação do mês de cálculo (definição da bandeira e multiplicador da tarifa) <br/>

![range](https://github.com/maisafolgueral/software-engineering-project/assets/83461020/0351b78e-65e0-4598-9548-06d681549820)

### Identificação das classes de equivalência 
- Válidas: 1-3, 4-6, 7-9, 10-12
- Inválidas: <1, >12

### Classes de Saída e Entrada relacionadas
- Saídas: Verde (1-3, 10-12), Amarela (4-6), Vermelha (7-9), Mês inválido (<1, >12)
<br/>


|Entrada                        |Saída Esperada      |
|-------------------------------|--------------------|
|-3                             |Mês inválido        |
|2                              |Verde               |
|4                              |Amarela             |
|9                              |Vermelha            |
|11                             |Verde               |
|15                             |Mês inválido        |


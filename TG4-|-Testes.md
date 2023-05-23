
## Casos de Teste

Método utilizado: Tabela de decisão <br/>

### Identificação causas e efeitos
- Causas: Medição e Mês
- Efeitos: Tarifa e Desconto

Identificados as causas e feitos, damos início à tabela de decisão para assim montarmos os casos de teste.

### Tabela de Decisão

|             |R1      |R2      |R3         |R4      |R5      |R6         |
|-------------|--------|--------|-----------|--------|--------|-----------|
|C1: Medição  |< 300   |< 300   |< 300      |> 300   |> 300   |> 300      |
|C2: Mês      |4-6     |7-9     |1-3, 10-12 |4-6     |7-9     |1-3, 10-12 |
|-------------|--------|--------|-----------|--------|--------|-----------|
|E1: Tarifa    |1,5     |2       |1          |1,5     |2       |1          |
|E2: Desconto |S       |S       |S          |N       |N       |N          |

### Casos de Teste

Casos de   Teste | Entrada 1 (C1) | Entrada 2 (C2) | Saída Esperada
-- | -- | -- | --
CT01 | 250 | 5 | 270
CT02 | 200 | 8 | 288
CT03 | 150 | 1 | 108
CT04 | 350 | 4 | 420
CT05 | 400 | 9 | 640
CT06 | 450 | 10 | 360


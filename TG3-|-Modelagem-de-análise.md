### Especificação de caso de uso
<html>
<body>

<table>
<thead>
<tr>
<th>Elementos de Formulário</th>
<th>Descrição</th>
</tr>
</thead>
<tbody>
<tr>
<td>Identificador</td>
<td>UC01</td>
</tr>
<tr>
<td>Nome</td>
<td>Solicitar viagem</td>
</tr>
<tr>
<td>Atores</td>
<td>Passageira (principal), Motorista (secundário)</td>
</tr>
<tr>
<td>Sumário</td>
<td>A passageira consegue solicitar uma viagem para um determinado destino.</td>
</tr>
<tr>
<td>Pré-condição</td>
<td>A passageira informou o local de embarque, destino e modelo de veículo.</td>
</tr>
<tr>
<td>Pós-condição</td>
<td>A motorista aceitou a solicitação e passageira está aguardando no local de embarque.</td>
</tr>
<tr>
<td>Ponto de Inclusão</td>
<td>Não há</td>
</tr>
<tr>
<td>Ponto de Extensão</td>
<td>Não há</td>
</tr>
<tbody>
</table>

<br/>

<table>
<thead>
<tr>
<th colspan="2">Fluxo principal</th>
</tr>
<tr>
<th>Ações do Ator</th>
<th>Ações do Sistema</th>
</tr>
</thead>
<tbody>
<tr>
<td>1. Passageira informa local de embarque e destino.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>2. Sistema apresenta opções de veículos, informando o preço de cada um.</td>
</tr>

<tr>
<td>3. Passageira seleciona o modelo do veículo.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>4. Sistema apresenta tela de busca por motoristas. <br/> 5. Sistema busca por motoristas próximas ao local de embarque da passageira. <br/> 6. Sistema apresenta tela para motorista aceitar viagem.</td>
</tr>

<tr>
<td>7. Uma motorista aceita a solicitação da viagem.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>8. Sistema envia as informações da motorista para a passageira solicitante. Caso de uso encerrado.</td>
</tr>
<tbody>
</table>

<br/>

<table>
<thead>
<tr>
<th colspan="2">Fluxo alternativo - Sistema não encontra motoristas próximas</th>
</tr>
<tr>
<th>Ator</th>
<th>Sistema</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td>5. Sistema não encontra motoristas disponíveis após determinado período de busca. <br/> 5.1. Sistema apresenta uma tela solicitando que a passageira tente novamente após algum tempo.</td>
</tr>
<tr>
<td>6. A passageira aperta o botão confirmar.</td>
<td>7. Sistema retorna para a tela principal.</td>
</tr>
<tbody>
</table>

<br/>

<table>
<thead>
<tr>
<th colspan="2">Fluxo de exceção - Motorista cancela a viagem</th>
</tr>
<tr>
<th>Ator</th>
<th>Sistema</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td></td>
</tr>
<tbody>
</table>

</body>
</html>

### Diagrama de domínio

### Diagrama de sequência
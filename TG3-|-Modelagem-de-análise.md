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
<th>Ações do Ator</th>
<th>Ações do Sistema</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td>5. Sistema não encontra motoristas disponíveis após determinado período de busca. <br/> 5.1. Sistema apresenta uma tela solicitando que a passageira tente novamente após algum tempo.</td>
</tr>
<tr>
<td>5.2. A passageira aperta o botão confirmar.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>5.3. Retorna ao passo 1.</td>
</tr>
<tbody>
</table>

<br/>

<table>
<thead>
<tr>
<th colspan="2">Fluxo alternativo - Passageira solicita uma viagem com um animal de estimação</th>
</tr>
<tr>
<th>Ações do Ator</th>
<th>Ações do Sistema</th>
</tr>
</thead>
<tbody>
<tr>
<td>3.1. Passageira opta por uma viagem com um animal de estimação.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>3.2. Sistema exibe uma mensagem à passageira informando que a viagem será feita com um animal de estimação e que pode haver uma taxa adicional. <br/> 3.3. Continua no passo 4.</td>
</tr>
<tbody>
</table>

<br/>

<table>
<thead>
<tr>
<th colspan="2">Fluxo de exceção - Informação incorreta</th>
</tr>
<tr>
<th>Ações do Ator</th>
<th>Ações do Sistema</th>
</tr>
</thead>
<tbody>
<tr>
<td>1.1. Passageira informa localização incorreta.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>1.2. Sistema exibe uma mensagem informando que a localização é inválida.</td>
</tr>
<tr>
<td>1.3. Passageira corrige a localização. <br/> 1.4. Continua no passo 2.</td>
<td></td>
</tr>
<tbody>
</table>

<br/>

<table>
<thead>
<tr>
<th colspan="2">Fluxo de exceção - Problemas técnicos de processamento</th>
</tr>
<tr>
<th>Ações do Ator</th>
<th>Ações do Sistema</th>
</tr>
</thead>
<tbody>
<tr>
<td></td>
<td>5.1. Sistema não consegue processar a solicitação de viagem por problemas técnicos.</td>
</tr>
<tr>
<td>5.2. Retorna ao passo 1.</td>
<td></td>
</tr>
<tbody>
</table>

</body>
</html>

### Diagrama de domínio
<img src="https://github.com/maisafolgueral/software-engineering-project/blob/main/ES%20-%20TG3%20-%20DIAGRAMA%20DOMINIO.png?raw=true"/> <br/>

### Diagrama de sequência
<img src="https://github.com/maisafolgueral/software-engineering-project/blob/main/ES%20-%20TG3%20-%20DIAGRAMA%20SEQUENCIA.png?raw=true"/> <br/>
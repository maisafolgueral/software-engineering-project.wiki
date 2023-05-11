### Especificação de caso de uso
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-1f0e77a1-7fff-a2b4-424e-52d6a0d1aa06"><div dir="ltr" style="margin-left:0pt;" align="left">

Elementos de Formulário | Descrição
-- | --
Nome | Entregar Pedido
Ator(es) | Entregador (principal), Cliente (secundário)
Sumário | A pizza é enviada ao entregador e é informado ao sistema que a pizza está a caminho, sendo esse processo completado com o recebimento da pizza pelo cliente e a confirmação da entrega tanto pelo entregador quanto pelo cliente.
Pré-Condição | O pedido deve ser previamente preparado pela pizzaria e entregue ao entregador, estado do sistema passa a ser “Pedido a caminho”
Pós-Condição | Entregador deve entregar o pedido ao cliente e tanto o cliente quanto o entregador devem confirmar a entrega no sistema.
Fluxo de Eventos | 1. O entregador recebe o pedido e checa os itens desse pedido. Uma página de confirmação é apresentada na tela do dispositivo do entregador. Caso tudo esteja correto, ele confirma. Caso o contrário, devolve o pedido à pizzaria e espera até que o pedido seja montado da maneira correta.
-| 2. A rota do entregador até o destino é exibida na tela do dispositivo do entregador com um botão de "Iniciar Entrega". Quando o botão é clicado, inicia o contador de tempo de entrega. 
-| 3. Enquanto a pizza não for entregue, o sistema atualiza as informações sobre a localização do entregador e quanto tempo resta para que a pizza chegue ao seu destino.
-| 4. Quando o entregador se aproximar do destino, a tela do dispositvo do entregador dá um zoom na sua posição no mapa da rota de entrega e apresenta um botão de "Entregador chegou!". Quando o entregador clicar nesse botão, o sistema informa ao dispositivo do cliente que a entrega chegou no endereço solicitado e está esperando que o cliente a receba.
-| 5. Uma mensagem de confirmação de entrega é mostrada para o cliente e para o entregador.
-| 6. Tanto o entregador quanto o cliente confirmam para o sistema que a pizza foi entregue. 
-| 7. Por fim, o sistema atualiza o estado do pedido para “Pedido entregue”.
Ponto de Inclusão | Não há
Ponto de Extensão | Não há

</div></b><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-1f0e77a1-7fff-a2b4-424e-52d6a0d1aa06"><div dir="ltr" style="margin-left:0pt;" align="left">

Fluxo de Eventos Alternativo | 
-- | --
-| 4. Pizza não chegou ao destino em menos de 1 hora
-| 4.1 O sistema informa ao cliente e à pizzaria o tempo decorrido e pergunta ao cliente se deseja cancelar a entrega.
-| 4.2.1 Cliente deseja cancelar a entrega
-| 4.2.1.1 O sistema informa à pizzaria e ao próprio cliente que a entrega foi cancelada e efetuará um reembolso ao cliente se o pagamento tiver sido realizado;
-| 4.2.1.2 Sistema cancela o pedido e atualiza o estado do pedido para “Pedido cancelado”.
-| 4.2.2 Cliente opta por esperar a entrega
-| 4.2.2.1 Sistema segue para o passo 3 
-| 6. Uma das partes não confirmou a entrega da pizza.
-| 6.1 Sistema verifica qual usuário não confirmou a entrega.
-| 6.2. A parte que não confirmou recebe uma notificação que o pedido foi entregue, pedindo novamente a confirmação. 
-| 6.3 Se há uma resposta de que a pizza não foi entregue, o sistema encaminha o contato da pizzaria a parte que não confirmou, para que esta contate o suporte.
-| 6.4 Se há a confirmação da parte faltante, segue para o passo 5.
</div></b><!--EndFragment-->
</body>
</html>

### Diagrama de domínio

### Diagrama de sequência
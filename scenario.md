#### Histórico

**Data** | **Descrição** | **Autor**
--|--|--
30/09/2018 | Descrição dos principais cenários | Felipe Borges
30/09/2018 | Adição dos cenários dos clientes | Felipe Borges
30/09/2018 | Adição dos cenários da Cozinha/Bar | Felipe Borges
30/09/2018 | Adição dos cenários do Gerente| Felipe Borges
30/09/2018 | Adição dos cenários do Garçom| Felipe Borges


#### Index
___


1. Cliente

  * Solicitar pedido
  * Realizar pagamento
  * Cancelar pedido
  * Solicitar fechamento da mesa

2. Cozinha/bar

  * Receber pedido
  * Notificar pedidos prontos
  * Notificar termino de ingredientes

3. Gerente

  * Receber notificações de mesas abertas
  * Receber notificações de fechamento de mesas
  * Receber notificações de pagamento
  * Chamar garçons

4. Garçom

  * Abrir mesa
  * Fechar mesa
  * Pegar pedido pronto


#### Cliente
____


**Título** | Solicitar pedido
-- | --
**Objetivo** | Descrever o fluxo para pedir um pedido em um restaurante
**Contexto** | Se encontrar em um restaurante
**Autores**  | Cliente e Garçom
**Recurso** | Sistema terminal rodando o aplicativo
**Exceção** | Não se aplica
**Episódios** | O cliente solicita a presença do garçom. <br> O garçom se dirige a mesa. <br> o cliente faz o pedido para o garçom. <br> O garçom anota o pedido.

**Título** | Relizar pagamento
-- | --
**Objetivo** | Descrever o fluxo para realizar um pagamento no estabelecimento
**Contexto** | Se encontrar em um restaurante
**Autores** | Cliente e Garçom
**Recurso** | Sistema móvel rodando o conteúdo
**Exceção** | Não se aplica
**Episódios** | O cliente solicita a presença do garçom. <br> O garçom se dirige a mesa. <br> O garçom informa o preço para o cliente. <br> O cliente realiza o pagamento. <br> O gerente recebe uma notificação da realização do pagamento.

**Título** | Cancelar Pedido
-- | --
**Objetivo** | Atender o fluxo de cancelamento de pedidos
**Contexto** | Se encontrar em um restaurante e ter feito um pedido
**Autores** | Garçom e Cliente.
**Recurso** | Sistema móvel em funcionamento e ter feito o pedido
**Exceção** | C1: O pedido só pode ser cancelado caso não esteja na fila.
**Episódios** | O cliente chama o garçom à mesa. <br> O garçom comparece. <br> O cliente cancela o pedido. [C1].

**Título** | Solicitar fechamento da mesa
-- | --
**Objetivo** | Demonstrar o fluxo para fechar uma mesas
**Contexto** | Se encontrar no restaurante
**Autores** | Garçom e cliente
**Recurso** | Sistema móvel em funcionamento e o garçom na mesa
**Exceção** | C1: Caso ainda não tenha realizado o pagamento do pedido o fluxo de pagamento deverá ser realizado
**Episódios** | O cliente solicita o fechamento da mesa. <br> O garçom realiza o fechamento pelo sistema [C1].

#### Cozinha/Bar
___

**Título** | Receber pedido
--|--
**Objetivo** | Demonstrar o fluxo em que a cozinha recebe o pedido
**Contexto** | Se encontrar no restaurante e cliente feito pedido
**Autores** | Cozinheiro e Garçom
**Recurso** | Sistema funcionando na cozinha e para o Garçom, além de um pedido feito
**Exceção** | C1: Caso o cliente cancele o pedido o pedido é retirado
**Episódios** | O pedido é colocado na fila da cozinha [C1]. <br> O cozinheiro coloca o pedido em progresso.

**Título** | Notificar pedidos prontos
--|--
**Objetivo** | Demonstrar como é o fluxo da aplicação quando o pedido é feito
**Contexto** | Pedido ter sido recebido pelo cliente e concluido
**Exceção** | Não se aplica
**Episódios** | O cozinheiro conclui o pedido. <br> O cozinheiro notifica pelo aplicativo que o pedido está pronto. <br> O gerente e garçom é notificado. <br>

**Título** | Notificar término de ingredientes
-- | --
**Objetivo** | Demonstrar como o cozinheiro poderá notificar a falta de ingredientes
**Contexto** | Cozinha em operação
**Autores** | Cozinheiros
**Recurso** | Aplicação funcionando no terminal da cozinha
**Exceção** | Não se aplica
**Episódios** | O cozinheiro identfica que acabou um ingrediente. <br> O cozinheiro via aplicativo marca aquele ingrediente como em falta. <br> O aplicativo se encarrega de tirar todos as receitas que tinham esse ingrediente do cardapio principal.

#### Gerente
____

**Título** | Receber notificações de mesas abertas
-- | --
**Objetivo** | Demonstrar o fluxo de notificações das mesas abertas pelo gerente
**Contexto** | Aplicativo em operação no restaurante
**Autores** | Gerente e Garçom
**Recurso** | Aplicação em sistemas terminais funcionando
**Exceção** | Não se aplica
**Episódios** | O garçom abre uma mesa. <br> O gerente é notificado dessa abertura em seu sistema.

**Título** | Receber notificações de fechamento de mesas
-- | --
**Objetivo** | Demonstrar o fluxo de notificações das mesas fechadas pelo gerente
**Contexto** | Aplicativo em operação no restaurante
**Autores** | Gerente e Garçom
**Recurso** | Aplicação em sistemas terminais funcionando
**Exceção** | Não se aplica
**Episódios** | O garçom fecha uma mesa. <br> O gerente é notificado do fechamento dessa mesa em seu sistema.

**Título** | Receber notificaçõesde mesas abertas
-- | --
**Objetivo** | Demonstrar o fluxo de notificações das mesas abertas pelo gerente
**Contexto** | Aplicativo em operação no restaurante
**Autores** | Gerente e Garçom
**Recurso** | Aplicação em sistemas terminais funcionando
**Exceção** | Não se aplica
**Episódios** | O garçom abre uma mesa. <br> O gerente é notificado dessa abertura em seu sistema.

**Título** | Receber notificaçõesde de pagamento das mesas
-- | --
**Objetivo** | Demonstrar o fluxo de notificações dos pagamentos das mesas para o gerente
**Contexto** | Aplicativo em operação no restaurante
**Autores** | Gerente e Garçom
**Recurso** | Aplicação em sistemas terminais funcionando
**Exceção** | Não se aplica
**Episódios** | O cliente realiza o pagamento para um garçom. <br> O gerente é notificado dessa ação em seu sistema.

**Título** | Gerente chamar garçons
-- | --
**Objetivo** | Demonstrar de chamada dos garçons pelo gerente
**Contexto** | Aplicativo em operação no restaurante
**Autores** | Gerente e Garçom
**Recurso** | Aplicação em sistemas terminais funcionando
**Exceção** | Não se aplica
**Episódios** | O gerente notifica pelo aplicativo a chamada do garçom. <br> O garçom é notificado dessa chamada.

#### Garçom
____

**Título** | Garçom abrindo a mesa
-- | --
**Objetivo** | Demonstrar fluxo de um garçom abrindo a mesa pelo aplicativo
**Contexto** | Aplicativo em operação no restaurante
**Autores** | Garçom e Cliente.
**Recurso** | Aplicação em sistemas terminais funcionando
**Exceção** | Não se aplica
**Episódios** | O cliente chama o garçom. <br> O garçom vem para o atendimento do cliente. <br> O cliente solicita a abertura da mesa. <br> O garçom abre a mesa via aplicativo.


**Título** | Fechar mesa
-- | --
**Objetivo** | Mostrar o fluxo de fechamento da mesa pelo garçom
**Contexto** | Aplicativo em operação no restaurante
**Autores** | Garçom e cliente.
**Recurso** | Aplicação em sistemas terminais funcionando
**Exceção** | C1: Caso o pagamento não tenha sido feito o aplicativo solicitará para o garçom a coleta do pagamento.
**Episódios** | O cliente chama o garçom. <br> O garçom vem para o atendimento do cliente. <br> O cliente solicita o fechamento da mesa. <br> O garçom fecha a mesa pelo aplicativo [C1].


**Título** | Pegar o pedido
-- | --
**Objetivo** | Demonstrar o fluxo do garçom pegando o pedido pronto.
**Contexto** | Aplicativo em operação no restaurante
**Autores** | Garçom e Cozinha/Bar
**Recurso** | Aplicação em sistemas terminais funcionando e pedido pronto.
**Exceção** | Não se aplica
**Episódios** | O gerente ou a Coznha notifica que o pedido está pronto. <br> O garçom é notificado via aplicativo. <br> O garçom assina que irá buscar o pedido. <br> O garçom busca o pedido.

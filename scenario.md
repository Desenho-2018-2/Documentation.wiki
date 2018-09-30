#### Histórico

**Data** | **Descrição** | **Autor**
--|--|--
30/09/2018 | Descrição dos principais cenários | Felipe Borges
30/09/2018 | Adição dos cenários dos clientes | Felipe Borges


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
  * Realizar pedido
  * Pegar pedido pronto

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

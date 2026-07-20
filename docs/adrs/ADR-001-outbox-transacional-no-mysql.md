# ADR-001 — Outbox transacional no MySQL

## Status

Aceito.

## Contexto

A mudança de status do pedido já ocorre em uma transação MySQL que altera `orders`, registra `order_status_history` e, conforme a transição, ajusta estoque. Fazer a chamada HTTP dentro dessa transação aumentaria sua duração e acoplaria a disponibilidade do OMS à do cliente. Registrar o evento fora da transação permitiria que o status fosse confirmado sem a correspondente notificação.

O ponto de integração é `OrderService.changeStatus` em `src/modules/orders/order.service.ts`, que usa `prisma.$transaction`. O banco existente já é MySQL, definido em `prisma/schema.prisma`.

## Decisão

Persistir um evento na tabela `webhook_outbox` dentro da mesma transação da mudança de status. A inserção será feita somente para endpoints ativos daquele cliente cujo filtro inclua o novo status. Se qualquer inserção necessária falhar, toda a mudança de status deve sofrer rollback.

A outbox usará UUID e índices que suportem a busca dos eventos pendentes mais antigos por estado e data de criação.

## Alternativas Consideradas

- **Chamada HTTP síncrona no serviço de pedidos:** descartada porque um endpoint lento ou indisponível bloquearia ou invalidaria uma mudança válida de status.
- **Redis Streams:** descartado porque introduziria infraestrutura adicional para um time pequeno quando o MySQL atual atende ao volume e à atomicidade exigida.
- **Publicação após o commit:** descartada porque cria uma janela em que o pedido muda, mas o processo falha antes de registrar o evento.

## Consequências

### Positivas

- Atomicidade entre mudança de status, histórico, estoque e criação do evento.
- Nenhuma nova infraestrutura de mensageria nesta fase.
- Eventos podem ser processados assincronamente sem atrasar a API.

### Negativas

- A tabela da outbox cresce e precisará de política futura de arquivamento.
- O MySQL passa a acumular carga de polling e persistência de eventos.
- O modelo entrega uma fila baseada em banco, com menos recursos que um broker dedicado.

## Fontes

- TRANSCRICAO: [09:03] Larissa; [09:04] Bruno; [09:06] Diego; [09:07] Larissa e Diego; [09:08] Diego; [09:40–09:41] Bruno e Diego; [09:51] Larissa.
- CODIGO: `src/modules/orders/order.service.ts`; `prisma/schema.prisma`.

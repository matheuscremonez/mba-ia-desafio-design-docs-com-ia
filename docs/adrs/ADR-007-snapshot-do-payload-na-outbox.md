# ADR-007 — Snapshot do payload na outbox

## Status

Aceito.

## Contexto

Entre a mudança do status e a tentativa de entrega, o pedido pode mudar novamente. Se o worker reconstruir o payload consultando o estado atual, uma notificação antiga poderá representar dados posteriores ao evento original.

## Decisão

Renderizar e persistir o payload JSON completo no momento da inserção na outbox, dentro da transação. O snapshot conterá `event_id`, `event_type`, timestamp, identificadores do pedido e cliente, número do pedido, estados anterior e novo e `total_cents`; não conterá itens.

Se o snapshot ultrapassar 64 KB, a mudança de status deve falhar junto com a transação, em vez de truncar o evento.

## Alternativas Consideradas

- **Persistir apenas `order_id` e renderizar no envio:** descartada porque o estado do pedido pode ter avançado e tornar a notificação historicamente incorreta.
- **Truncar payloads grandes:** descartada porque produziria um contrato parcial e silenciosamente inválido.

## Consequências

### Positivas

- Cada entrega representa exatamente o estado observado na transição.
- Retries e replay usam bytes semanticamente estáveis.
- O payload fica disponível para diagnóstico e histórico.

### Negativas

- Há duplicação de dados no banco.
- Mudanças futuras no contrato não alteram eventos já enfileirados.
- O limite de 64 KB pode impedir uma transição caso o gerador viole o contrato.

## Fontes

- TRANSCRICAO: [09:23–09:24] Sofia, Diego e Larissa; [09:43–09:44] Diego e Bruno; [09:51–09:52] Bruno, Larissa e Diego.
- CODIGO: `src/modules/orders/order.service.ts`; `prisma/schema.prisma`.

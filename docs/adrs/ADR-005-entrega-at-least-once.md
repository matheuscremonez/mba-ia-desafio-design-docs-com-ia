# ADR-005 — Entrega at-least-once

## Status

Aceito.

## Contexto

Em uma integração HTTP distribuída, o worker pode não saber se o consumidor processou uma requisição quando a resposta se perde ou expira. Evitar toda duplicidade exigiria coordenação entre sistemas que não controlamos.

## Decisão

Oferecer garantia de entrega **at-least-once**. Um UUID `event_id` será criado uma única vez na inserção da outbox e repetido no header `X-Event-Id` em todas as tentativas e replays do mesmo evento lógico.

O consumidor é responsável por deduplicar pelo `event_id`. O contrato destacará que duplicidades são esperadas e que não existe garantia exactly-once.

## Alternativas Consideradas

- **Exactly-once:** descartada pela complexidade de coordenar confirmação e deduplicação entre o OMS e sistemas externos.
- **At-most-once:** descartada porque uma falha transitória poderia causar perda definitiva da notificação.

## Consequências

### Positivas

- Falhas ambíguas podem ser retentadas sem perda silenciosa.
- O identificador estável permite deduplicação simples pelo consumidor.
- A garantia é compatível com retry e replay da DLQ.

### Negativas

- Consumidores precisam persistir ou reconhecer IDs já processados.
- Duplicidades podem ocorrer e precisam ser documentadas.
- `X-Event-Id` não resolve ordenação entre eventos diferentes.

## Fontes

- TRANSCRICAO: [09:24–09:26] Diego, Bruno, Sofia, Marcos e Larissa; [09:51] Larissa.
- CODIGO: `prisma/schema.prisma`, que usa UUID como padrão de identificadores.

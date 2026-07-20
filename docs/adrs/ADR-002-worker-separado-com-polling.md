# ADR-002 — Worker separado com polling

## Status

Aceito.

## Contexto

Os eventos da outbox precisam ser entregues sem executar HTTP no processo da API. O MySQL não oferece um mecanismo equivalente ao `LISTEN/NOTIFY` do PostgreSQL para despertar um consumidor externo. O requisito de produto considera aceitável uma latência inferior a dez segundos.

## Decisão

Executar um único worker Node.js em processo separado da API. Ele consultará a cada dois segundos um lote pequeno dos eventos pendentes mais antigos, processará a entrega e atualizará seu estado.

A futura implementação terá uma entrada `src/worker.ts`, lógica no módulo `src/modules/webhooks/` e uma instância própria de `PrismaClient`, conectada ao mesmo banco pela mesma `DATABASE_URL`.

Enquanto houver um único worker e a leitura respeitar `created_at`, será preservada a ordem implícita por pedido. Não há garantia de ordenação global nem garantia válida após escala horizontal.

## Alternativas Consideradas

- **Worker dentro do processo da API:** descartado para separar ciclos de vida, falhas e reinícios.
- **Trigger MySQL:** descartada porque executa SQL, mas não notifica de forma segura um processo externo.
- **Múltiplos workers desde a primeira versão:** adiado; exigiria particionamento por `order_id` ou locking para preservar ordering.

## Consequências

### Positivas

- Reinícios e escala da API não controlam o ciclo de vida do consumidor.
- Polling de dois segundos atende à meta de menos de dez segundos em condições normais.
- Reutiliza Node.js, Prisma e MySQL já adotados.

### Negativas

- Há consultas periódicas mesmo quando não existem eventos.
- Um único worker limita throughput e disponibilidade do consumidor.
- Escalar horizontalmente exigirá uma nova decisão sobre concorrência e ordering.

## Fontes

- TRANSCRICAO: [09:02] Marcos; [09:09–09:13] Diego, Bruno, Larissa e Marcos; [09:28–09:30] Bruno, Diego e Larissa.
- CODIGO: `src/server.ts`; `src/config/database.ts`; `src/config/env.ts`; `package.json`.

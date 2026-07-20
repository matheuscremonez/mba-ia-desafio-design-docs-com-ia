# ADR-003 — Retry com backoff e DLQ

## Status

Aceito.

## Contexto

Endpoints externos podem ficar temporariamente indisponíveis. Descartar uma entrega após a primeira falha reduz a confiabilidade, enquanto repetir indefinidamente mantém eventos pendentes para sempre e consome capacidade do worker.

## Decisão

Após uma entrega malsucedida, realizar no máximo cinco novas tentativas, agendadas em 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas. Cada chamada HTTP terá timeout de dez segundos.

Esgotadas as tentativas, mover o snapshot do evento para uma tabela `webhook_dead_letter`, incluindo payload, motivo e instante da falha. O reprocessamento será manual por `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, restrito à role `ADMIN` e auditado com a identidade do usuário.

## Alternativas Consideradas

- **Retry indefinido:** descartado porque eventos de endpoints abandonados permaneceriam ativos para sempre.
- **Somente três tentativas:** descartado porque não cobre indisponibilidades conhecidas de aproximadamente duas horas.
- **Marcar falha permanente na própria outbox:** descartado para manter a consulta de pendências limpa e preservar uma evidência específica para diagnóstico e replay.

## Consequências

### Positivas

- Tolera indisponibilidades transitórias de até várias horas.
- A DLQ preserva evidência operacional e permite recuperação controlada.
- O replay administrativo é explícito e auditável.

### Negativas

- Uma falha pode permanecer em processamento por quase quinze horas.
- Requer duas estruturas persistentes e lógica de agendamento.
- Recuperação após a DLQ depende de ação operacional manual.

## Fontes

- TRANSCRICAO: [09:15–09:19] Diego, Bruno, Larissa e Marcos; [09:35–09:36] Larissa, Diego e Sofia; [09:42] Sofia e Diego.
- CODIGO: `src/middlewares/auth.middleware.ts`; `prisma/schema.prisma`.

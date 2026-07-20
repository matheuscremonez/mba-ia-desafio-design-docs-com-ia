# RFC — Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
|---|---|
| Autor | Matheus Cremonez, com apoio de IA |
| Status | Proposto — aguardando revisão |
| Data | 2026-07-20 |
| Revisores | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenharia de Pedidos), Diego (Engenharia de Plataforma), Sofia (Engenharia de Segurança) |

## TL;DR

Propomos webhooks outbound para mudanças de status de pedidos. A mudança e o snapshot do evento serão persistidos atomicamente em uma outbox no MySQL. Um único worker, executado em processo separado, consultará pendências a cada dois segundos e fará entregas HTTP assinadas com HMAC-SHA256. Falhas terão backoff progressivo e terminarão em DLQ; a entrega será at-least-once e o consumidor deduplicará pelo `X-Event-Id`.

A solução reutiliza Prisma, Zod, Pino, `AppError`, autenticação JWT e a organização modular existente. Redis, envio síncrono, exactly-once, e-mail, dashboard e escala horizontal do worker não fazem parte desta fase.

## Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo consultam repetidamente `GET /orders` para detectar mudanças. Isso torna as integrações lentas e caras. Para esses clientes, uma notificação entregue em menos de dez segundos atende à expectativa de “tempo real”. O fluxo é somente de saída: o OMS envia eventos; clientes não enviam webhooks ao OMS.

O sistema atual não possui eventos, filas ou mecanismo de notificação externa. A mudança de status já coordena pedido, histórico e estoque em uma transação MySQL, portanto a nova solução não pode introduzir chamada externa nessa transação nem permitir que uma mudança confirmada perca seu evento.

## Proposta técnica

### Visão geral

1. Um usuário autenticado cadastra endpoints HTTPS e os status de interesse para um cliente.
2. Ao mudar o status de um pedido, `OrderService.changeStatus` identifica os endpoints ativos interessados.
3. Na mesma transação MySQL, o OMS atualiza pedido, histórico e estoque e insere um snapshot por destino na outbox.
4. Um worker separado consulta, a cada dois segundos, um lote dos eventos pendentes mais antigos.
5. O worker envia JSON enxuto com timeout de dez segundos, `X-Event-Id`, `X-Webhook-Id`, `X-Timestamp` e `X-Signature`.
6. Respostas bem-sucedidas registram a entrega. Falhas são reagendadas por backoff e, quando esgotadas, persistidas na DLQ.
7. Um administrador pode reenfileirar manualmente um item da DLQ; a ação é auditada.

```mermaid
flowchart LR
    A["PATCH de status"] --> B["Transação MySQL"]
    B --> C["Pedido, histórico e estoque"]
    B --> D["Webhook outbox"]
    D --> E["Worker separado, polling 2 s"]
    E --> F["Endpoint HTTPS do cliente"]
    F -->|"2xx"| G["Entrega registrada"]
    F -->|"falha ou timeout"| H["Retry com backoff"]
    H -->|"esgotado"| I["DLQ"]
    I -->|"replay ADMIN"| D
```

### Garantias e limites

- **Atomicidade:** o evento só existe se a transação da mudança de status confirmar.
- **Latência:** polling de dois segundos deixa margem para a meta de menos de dez segundos em condições normais.
- **Entrega:** at-least-once; duplicidades são parte do contrato.
- **Ordenação:** implícita por pedido apenas enquanto houver um worker processando por `created_at`; não há ordering global.
- **Segurança:** HTTPS obrigatório, secret exclusivo por endpoint, assinatura HMAC-SHA256 e rotação com 24 horas de sobreposição.
- **Payload:** snapshot de no máximo 64 KB, sem itens do pedido.

Os contratos, estados persistentes, erros e fluxos de implementação estão detalhados no [FDD](FDD.md).

## Alternativas consideradas

### Chamada HTTP síncrona no `OrderService`

Descartada porque uma integração lenta prolongaria a transação e uma indisponibilidade externa criaria a escolha incorreta entre reverter uma mudança válida ou perder a notificação. O custo é adicionar persistência e processamento assíncrono, mas a API deixa de depender do cliente.

### Redis Streams ou broker dedicado

Descartado nesta fase porque exigiria nova infraestrutura e operação para um time pequeno. A outbox no MySQL existente entrega atomicidade e volume compatíveis. O trade-off é manter polling e dados transitórios no banco principal.

### Trigger no MySQL para despertar o worker

Descartada porque triggers executam SQL, mas não oferecem notificação nativa segura para um processo Node externo. Polling é menos reativo, porém simples e suficiente para a meta de latência.

### Exactly-once

Descartado porque depende de coordenação com sistemas externos. At-least-once com um ID estável transfere ao consumidor a deduplicação, mas permite retentar falhas ambíguas sem perda silenciosa.

### Retry indefinido

Descartado porque endpoints abandonados manteriam eventos ativos para sempre. O limite seguido de DLQ exige operação manual, mas preserva recursos e evidências.

## Questões em aberto

1. **Rate limiting de saída:** observar o volume real antes de definir limite por cliente ou endpoint. Foi levantado, mas explicitamente adiado.
2. **Escala horizontal e ordering:** se um worker deixar de atender ao volume, decidir entre particionamento por `order_id`, locking pessimista ou broker. A primeira versão não resolve esse cenário.
3. **Retenção e arquivamento:** foi sugerido arquivar entregas após aproximadamente 30 dias, mas a política ficou fora desta feature.
4. **Contagem de tentativas:** a reunião definiu cinco tentativas e também listou cinco intervalos (`1m/5m/30m/2h/12h`). Antes da implementação, os revisores devem confirmar se são cinco chamadas no total ou uma chamada inicial seguida de cinco retries. O FDD adota, de forma explícita, a segunda interpretação para não descartar o intervalo de 12 horas.

## Impacto e riscos

| Risco ou impacto | Efeito | Tratamento proposto |
|---|---|---|
| Crescimento da outbox e histórico | Consultas mais lentas e uso de armazenamento | Índices por estado/data, lotes pequenos e futura política de retenção |
| Endpoint lento ou indisponível | Acúmulo de pendências | Timeout de 10 s, backoff e DLQ |
| Secret exposto | Requisições forjadas para um endpoint | Secret por endpoint, rotação, HTTPS e redaction de logs |
| Duplicidade | Efeito repetido no consumidor | Contrato at-least-once e deduplicação por `X-Event-Id` |
| Worker único indisponível | Notificações atrasadas | Processo separado, health/lag observável e reinício pelo ambiente de execução |
| Falha ao criar o evento | Mudança de status sem notificação | Inserção na mesma transação; rollback completo |

O prazo discutido é de três sprints, incluindo pelo menos dois dias úteis para revisão de segurança antes do deploy.

## Decisões relacionadas

- [ADR-001 — Outbox transacional no MySQL](adrs/ADR-001-outbox-transacional-no-mysql.md)
- [ADR-002 — Worker separado com polling](adrs/ADR-002-worker-separado-com-polling.md)
- [ADR-003 — Retry com backoff e DLQ](adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004 — Autenticação HMAC por endpoint](adrs/ADR-004-autenticacao-hmac-por-endpoint.md)
- [ADR-005 — Entrega at-least-once](adrs/ADR-005-entrega-at-least-once.md)
- [ADR-006 — Reuso dos padrões do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007 — Snapshot do payload na outbox](adrs/ADR-007-snapshot-do-payload-na-outbox.md)

## Fontes principais

- TRANSCRICAO: [09:00–09:53], com decisões consolidadas por Larissa em [09:48].
- CODIGO: `src/modules/orders/order.service.ts`, `src/app.ts`, `src/routes/index.ts`, `src/middlewares/auth.middleware.ts`, `src/shared/errors/`, `src/shared/logger/index.ts` e `prisma/schema.prisma`.

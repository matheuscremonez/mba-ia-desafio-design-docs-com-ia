# ADR-006 — Reuso dos padrões do projeto

## Status

Aceito.

## Contexto

O OMS organiza cada domínio em controller, service, repository, routes e schemas. Já dispõe de autenticação JWT, autorização por role, validação Zod, erros `AppError`, middleware de erros, logger Pino e Prisma. Criar abstrações paralelas aumentaria a curva de manutenção.

## Decisão

Implementar conceitualmente a feature como `src/modules/webhooks/`, seguindo a organização dos módulos existentes. Os contratos HTTP usarão schemas Zod e erros com prefixo `WEBHOOK_`, derivados de `AppError`. Rotas usarão `authenticate`; o replay da DLQ também usará `requireRole('ADMIN')`. Logs usarão o Pino existente, e a composição ocorrerá em `src/app.ts` e `src/routes/index.ts`.

O worker terá entrada própria, mas reutilizará `createPrismaClient`, configuração de ambiente e logger.

`OrderService` não receberá o repository de webhooks. A composição em `src/app.ts` injetará um port funcional estreito, `OrderStatusChangedPublisher`, cuja implementação será `publishWebhookEvent(tx, ...)`. Assim, o módulo de pedidos conhece apenas a operação necessária e continua compartilhando o `Prisma.TransactionClient` da mudança de status.

## Alternativas Consideradas

- **Criar arquitetura e bibliotecas exclusivas para webhooks:** descartada por inconsistência e custo operacional.
- **Injetar todo o repositório de webhooks no `OrderService`:** descartada em favor de uma operação estreita de enqueue que receba o `Prisma.TransactionClient` atual.

## Consequências

### Positivas

- A feature permanece reconhecível para quem mantém os demais módulos.
- Erros, autenticação, logs e persistência têm comportamento consistente.
- Reduz dependências e abstrações novas.

### Negativas

- O módulo herda limitações dos padrões atuais.
- A composição de controllers e rotas precisará ser ampliada.
- A composição também precisará fornecer o publisher ao construir `OrderService`.
- O processo separado precisa criar seu próprio `PrismaClient` e encerrá-lo corretamente.

## Fontes

- TRANSCRICAO: [09:27–09:30] Bruno, Diego e Larissa; [09:36] Sofia; [09:40–09:41] Bruno e Diego.
- CODIGO: `src/app.ts`; `src/routes/index.ts`; `src/middlewares/auth.middleware.ts`; `src/middlewares/validate.middleware.ts`; `src/middlewares/error.middleware.ts`; `src/shared/errors/app-error.ts`; `src/shared/logger/index.ts`; `src/config/database.ts`.

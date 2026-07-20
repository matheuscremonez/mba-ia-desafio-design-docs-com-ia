# FDD — Sistema de Webhooks de Notificação de Pedidos

## Contexto e motivação técnica

O OMS precisa emitir notificações outbound quando um pedido muda de status, sem aumentar a duração da transação de pedidos e sem perder eventos após o commit. O sistema é Node.js/TypeScript, Express, Prisma e MySQL e já possui autenticação JWT, roles, Zod, `AppError`, Pino e módulos organizados por domínio.

Este FDD detalha uma implementação proposta a partir das decisões da reunião e dos padrões reais do repositório. Os nomes exatos das novas tabelas, classes e rotas são especificação de implementação derivada dessas duas fontes; não representam código já existente.

## Objetivos técnicos

- Persistir atomicamente a mudança de status e os eventos destinados a endpoints interessados.
- Entregar, em condições normais, em menos de dez segundos após o commit.
- Isolar chamadas externas em um processo separado da API.
- Tolerar indisponibilidade transitória com retry e DLQ.
- Autenticar cada entrega com HMAC-SHA256 e secret exclusivo por endpoint.
- Tornar duplicidades detectáveis por um `event_id` estável.
- Reutilizar os padrões atuais de módulos, validação, erros, logs, autenticação e persistência.

## Escopo e exclusões

### Incluído

- CRUD de endpoints outbound e filtros por status.
- Rotação de secret com grace period de 24 horas.
- Snapshot transacional na outbox.
- Worker único, separado, com polling a cada dois segundos.
- Entregas assinadas, histórico, retries, DLQ e replay administrativo.
- Métricas, logs estruturados e contexto de tracing.

### Excluído

- Webhooks inbound.
- Notificação alternativa por e-mail.
- Dashboard visual.
- Rate limiting de saída nesta fase.
- Arquivamento automático após 30 dias.
- Múltiplos workers e garantia de ordering após escala horizontal.
- Alteração do endpoint `GET /orders/:id`; ele será apenas a fonte de detalhes para o consumidor.

## Arquitetura e componentes

| Componente proposto | Responsabilidade |
|---|---|
| `WebhookController` | Expor CRUD, rotação, histórico e replay |
| `WebhookService` | Regras de cadastro, rotação e consulta |
| `WebhookRepository` | Persistência fora da transação de pedidos |
| `OrderStatusChangedPublisher` | Port funcional estreito, injetado em `OrderService`, que recebe a transação e os dados da mudança sem expor o repository de webhooks |
| `publishWebhookEvent(tx, ...)` | Implementação do port: filtrar destinos, renderizar snapshots e inserir na outbox usando a transação recebida |
| `WebhookProcessor` | Reservar pendências, assinar, enviar e registrar resultado |
| `src/worker.ts` | Bootstrap, polling e encerramento do processo separado |

### Modelo de dados proposto

| Entidade | Campos essenciais e finalidade |
|---|---|
| `WebhookEndpoint` | UUID, `customerId`, URL HTTPS, secret atual, secret anterior e expiração, status ativo, filtros de `OrderStatus`, timestamps |
| `WebhookOutbox` | UUID/event ID, endpoint, pedido, payload JSON, estado, tentativas, `nextAttemptAt`, `claimToken`, `claimedAt`, timestamps; índices por `(status, nextAttemptAt, createdAt)` e `claimToken` |
| `WebhookDelivery` | UUID, evento, endpoint, tentativa, status HTTP, sucesso/falha, resposta limitada, duração, erro e timestamp |
| `WebhookDeadLetter` | UUID, evento original, endpoint, payload, motivo final, total de tentativas e timestamp |

Secrets nunca devem aparecer em respostas de listagem, histórico ou logs. O valor atual só é retornado na criação ou rotação.

## Fluxos detalhados

### Cadastro e rotação

1. `authenticate` valida o JWT.
2. O schema Zod valida UUIDs, URL HTTPS e ao menos um status de interesse.
3. A aplicação gera um secret criptograficamente seguro e persiste o endpoint.
4. A criação devolve o secret uma única vez.
5. Na rotação, o secret atual vira anterior com validade de 24 horas e um novo secret é gerado e devolvido.

### Criação do evento na outbox

1. `OrderService.changeStatus` inicia a transação já existente.
2. Carrega e valida o pedido e a transição usando as regras atuais.
3. Executa débito ou reposição de estoque quando aplicável.
4. Atualiza `orders` e cria `order_status_history`.
5. Chama o port `OrderStatusChangedPublisher`, ligado a `publishWebhookEvent(tx, order, fromStatus, toStatus)` em `src/app.ts`, antes do commit.
6. A operação consulta endpoints ativos do `customerId` cujo filtro contenha `toStatus`.
7. Para cada destino, gera um UUID, renderiza o snapshot e verifica que o JSON serializado não excede 64 KB.
8. Insere uma linha pendente por endpoint na outbox. Sem destino interessado, não insere nada.
9. Qualquer erro de serialização, tamanho ou persistência aborta toda a transação.

### Processamento pelo worker

1. `src/worker.ts` cria seu próprio `PrismaClient` com a mesma `DATABASE_URL`.
2. O loop é sequencial: executa `await processBatch()` e somente após seu término aguarda dois segundos. Não usa `setInterval`, evitando ciclos sobrepostos dentro do mesmo processo.
3. No início de cada ciclo, devolve a `PENDING` claims `PROCESSING` cuja lease expirou. A duração da lease deve superar o pior tempo previsto do lote e pode ser renovada enquanto o processamento avança.
4. Gera um `claimToken` UUID e executa uma transação curta que faz o claim atômico do lote mais antigo elegível, alterando `PENDING` para `PROCESSING` e preenchendo `claimToken` e `claimedAt`.
5. A transação seleciona os registros pelo `claimToken` e confirma imediatamente. As chamadas HTTP nunca acontecem enquanto locks do banco estão abertos.
6. Para cada evento reservado, serializa exatamente o snapshot persistido, calcula HMAC-SHA256 e envia com timeout de dez segundos.
7. Resposta `2xx` registra delivery e marca o evento entregue, limpando os campos de claim.
8. Timeout, erro de rede ou resposta fora de `2xx` registra uma tentativa malsucedida, agenda retry e limpa os campos de claim.
9. Logs e métricas são emitidos sem payload completo nem secrets.

O claim pode ser implementado no MySQL com um `UPDATE` atômico, ordenado e limitado, seguido de leitura pelo token dentro da mesma transação:

```sql
UPDATE webhook_outbox
SET status = 'PROCESSING', claim_token = :claimToken, claimed_at = NOW()
WHERE status = 'PENDING' AND next_attempt_at <= NOW()
ORDER BY created_at
LIMIT :batchSize;

SELECT * FROM webhook_outbox WHERE claim_token = :claimToken;
```

O predicado pelo estado impede que dois processos reivindiquem a mesma linha. `claimToken` identifica exatamente o lote adquirido, e `claimedAt` permite recuperar trabalho abandonado após crash. Esse mecanismo protege reinício e sobreposição acidental, sem declarar suporte a escala horizontal ou ordering com múltiplos workers.

### Retry e DLQ

Para preservar os cinco intervalos decididos, este FDD interpreta a política como **uma tentativa inicial mais cinco retentativas**, após `1m`, `5m`, `30m`, `2h` e `12h`. A divergência com a expressão “total 5 tentativas” do resumo da reunião permanece marcada para confirmação no RFC.

Após a última retentativa malsucedida:

1. Criar `WebhookDeadLetter` com snapshot, endpoint e motivo final.
2. Registrar a tentativa final em `WebhookDelivery`.
3. Remover ou marcar como encerrado o item correspondente da outbox em uma única transação.
4. Incrementar a métrica de DLQ e emitir log estruturado de erro.

### Replay da DLQ

1. `authenticate` e `requireRole('ADMIN')` autorizam a operação.
2. A aplicação localiza a DLQ ou retorna `WEBHOOK_DEAD_LETTER_NOT_FOUND`.
3. Cria um novo item pendente usando o mesmo evento lógico e `event_id`, preservando a deduplicação do consumidor.
4. Registra usuário, DLQ, evento e horário no log de auditoria.
5. O processamento volta ao fluxo normal do worker.

## Contratos públicos

Todas as rotas usam o prefixo atual `/api/v1`, `Authorization: Bearer <token>` e o envelope de erros existente. A topologia abaixo resolve a escolha “body ou path” levantada na reunião usando `customer_id` no body da criação e como filtro obrigatório na listagem.

### 1. Criar endpoint — `POST /api/v1/webhooks`

Roles: `ADMIN` ou `OPERATOR`.

Request:

```json
{
  "customer_id": "8f53b869-50b8-4eb5-a71b-92b7d3d95f91",
  "url": "https://client.example.com/hooks/orders",
  "events": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created` — o secret só aparece nesta resposta:

```json
{
  "id": "f444f0e7-d0ac-4248-8170-22647a48caef",
  "customer_id": "8f53b869-50b8-4eb5-a71b-92b7d3d95f91",
  "url": "https://client.example.com/hooks/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_example-returned-once"
}
```

Status adicionais: `400 WEBHOOK_INVALID_URL`, `400 WEBHOOK_EVENTS_REQUIRED`, `404 WEBHOOK_CUSTOMER_NOT_FOUND`.

### 2. Listar endpoints — `GET /api/v1/webhooks?customer_id=<uuid>`

Roles: `ADMIN` ou `OPERATOR`.

Request sem body. Response `200 OK`:

```json
{
  "data": [
    {
      "id": "f444f0e7-d0ac-4248-8170-22647a48caef",
      "customer_id": "8f53b869-50b8-4eb5-a71b-92b7d3d95f91",
      "url": "https://client.example.com/hooks/orders",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true
    }
  ]
}
```

Status adicionais: `400 WEBHOOK_CUSTOMER_REQUIRED`.

### 3. Atualizar endpoint — `PATCH /api/v1/webhooks/:id`

Roles: `ADMIN` ou `OPERATOR`.

Request:

```json
{
  "url": "https://client.example.com/hooks/orders-v2",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```

Response `200 OK`:

```json
{
  "id": "f444f0e7-d0ac-4248-8170-22647a48caef",
  "url": "https://client.example.com/hooks/orders-v2",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```

Status adicionais: `400 WEBHOOK_INVALID_URL`, `404 WEBHOOK_NOT_FOUND`.

### 4. Remover endpoint — `DELETE /api/v1/webhooks/:id`

Roles: `ADMIN` ou `OPERATOR`. Request sem body. Response `204 No Content`, sem body. Se o ID não existir: `404 WEBHOOK_NOT_FOUND`.

### 5. Rotacionar secret — `POST /api/v1/webhooks/:id/rotate-secret`

Roles: `ADMIN` ou `OPERATOR`. Request sem body. Response `200 OK`:

```json
{
  "id": "f444f0e7-d0ac-4248-8170-22647a48caef",
  "secret": "whsec_new-example-returned-once",
  "previous_secret_valid_until": "2026-07-21T12:00:00.000Z"
}
```

Status adicional: `404 WEBHOOK_NOT_FOUND`.

### 6. Consultar entregas — `GET /api/v1/webhooks/:id/deliveries`

Roles: `ADMIN` ou `OPERATOR`. Retorna as 100 entregas mais recentes.

Response `200 OK`:

```json
{
  "data": [
    {
      "event_id": "0f5f5401-09cb-49b6-a1fe-4710ce70e486",
      "success": true,
      "status_code": 204,
      "duration_ms": 182,
      "attempt": 1,
      "payload": {
        "event_type": "order.status_changed",
        "order_id": "827c8fb8-5498-4394-9208-dde317416d53",
        "to_status": "SHIPPED"
      },
      "response": null,
      "delivered_at": "2026-07-20T12:00:02.182Z"
    }
  ]
}
```

Status adicional: `404 WEBHOOK_NOT_FOUND`.

### 7. Reprocessar DLQ — `POST /api/v1/admin/webhooks/dead-letter/:id/replay`

Role obrigatória: `ADMIN`. Request sem body. Response `202 Accepted`:

```json
{
  "dead_letter_id": "54f3b772-1fd2-465c-934c-ca908cb048f2",
  "event_id": "0f5f5401-09cb-49b6-a1fe-4710ce70e486",
  "status": "PENDING"
}
```

Status adicionais: `403 FORBIDDEN`, `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`, `409 WEBHOOK_REPLAY_CONFLICT`.

## Contrato da entrega outbound

Headers:

```http
Content-Type: application/json
X-Event-Id: 0f5f5401-09cb-49b6-a1fe-4710ce70e486
X-Webhook-Id: f444f0e7-d0ac-4248-8170-22647a48caef
X-Timestamp: 2026-07-20T12:00:02.000Z
X-Signature: sha256=<digest-hexadecimal>
```

Body:

```json
{
  "event_id": "0f5f5401-09cb-49b6-a1fe-4710ce70e486",
  "event_type": "order.status_changed",
  "timestamp": "2026-07-20T12:00:00.000Z",
  "order_id": "827c8fb8-5498-4394-9208-dde317416d53",
  "order_number": "ORD-000142",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "8f53b869-50b8-4eb5-a71b-92b7d3d95f91",
  "total_cents": 45990
}
```

O HMAC é calculado sobre os bytes exatos do body. Durante as 24 horas de grace period, `X-Signature` carrega os digests produzidos pelo secret atual e pelo anterior, separados por vírgula; o consumidor aceita a requisição se qualquer um validar. Depois desse prazo, somente o digest atual é enviado. Qualquer `2xx` confirma a tentativa; demais status, timeout e erro de rede são falhas retentáveis. O consumidor deve deduplicar por `event_id` e buscar detalhes adicionais em `GET /api/v1/orders/:id`.

Como orientação de implementação para consumidores, cada digest deve ser comparado em tempo constante — por exemplo, `crypto.timingSafeEqual` no Node.js ou `hmac.compare_digest` no Python — após validar que os valores comparados tenham o mesmo tamanho. Essa recomendação de segurança não altera o contrato nem cria novo requisito funcional para o OMS.

## Matriz de erros

| Código | HTTP | Quando ocorre | Tratamento |
|---|---:|---|---|
| `WEBHOOK_NOT_FOUND` | 404 | Endpoint inexistente | Não repetir a operação |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | Cliente informado não existe | Corrigir `customer_id` |
| `WEBHOOK_CUSTOMER_REQUIRED` | 400 | Listagem sem cliente | Informar query válida |
| `WEBHOOK_INVALID_URL` | 400 | URL ausente, inválida ou sem HTTPS | Corrigir URL |
| `WEBHOOK_EVENTS_REQUIRED` | 400 | Filtro vazio ou inválido | Informar ao menos um status |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | Snapshot excede 64 KB | Corrigir gerador; transação sofre rollback |
| `WEBHOOK_DELIVERY_TIMEOUT` | interno | Endpoint não responde em 10 s | Registrar e agendar retry |
| `WEBHOOK_DELIVERY_FAILED` | interno | Rede ou resposta não `2xx` | Registrar e agendar retry |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | DLQ não existe | Não repetir com o mesmo ID |
| `WEBHOOK_REPLAY_CONFLICT` | 409 | Replay concorrente ou já iniciado | Consultar estado antes de repetir |

## Estratégias de resiliência

- **Atomicidade:** outbox inserida no mesmo `Prisma.TransactionClient` da mudança.
- **Timeout:** abortar cada chamada após dez segundos.
- **Retry:** cinco retentativas com `1m/5m/30m/2h/12h`, sujeitas à confirmação indicada no RFC.
- **Backoff persistido:** `nextAttemptAt` permite reiniciar o worker sem perder agenda.
- **Claim atômico:** `claimToken` e mudança para `PROCESSING` impedem reserva concorrente do mesmo item.
- **Lease recuperável:** `claimedAt` permite reenfileirar trabalho abandonado após crash.
- **DLQ:** falhas permanentes preservadas para diagnóstico e replay.
- **At-least-once:** repetir o mesmo `event_id` em tentativas e replay.
- **Filtro antecipado:** não criar outbox se nenhum endpoint deseja aquele status.
- **Fallback:** não há e-mail; o fallback operacional é DLQ e replay manual.
- **Shutdown:** worker encerra polling, aguarda o lote em curso dentro do limite operacional e desconecta Prisma.

## Observabilidade

### Métricas

- `webhook_outbox_pending` — gauge de pendências.
- `webhook_outbox_oldest_age_seconds` — idade do evento mais antigo; sinaliza quebra da meta de latência.
- `webhook_delivery_total{result,status_code}` — contador de resultados.
- `webhook_delivery_duration_ms` — histograma de latência HTTP.
- `webhook_retry_scheduled_total{attempt}` — retries agendados.
- `webhook_dlq_total{reason}` — entradas na DLQ.
- `webhook_replay_total{result}` — replays administrativos.

### Logs

Usar Pino com eventos como `webhook_enqueued`, `webhook_delivery_succeeded`, `webhook_delivery_failed`, `webhook_moved_to_dlq` e `webhook_replayed`. Campos mínimos: `requestId` quando houver, `eventId`, `webhookId`, `orderId`, tentativa, duração, status HTTP e código de erro. Não registrar secret, assinatura ou payload integral.

### Tracing

Propagar um identificador de correlação do request de mudança para a outbox e deliveries. Criar spans conceituais para `webhook.enqueue`, `webhook.poll`, `webhook.sign` e `webhook.deliver`. Como a codebase ainda não possui SDK de tracing, a primeira implementação deve preservar IDs nos dados e logs; a adoção de backend de tracing requer decisão separada, sem assumir biblioteca.

## Integração com o sistema existente

| Caminho real | Integração prevista |
|---|---|
| `src/modules/orders/order.service.ts` | Estender `changeStatus` para receber um port funcional `OrderStatusChangedPublisher` e chamá-lo antes do commit, preservando estoque e histórico na mesma transação sem depender do repository de webhooks. |
| `src/modules/orders/order.status.ts` | Reutilizar `OrderStatus` e as transições existentes; filtros de webhook aceitam esses mesmos estados. |
| `src/modules/orders/order.schemas.ts` | Seguir o padrão Zod para params, body e query dos novos contratos. |
| `src/app.ts` | Construir repository/service/controller de webhooks e injetar a implementação `publishWebhookEvent` como `OrderStatusChangedPublisher` ao criar `OrderService`. |
| `src/routes/index.ts` | Registrar `/webhooks` e `/admin/webhooks` sob o prefixo `/api/v1`. |
| `src/middlewares/auth.middleware.ts` | Aplicar `authenticate` ao CRUD e `requireRole('ADMIN')` ao replay. |
| `src/middlewares/validate.middleware.ts` | Validar URL HTTPS, UUIDs, filtros e paginação com o middleware existente. |
| `src/shared/errors/app-error.ts` | Derivar erros de domínio mantendo `statusCode`, `errorCode` e `details`. |
| `src/middlewares/error.middleware.ts` | Reutilizar o envelope HTTP para `AppError`, Zod e Prisma. |
| `src/shared/logger/index.ts` | Usar Pino e ampliar a redaction para secrets e assinaturas de webhook. |
| `src/config/database.ts` | Criar uma instância Prisma própria no processo do worker. |
| `src/server.ts` | Espelhar bootstrap e shutdown em uma nova entrada `src/worker.ts`, sem embutir o worker na API. |
| `prisma/schema.prisma` | Acrescentar futuramente modelos, relações e índices da feature; nenhuma alteração faz parte desta entrega documental. |
| `package.json` | Acrescentar futuramente o script `worker`; nenhuma alteração faz parte desta entrega documental. |
| `tests/orders.test.ts` | Estender testes de transação e status na implementação futura, mantendo os casos atuais de estoque e transição. |

## Dependências e compatibilidade

- Node.js 20 ou superior, TypeScript, Express 4, Prisma 5, MySQL, Zod, Pino, JWT e `crypto` nativo do Node.
- Não é necessário Redis, broker externo ou nova biblioteca de assinatura.
- Migrações futuras devem ser compatíveis com o schema MySQL existente e usar UUID como os modelos atuais.
- O contrato existente de pedidos permanece compatível; a única mudança observável é a nova emissão assíncrona.

## Estratégia de testes

### Unidade

- Seleção de endpoints por cliente/status.
- Renderização determinística e limite de 64 KB.
- HMAC e rotação durante/depois do grace period.
- Cálculo de backoff e transição para DLQ.
- Classificação de `2xx`, timeout, rede e demais status.

### Integração

- Commit cria histórico e outbox atomicamente.
- Falha da outbox reverte status, histórico e estoque.
- Transição sem assinantes não cria evento.
- Worker registra sucesso, retry e DLQ.
- Replay exige `ADMIN` e preserva `event_id`.
- Secrets não aparecem em listagem, histórico ou logs.

### Ponta a ponta

- Cadastrar endpoint, mudar status, receber payload assinado e consultar histórico.
- Simular endpoint lento e confirmar timeout/retry.
- Simular indisponibilidade até DLQ e executar replay.
- Reenviar o mesmo evento e validar que `X-Event-Id` permanece igual.

## Critérios de aceite técnicos

- [ ] Mudança de status e inserção da outbox confirmam ou revertem juntas.
- [ ] Evento elegível fica disponível para polling em até dois segundos após o commit.
- [ ] Em condições normais, a entrega ocorre em menos de dez segundos.
- [ ] Payload contém os campos e headers especificados, não inclui itens e respeita 64 KB.
- [ ] Assinatura HMAC-SHA256 valida com o secret atual e, por 24 horas, com o anterior.
- [ ] Retry sobrevive a reinício e eventos esgotados chegam à DLQ.
- [ ] Ciclos de polling não se sobrepõem e claims concorrentes não reservam o mesmo evento.
- [ ] Evento deixado em `PROCESSING` por crash volta a ser elegível após a expiração da lease.
- [ ] Replay só aceita role `ADMIN` e registra o autor.
- [ ] Tentativas do mesmo evento usam o mesmo `X-Event-Id`.
- [ ] CRUD e histórico seguem autenticação, validação e envelope de erros existentes.
- [ ] Métricas, logs e correlação permitem identificar backlog e falhas sem expor secrets.
- [ ] Testes existentes continuam passando após a futura implementação.

## Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Crescimento das tabelas | Média | Alto | Índices, lotes pequenos, métricas de idade e política futura de retenção |
| Duplicidade no consumidor | Alta por contrato | Médio | Documentar at-least-once e manter `X-Event-Id` estável |
| Vazamento de secret | Baixa | Alto | Redaction, retorno único, HTTPS, rotação e revisão de segurança |
| Worker indisponível | Média | Alto | Processo supervisionado, gauge/idade da fila e shutdown correto |
| Ordering perdido ao escalar | Média no futuro | Médio | Um worker nesta fase e nova ADR antes de escalar |
| Ambiguidade na contagem de retries | Alta até revisão | Médio | Confirmar a questão aberta do RFC antes de codificar |

## Decisões relacionadas

Consulte o [índice de ADRs](adrs/README.md) e o [tracker de rastreabilidade](TRACKER.md).

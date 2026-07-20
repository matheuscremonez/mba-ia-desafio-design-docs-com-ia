# Tracker de Rastreabilidade

Cada linha liga um item verificável dos documentos à sua origem primária. Quando uma especificação detalha algo combinando reunião e padrão do repositório, o item aparece com a fonte que sustenta a afirmação principal; os caminhos de integração são rastreados separadamente.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-CTX-01 | `docs/PRD.md` | Problema | Três clientes B2B pediram notificação de mudança de status | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | `docs/PRD.md` | Motivação | Polling atual é lento e caro para os clientes | TRANSCRICAO | [09:00] Marcos |
| PRD-METRIC-01 | `docs/PRD.md` | Métrica | Menos de 10 segundos atende à expectativa de tempo real | TRANSCRICAO | [09:02] Marcos |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Cadastrar endpoint associado a um cliente | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Gerar e devolver secret no cadastro | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Configurar filtro por status em cada endpoint | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Listar, editar e remover webhooks | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Rotacionar secret com grace period de 24 horas | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Filtrar por status antes de inserir na outbox | TRANSCRICAO | [09:34] Bruno |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Entregar evento de mudança com resumo do pedido | TRANSCRICAO | [09:43] Diego |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Assinar cada entrega com HMAC-SHA256 | TRANSCRICAO | [09:20] Sofia |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Enviar headers de evento, endpoint e timestamp | TRANSCRICAO | [09:44] Diego |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Retentar entregas com backoff progressivo | TRANSCRICAO | [09:17] Diego |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Persistir falha esgotada em DLQ separada | TRANSCRICAO | [09:18] Diego |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Replay manual restrito a ADMIN e auditado | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-13 | `docs/PRD.md` | Requisito Funcional | Consultar as 100 entregas mais recentes | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-14 | `docs/PRD.md` | Requisito Funcional | Manter event_id estável para deduplicação | TRANSCRICAO | [09:25] Diego |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Iniciar entrega abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Evento e mudança de status devem ser atômicos | TRANSCRICAO | [09:41] Diego |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Worker separado com polling de 2 segundos | TRANSCRICAO | [09:10] Larissa |
| PRD-NFR-04 | `docs/PRD.md` | Restrição de Segurança | Aceitar somente endpoint HTTPS | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-05 | `docs/PRD.md` | Restrição | Limitar payload a 64 KB sem truncar | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-06 | `docs/PRD.md` | Garantia | Entrega at-least-once com deduplicação no cliente | TRANSCRICAO | [09:26] Larissa |
| PRD-NFR-07 | `docs/PRD.md` | Limitação | Ordering por pedido depende de worker único | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-08 | `docs/PRD.md` | Segurança | Secrets precisam ser protegidos durante operação | TRANSCRICAO | [09:22] Diego |
| PRD-NFR-09 | `docs/PRD.md` | Restrição Técnica | Reutilizar padrões e stack existentes | TRANSCRICAO | [09:30] Larissa |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Interromper chamada HTTP após timeout de 10 segundos | TRANSCRICAO | [09:42] Diego |
| PRD-OOS-01 | `docs/PRD.md` | Fora de Escopo | E-mail como fallback fica para próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-OOS-02 | `docs/PRD.md` | Fora de Escopo | Rate limiting será observado antes de decidir | TRANSCRICAO | [09:39] Larissa |
| PRD-OOS-03 | `docs/PRD.md` | Fora de Escopo | Dashboard visual é projeto separado | TRANSCRICAO | [09:40] Larissa |
| PRD-OOS-04 | `docs/PRD.md` | Fora de Escopo | Arquivamento após cerca de 30 dias foi adiado | TRANSCRICAO | [09:08] Diego |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Reservar dois dias úteis para revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| PRD-PLAN-01 | `docs/PRD.md` | Prazo | Feature estimada em três sprints | TRANSCRICAO | [09:47] Larissa |
| RFC-DEC-01 | `docs/RFC.md` | Decisão | Usar outbox no MySQL existente | TRANSCRICAO | [09:08] Larissa |
| RFC-DEC-02 | `docs/RFC.md` | Decisão | Executar worker em processo separado | TRANSCRICAO | [09:11] Diego |
| RFC-DEC-03 | `docs/RFC.md` | Decisão | Retry progressivo seguido de DLQ | TRANSCRICAO | [09:17] Larissa |
| RFC-DEC-04 | `docs/RFC.md` | Decisão | HMAC-SHA256 com secret por endpoint | TRANSCRICAO | [09:22] Sofia |
| RFC-DEC-05 | `docs/RFC.md` | Decisão | Garantia at-least-once em vez de exactly-once | TRANSCRICAO | [09:26] Larissa |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa Descartada | Chamada HTTP síncrona bloquearia a transação | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa Descartada | Redis adicionaria infraestrutura desnecessária | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa Descartada | Trigger MySQL não notifica processo externo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa Descartada | Exactly-once exigiria coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa Descartada | Retry indefinido manteria eventos para sempre | TRANSCRICAO | [09:15] Diego |
| RFC-OPEN-01 | `docs/RFC.md` | Questão em Aberto | Rate limiting por cliente ou endpoint | TRANSCRICAO | [09:38] Diego |
| RFC-OPEN-02 | `docs/RFC.md` | Questão em Aberto | Estratégia de escala e ordering futuro | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-03 | `docs/RFC.md` | Questão em Aberto | Política de retenção e arquivamento | TRANSCRICAO | [09:08] Diego |
| RFC-OPEN-04 | `docs/RFC.md` | Ambiguidade | Cinco tentativas versus cinco intervalos de backoff | TRANSCRICAO | [09:48] Larissa |
| FDD-FLOW-01 | `docs/FDD.md` | Fluxo | Inserir snapshot na mesma transação do status | TRANSCRICAO | [09:40] Bruno |
| FDD-FLOW-02 | `docs/FDD.md` | Fluxo | Worker lê pendentes mais antigos em lotes | TRANSCRICAO | [09:08] Diego |
| FDD-FLOW-03 | `docs/FDD.md` | Fluxo | DLQ armazena payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| FDD-FLOW-04 | `docs/FDD.md` | Fluxo | Replay recoloca evento como pendente | TRANSCRICAO | [09:18] Diego |
| FDD-CONTRACT-01 | `docs/FDD.md` | Contrato HTTP | Endpoint POST cadastra webhook | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRACT-02 | `docs/FDD.md` | Contrato HTTP | Endpoint GET lista webhooks do cliente | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRACT-03 | `docs/FDD.md` | Contrato HTTP | Endpoint PATCH edita webhook | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRACT-04 | `docs/FDD.md` | Contrato HTTP | Endpoint DELETE remove webhook | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRACT-05 | `docs/FDD.md` | Contrato HTTP | Endpoint permite rotação de secret | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRACT-06 | `docs/FDD.md` | Contrato HTTP | GET de deliveries retorna histórico | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRACT-07 | `docs/FDD.md` | Contrato HTTP | POST administrativo executa replay | TRANSCRICAO | [09:35] Diego |
| FDD-PAYLOAD-01 | `docs/FDD.md` | Contrato de Evento | Payload contém IDs, estados, timestamp e total | TRANSCRICAO | [09:43] Diego |
| FDD-PAYLOAD-02 | `docs/FDD.md` | Restrição de Payload | Itens do pedido não fazem parte do evento | TRANSCRICAO | [09:43] Diego |
| FDD-HEADER-01 | `docs/FDD.md` | Contrato de Header | Enviar Event ID, assinatura e timestamp | TRANSCRICAO | [09:44] Diego |
| FDD-HEADER-02 | `docs/FDD.md` | Contrato de Header | Enviar Webhook ID para identificar o cadastro | TRANSCRICAO | [09:44] Sofia |
| FDD-ERR-01 | `docs/FDD.md` | Padrão de Erro | Códigos do módulo usam prefixo WEBHOOK_ | TRANSCRICAO | [09:29] Larissa |
| FDD-ERR-02 | `docs/FDD.md` | Erro | URL HTTP deve gerar erro de validação | TRANSCRICAO | [09:23] Sofia |
| FDD-ERR-03 | `docs/FDD.md` | Erro | Payload acima de 64 KB deve falhar, não truncar | TRANSCRICAO | [09:23] Sofia |
| FDD-RES-01 | `docs/FDD.md` | Resiliência | Chamada HTTP usa timeout de 10 segundos | TRANSCRICAO | [09:42] Diego |
| FDD-OBS-01 | `docs/FDD.md` | Observabilidade | Histórico inclui resultado, payload, resposta e duração | TRANSCRICAO | [09:34] Marcos |
| ADR-001 | `docs/adrs/ADR-001-outbox-transacional-no-mysql.md` | Decisão | Outbox transacional no MySQL | TRANSCRICAO | [09:08] Larissa |
| ADR-002 | `docs/adrs/ADR-002-worker-separado-com-polling.md` | Decisão | Worker separado com polling de 2 segundos | TRANSCRICAO | [09:10] Larissa |
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | Retry limitado com DLQ separada | TRANSCRICAO | [09:18] Diego |
| ADR-004 | `docs/adrs/ADR-004-autenticacao-hmac-por-endpoint.md` | Decisão | HMAC-SHA256 e secret por endpoint | TRANSCRICAO | [09:22] Sofia |
| ADR-005 | `docs/adrs/ADR-005-entrega-at-least-once.md` | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Reutilizar módulos, erros, logs e validação | TRANSCRICAO | [09:30] Larissa |
| ADR-007 | `docs/adrs/ADR-007-snapshot-do-payload-na-outbox.md` | Decisão | Persistir snapshot renderizado na inserção | TRANSCRICAO | [09:52] Larissa |
| FDD-INT-01 | `docs/FDD.md` | Integração com Código | `changeStatus` já concentra a transação e recebe dependências pelo construtor | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | `docs/FDD.md` | Integração com Código | Máquina de estados define transições permitidas | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração com Código | Schemas do domínio usam Zod e UUID | CODIGO | `src/modules/orders/order.schemas.ts` |
| FDD-INT-04 | `docs/FDD.md` | Integração com Código | `app.ts` funciona como composition root de repositories, services e controllers | CODIGO | `src/app.ts` |
| FDD-INT-05 | `docs/FDD.md` | Integração com Código | Rotas dos módulos ficam sob `/api/v1` | CODIGO | `src/routes/index.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração com Código | JWT expõe roles ADMIN e OPERATOR e `requireRole` | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-07 | `docs/FDD.md` | Integração com Código | Middleware central transforma AppError, Zod e Prisma | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-08 | `docs/FDD.md` | Integração com Código | AppError carrega status, código e detalhes | CODIGO | `src/shared/errors/app-error.ts` |
| FDD-INT-09 | `docs/FDD.md` | Integração com Código | Pino já aplica redaction de credenciais | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-10 | `docs/FDD.md` | Integração com Código | Factory existente cria PrismaClient por processo | CODIGO | `src/config/database.ts` |
| FDD-INT-11 | `docs/FDD.md` | Integração com Código | Bootstrap atual define padrão de shutdown | CODIGO | `src/server.ts` |
| FDD-INT-12 | `docs/FDD.md` | Integração com Código | Modelos usam MySQL, UUID, relações e índices Prisma | CODIGO | `prisma/schema.prisma` |
| FDD-INT-13 | `docs/FDD.md` | Integração com Código | Runtime é Node 20 e scripts usam TypeScript/tsx | CODIGO | `package.json` |
| FDD-TEST-01 | `docs/FDD.md` | Integração com Testes | Testes atuais verificam transação, estoque e status | CODIGO | `tests/orders.test.ts` |

## Cobertura declarada

- Requisitos funcionais do PRD: **14/14**.
- Requisitos não funcionais do PRD: **10/10**.
- Alternativas do RFC: **5/5**.
- Questões abertas do RFC: **4/4**.
- Contratos públicos do FDD: **7/7**.
- ADRs: **7/7**.
- Linhas com `Fonte = TRANSCRICAO`: **74 de 88 (84,1%)**.
- Linhas com `Fonte = CODIGO`: **14**, todas com caminhos reais verificados.

A cobertura acima considera os itens identificáveis principais — requisitos, decisões, alternativas, restrições, contratos, fluxos e integrações — e supera o mínimo de 80% exigido.

# PRD — Sistema de Webhooks de Notificação de Pedidos

## Resumo e contexto da feature

O Order Management System passará a notificar sistemas de clientes B2B quando um pedido mudar de status. A primeira versão oferece webhooks somente de saída, configuráveis por cliente e por status de interesse, com entrega assíncrona, assinatura e histórico operacional.

Atlas Comercial, MaxDistribuição e Nova Cargo solicitaram formalmente a funcionalidade. Hoje eles consultam `GET /orders` repetidamente; para esses clientes, receber a mudança em menos de dez segundos é suficiente para caracterizar tempo real. A Atlas indicou risco de migração para um concorrente se a capacidade não estiver disponível até o fim do trimestre.

## Problema e motivação

O polling feito pelos clientes aumenta custo e latência, não oferece aviso imediato e obriga cada integração a descobrir mudanças por comparação. Para o OMS, incorporar chamadas HTTP diretamente na mudança de status criaria dependência entre a transação interna e a disponibilidade de terceiros.

A feature deve substituir o polling como mecanismo principal de notificação sem comprometer a consistência do pedido, do histórico e do estoque.

## Público-alvo e cenários de uso

### Público-alvo

- Equipes técnicas de clientes B2B que integram pedidos aos próprios sistemas.
- Operadores autenticados que administram endpoints de clientes.
- Administradores responsáveis por investigar falhas e reprocessar eventos.
- Engenharia e segurança responsáveis pela operação do OMS.

### Cenários principais

1. Um operador cadastra um endpoint HTTPS para um cliente e escolhe os status desejados.
2. O pedido muda para `SHIPPED`; o endpoint interessado recebe `order.status_changed`.
3. O consumidor valida a assinatura e deduplica pelo ID do evento.
4. Um endpoint fica indisponível; o OMS retenta e registra cada resultado.
5. Após o esgotamento dos retries, um administrador corrige a causa e executa replay da DLQ.
6. Um cliente consulta as 100 entregas mais recentes para diagnosticar sua integração.

## Objetivos e métricas de sucesso

| Objetivo | Métrica | Meta |
|---|---|---|
| Reduzir a latência percebida | Tempo entre commit da mudança e início da entrega | Menos de 10 segundos em condições normais |
| Não perder eventos confirmados | Mudanças elegíveis com evento persistido | 100% na mesma transação |
| Permitir recuperação de falhas | Eventos esgotados preservados na DLQ | 100% com motivo e payload disponíveis |
| Tornar duplicidades tratáveis | Entregas e retries com ID estável | 100% com `X-Event-Id` |
| Proteger autoria e integridade | Entregas assinadas | 100% com HMAC-SHA256 por endpoint |

A primeira meta vem diretamente da expectativa dos clientes. As metas de 100% expressam invariantes verificáveis das decisões de atomicidade, DLQ, identidade e assinatura; não são promessa de disponibilidade total do endpoint externo.

## Escopo

### Incluído

- Cadastro, listagem, edição e remoção de endpoints por cliente.
- Filtro de notificações pelos status escolhidos.
- Secret exclusivo por endpoint, gerado pelo OMS.
- Rotação de secret com 24 horas de grace period.
- Entrega outbound HTTPS para mudanças de status.
- Histórico das 100 entregas mais recentes por endpoint.
- Retry progressivo, DLQ persistida e replay administrativo.
- Autenticação JWT no CRUD e role `ADMIN` no replay.
- Logs, métricas e correlação operacional.

### Fora de escopo

- E-mail como fallback; adiado para uma fase futura.
- Dashboard visual; será um projeto separado do frontend.
- Rate limiting de saída; será observado antes de uma decisão.
- Arquivamento automático de entregas após cerca de 30 dias.
- Escala horizontal com múltiplos workers e ordering nesse cenário.
- Webhooks inbound enviados por clientes ao OMS.
- Garantia exactly-once ou ordenação global.

## Requisitos funcionais

| ID | Requisito |
|---|---|
| PRD-FR-01 | Permitir que usuário autenticado cadastre endpoint HTTPS associado a um cliente. |
| PRD-FR-02 | Gerar um secret exclusivo no cadastro e devolvê-lo ao solicitante. |
| PRD-FR-03 | Permitir selecionar os status de pedido que cada endpoint deseja receber. |
| PRD-FR-04 | Permitir listar, editar e remover configurações de webhook. |
| PRD-FR-05 | Permitir rotação do secret, mantendo o anterior válido por 24 horas. |
| PRD-FR-06 | Criar um evento somente quando o novo status estiver no filtro de algum endpoint ativo do cliente. |
| PRD-FR-07 | Entregar evento `order.status_changed` com identificação, timestamp e resumo do pedido. |
| PRD-FR-08 | Assinar cada entrega com HMAC-SHA256 usando o secret exclusivo do endpoint. |
| PRD-FR-09 | Incluir headers de identificação do evento, endpoint e instante do envio. |
| PRD-FR-10 | Retentar entregas malsucedidas conforme a política progressiva. |
| PRD-FR-11 | Mover eventos esgotados para DLQ persistida com payload, motivo e timestamp. |
| PRD-FR-12 | Permitir replay manual da DLQ somente a usuários `ADMIN`, registrando o autor. |
| PRD-FR-13 | Exibir as 100 entregas mais recentes de um endpoint, incluindo sucesso/falha, payload, resposta e duração. |
| PRD-FR-14 | Manter o mesmo `event_id` em tentativas e replay para permitir deduplicação. |

## Requisitos não funcionais

| ID | Requisito |
|---|---|
| PRD-NFR-01 | Iniciar a entrega em menos de dez segundos em condições normais. |
| PRD-NFR-02 | Persistir evento e mudança de status atomicamente no MySQL. |
| PRD-NFR-03 | Executar o worker em processo separado, com polling de dois segundos. |
| PRD-NFR-04 | Aceitar somente URLs HTTPS. |
| PRD-NFR-05 | Rejeitar, sem truncar, payload serializado acima de 64 KB. |
| PRD-NFR-06 | Oferecer at-least-once e documentar a responsabilidade de deduplicação do consumidor. |
| PRD-NFR-07 | Preservar ordenação por pedido apenas no cenário inicial de worker único. |
| PRD-NFR-08 | Não registrar secrets, assinaturas ou payload integral em logs operacionais. |
| PRD-NFR-09 | Reutilizar MySQL, Prisma, Zod, Pino, JWT, `AppError` e middleware existentes. |
| PRD-NFR-10 | Interromper chamadas HTTP que não respondam em dez segundos e tratá-las como falha retentável. |

## Decisões e trade-offs principais

- **Outbox no MySQL:** preserva atomicidade e evita nova infraestrutura, mas adiciona polling e crescimento de tabelas.
- **Worker único e separado:** isola a API e mantém ordering implícito por pedido, mas limita escala e disponibilidade do consumidor.
- **Retry limitado e DLQ:** cobre falhas transitórias e preserva evidência, mas demanda replay manual para falhas permanentes.
- **HMAC por endpoint:** limita impacto de vazamento e prova integridade, mas exige gestão e rotação segura de secrets.
- **At-least-once:** evita perda silenciosa, mas transfere deduplicação ao cliente.
- **Snapshot na inserção:** preserva o estado histórico, mas duplica dados na outbox.

Os registros completos estão em [`docs/adrs/`](adrs/README.md).

## Dependências

- Transação existente de mudança de status em `OrderService.changeStatus`.
- Banco MySQL e Prisma já usados pelo OMS.
- Autenticação JWT e roles `ADMIN`/`OPERATOR` existentes.
- Estados e transições atuais de pedidos.
- Pino, Zod, `AppError` e middleware central de erros.
- Disponibilidade de endpoints HTTPS mantidos pelos clientes.
- Dois dias úteis de revisão de segurança por Sofia antes do deploy.

## Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Endpoint externo indisponível ou lento | Alta | Médio | Timeout de 10 s, retry progressivo, DLQ e histórico |
| Crescimento de outbox e deliveries | Média | Alto | Índices, polling em lotes, métricas de backlog e retenção futura |
| Secret exposto | Baixa | Alto | Secret por endpoint, HTTPS, redaction, rotação e revisão de segurança |
| Consumidor processar duplicidade | Alta por contrato | Médio | `X-Event-Id`, documentação clara e exemplos de deduplicação |
| Worker único parar | Média | Alto | Processo supervisionado e alerta pela idade da pendência mais antiga |
| Perda de ordering após escala | Média no futuro | Médio | Manter um worker nesta fase e decidir particionamento antes de escalar |
| Interpretação divergente da política de retries | Alta até revisão | Médio | Resolver a questão aberta do RFC antes da implementação do worker |

## Critérios de aceitação

- [ ] Usuário autenticado consegue criar, listar, editar e remover endpoints.
- [ ] URL sem HTTPS é rejeitada.
- [ ] Secret é exclusivo, aparece somente na criação/rotação e aceita sobreposição por 24 horas.
- [ ] Mudança para status não assinado não cria outbox.
- [ ] Mudança elegível e outbox confirmam ou revertem juntas.
- [ ] Entrega normal começa em menos de dez segundos.
- [ ] Payload e headers seguem o contrato e o corpo não excede 64 KB.
- [ ] Timeout ou resposta não `2xx` gera histórico e retry.
- [ ] Esgotamento de retries cria DLQ recuperável.
- [ ] Replay rejeita `OPERATOR`, aceita `ADMIN` e registra autoria.
- [ ] Entregas repetidas preservam `X-Event-Id`.
- [ ] Consulta apresenta as 100 entregas mais recentes.
- [ ] Logs e respostas comuns não expõem secrets.

## Estratégia de testes e validação

### Testes automatizados

- Unidade: filtros, HMAC, limite de payload, rotação e backoff.
- Integração: atomicidade com status/histórico/estoque/outbox, autenticação, CRUD, DLQ e replay.
- Ponta a ponta: cadastro → mudança de status → entrega assinada → histórico.
- Regressão: manter os testes atuais de pedidos, estoque, transições e autenticação.

### Validação operacional

- Medir tempo do commit até o início da entrega.
- Simular `2xx`, `4xx`, `5xx`, timeout e erro de rede.
- Reiniciar o worker entre tentativas e confirmar preservação do agendamento.
- Verificar métricas de backlog, duração, retry e DLQ.
- Auditar logs para garantir redaction de credenciais.
- Submeter HMAC, geração/rotação de secret e replay à revisão de segurança reservada.

## Rastreabilidade

Requisitos, decisões e restrições deste PRD estão ligados às fontes no [Tracker](TRACKER.md).

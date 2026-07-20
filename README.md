# Da Reunião ao Documento: Design Docs Gerados por IA

## Sobre o desafio

Este repositório transforma a transcrição de uma reunião técnica sobre webhooks de pedidos em um pacote de documentação acionável. A entrega separa produto, proposta arquitetural, implementação e decisões pontuais entre PRD, RFC, FDD e ADRs, mantendo um tracker que liga cada afirmação relevante à reunião ou ao código existente.

O código do Order Management System foi usado exclusivamente como contexto. `src/`, `prisma/`, `tests/`, configurações e `TRANSCRICAO.md` não foram alterados. O enunciado original está disponível no [repositório base do desafio](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Ferramentas de IA utilizadas

- **OpenAI Codex:** leu a transcrição e o repositório, classificou evidências, redigiu os documentos e executou as verificações de estrutura, rastreabilidade e escopo do diff.

A IA foi usada como ferramenta de produção, mas cada documento passou por revisão cruzada com timestamps e caminhos reais. Não foi usada pesquisa externa para completar lacunas: pontos sem decisão suficiente foram mantidos como questões abertas.

## Workflow adotado

1. **Reconhecimento do repositório:** inventário da stack, módulos, transação de pedidos, autenticação, erros, logger, rotas, schema Prisma e testes.
2. **Extração dirigida da reunião:** separação entre requisitos, decisões fechadas, alternativas descartadas, limitações e itens adiados.
3. **Tracker inicial:** criação de IDs para impedir que requisitos ou decisões aparecessem sem fonte.
4. **ADRs primeiro:** registro isolado das sete decisões que sustentam a arquitetura.
5. **RFC:** consolidação da proposta, dos trade-offs e das questões abertas, sem detalhar contratos.
6. **FDD:** especificação dos fluxos, contratos, erros, persistência, resiliência, observabilidade e integração com o código.
7. **PRD:** consolidação do problema, público, escopo, métricas e critérios de aceitação.
8. **Tracker definitivo:** varredura dos documentos e conferência de percentuais e caminhos.
9. **Revisão final:** checklist estrutural, validação de links e confirmação de que apenas documentação foi modificada.

## Prompts customizados

Os prompts abaixo representam as instruções de trabalho usadas para impedir geração genérica e manter rastreabilidade.

### Extração de evidências

```text
Leia TRANSCRICAO.md e classifique cada item relevante como:
DECISAO_FECHADA, REQUISITO, ALTERNATIVA_DESCARTADA, FORA_DE_ESCOPO,
QUESTAO_ABERTA ou LIMITACAO.

Para cada item, preserve o timestamp e o nome do falante. Não transforme uma
sugestão, pergunta ou hipótese em decisão. Quando falas posteriores corrigirem
falas anteriores, use a versão final e registre a divergência quando ela afetar
a implementação.
```

### Integração com o código

```text
Inspecione o repositório sem alterar src/, prisma/, tests/ ou configurações.
Mapeie como a feature de webhooks se integraria aos padrões realmente existentes:
transações, módulos, rotas, validação, autenticação, erros, logs e Prisma.

Para cada afirmação, informe o caminho real do arquivo. Não proponha biblioteca,
framework ou padrão que não esteja no código ou na transcrição; detalhes derivados
devem ser identificados como proposta de implementação.
```

### Revisão cruzada dos documentos

```text
Revise PRD, RFC, FDD, ADRs e TRACKER como um pacote único.

- PRD responde por que e o quê.
- RFC apresenta proposta, alternativas e questões abertas.
- ADR registra uma decisão isolada e suas consequências.
- FDD especifica como implementar.
- TRACKER prova a origem de requisitos, decisões e restrições.

Sinalize duplicação de altura, contradições, caminhos inexistentes, números sem
fonte e itens da reunião que foram descartados mas aparecem como escopo.
```

## Iterações e ajustes

Foram realizados cinco ciclos principais:

1. **Inventário e fronteiras:** a primeira organização misturava fatos de produto, decisões e detalhes técnicos. O conteúdo foi redistribuído para manter o PRD em produto, o RFC em arquitetura e o FDD em implementação.
2. **ADRs e código real:** decisões genéricas foram refinadas com pontos concretos como `OrderService.changeStatus`, `Prisma.TransactionClient`, `requireRole`, `AppError` e Pino.
3. **Contratos e ambiguidade:** ao detalhar o retry, foi identificada uma inconsistência na reunião entre “cinco tentativas” e cinco intervalos de backoff. Em vez de ocultá-la, o RFC registra a questão e o FDD declara a interpretação proposta para revisão.
4. **Auditoria de rastreabilidade:** requisitos, contratos, alternativas e integrações foram comparados com o tracker; fontes genéricas foram substituídas por timestamps e caminhos verificáveis.
5. **Revisão técnica independente:** uma segunda análise por IA identificou pontos de refinamento no claim do worker, no acoplamento entre pedidos e webhooks e em itens compostos do tracker. O FDD passou a definir claim atômico com lease recuperável e port funcional injetado; PRD e tracker foram granularizados para manter uma fonte precisa por afirmação.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/PRD.md`](docs/PRD.md) — problema, escopo, requisitos e critérios de aceite.
2. [`docs/RFC.md`](docs/RFC.md) — proposta arquitetural, alternativas e questões abertas.
3. [`docs/adrs/`](docs/adrs/README.md) — decisões isoladas e seus trade-offs.
4. [`docs/FDD.md`](docs/FDD.md) — fluxos, contratos e desenho de implementação.
5. [`docs/TRACKER.md`](docs/TRACKER.md) — origem de cada item relevante.
6. [`TRANSCRICAO.md`](TRANSCRICAO.md) — fonte primária da reunião.

## Estrutura da entrega

```text
.
├── README.md
├── TRANSCRICAO.md
└── docs/
    ├── PRD.md
    ├── RFC.md
    ├── FDD.md
    ├── TRACKER.md
    └── adrs/
        ├── README.md
        ├── ADR-001-outbox-transacional-no-mysql.md
        ├── ADR-002-worker-separado-com-polling.md
        ├── ADR-003-retry-com-backoff-e-dlq.md
        ├── ADR-004-autenticacao-hmac-por-endpoint.md
        ├── ADR-005-entrega-at-least-once.md
        ├── ADR-006-reuso-dos-padroes-do-projeto.md
        └── ADR-007-snapshot-do-payload-na-outbox.md
```

## Estado da proposta

O pacote está pronto para revisão técnica. A implementação futura deve começar somente depois de os revisores resolverem a contagem exata de tentativas indicada como questão aberta no RFC e concluírem a revisão de segurança prevista na reunião.

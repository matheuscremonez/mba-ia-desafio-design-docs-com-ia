# ADR-004 — Autenticação HMAC por endpoint

## Status

Aceito.

## Contexto

O OMS enviará dados de pedidos para endpoints fora da infraestrutura da empresa. O consumidor precisa verificar autoria e integridade do corpo recebido, sem que o vazamento de uma credencial comprometa todos os clientes.

## Decisão

Assinar os bytes exatos do corpo JSON com HMAC-SHA256 e enviar a assinatura em `X-Signature`. Cada endpoint terá um secret único, gerado pela plataforma e revelado na criação ou rotação.

A rotação manterá o secret anterior válido por 24 horas. As URLs cadastradas deverão usar HTTPS. Os logs nunca devem expor secrets nem assinaturas sensíveis.

## Alternativas Consideradas

- **Secret global da plataforma:** descartado porque o comprometimento de uma credencial afetaria todos os endpoints.
- **Payload sem assinatura:** descartado porque não permite verificar autoria nem adulteração.
- **Troca imediata sem grace period:** descartada porque não oferece janela segura para o cliente atualizar seu consumidor.

## Consequências

### Positivas

- Consumidores podem validar origem e integridade com bibliotecas amplamente disponíveis.
- Comprometimento fica isolado ao endpoint correspondente.
- A rotação reduz risco operacional sem exigir troca instantânea.

### Negativas

- Secrets precisam ser armazenados, mascarados e rotacionados com cuidado.
- Durante 24 horas dois secrets podem validar assinaturas.
- Consumidores precisam implementar comparação segura da assinatura.

## Fontes

- TRANSCRICAO: [09:19–09:24] Sofia, Bruno, Diego e Larissa.
- CODIGO: `src/shared/logger/index.ts`; `src/modules/orders/order.schemas.ts` como referência de validação Zod.

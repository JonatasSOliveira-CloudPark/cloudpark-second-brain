# #906 — Avaliação negativa em horário de plantão

- Issue: https://github.com/cloudpark/cloudpark-erp/issues/906
- PR ERP: https://github.com/cloudpark/cloudpark-erp/pull/952 (branch `cloudpark/cloudpark-erp/906-plantao-avaliacao-negativa`, base `master`)
- PR app: https://github.com/cloudpark/cloudpark-parkpro/pull/187 (branch `cloudpark/cloudpark-erp/906-test`, base `test`)
- Relacionado: [[686 - Aceite de plantão na reabertura de chamado]]
- Notas técnicas: [[CloudPark ERP - Notas técnicas]]
- Decisão: [[2026-11-23 - Avaliação negativa em plantão sem aceite vai para o próximo dia útil (#906)]]

## Problema
Avaliação negativa feita em horário de plantão reabria o chamado como plantão sem o aceite da cobrança. O aceite precisa existir antes da reabertura como plantão.

## O que o ERP entrega
- `GET evaluation-situation` devolve `kind`: `negative` quando o ERP reabre sozinho e `suggestion` quando só sugere a reabertura. Sem nada a perguntar, `kind` vem `null`.
- Na sugestão, a pergunta "Deseja reabrir o chamado?" vem antes da escolha de plantão. A escolha (com `on_call_charge_accepted`) só aparece depois do sim e só em plantão.
- Bloco `on_call` (só em plantão; fora dele, `null`):
  - `title`: Constance `SUPPORT_EVALUATION_REOPEN_ON_CALL_TITLE`
  - `prompt`, `options` (`on_call` e `next_business_day`) e `warning_message`: Constance
  - `confirmation_text`: a mesma constante do #686 (`TicketOpeningCheckMessages.ON_CALL_CHARGE_CONFIRMATION_TEXT`)
- Sem aceite, o chamado vai para a fila do próximo dia útil, sem cobrança e sem alarme. Só o caminho com aceite grava o aceite e avisa o plantão.

## Estado (2026-11-23)
- Confirmado: contrato e testes no ERP (78 testes passando nas classes de situação, reabertura e plantão). Commit `5bcda5a1` no PR #952.
- Pendente: o app (PR #187) precisa ser testado contra o contrato novo.
- Pendente: validar os textos novos de Constance com o suporte (título, prompt, opções e aviso).
- Pendente: o revisor rkoball pediu mudanças no PR #952 e a liberação ainda não aconteceu.
- Pendente: o `accept-reopen-suggestion` ainda não devolve a mensagem da fila do próximo dia útil (não bloqueante).

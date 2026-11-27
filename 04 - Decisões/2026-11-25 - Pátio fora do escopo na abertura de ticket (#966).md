# 2026-11-25 — Pátio fora do escopo na abertura de ticket (#966)

- Projeto: ParkPro (app) e CloudPark ERP
- Task: cloudpark/cloudpark-erp#966 — "Estacionamento inválido ou inexistente" ao abrir ticket pelo pátio 403 (gerente com mais de um pátio)

## Contexto
A mensagem "Estacionamento invalido ou inexistente." não dizia o motivo e não distinguia pátio inexistente de pátio de outro cliente. O app tinha o pátio anterior preso após troca de conta.

## Decisão
- Pátio inexistente e pátio fora do escopo do usuário recebem a mesma resposta: 400, `code: "PARKING_NOT_IN_USER_SCOPE"`, `error: "Você não tem acesso a este estacionamento."`, sem eco do id e sem `fields`.
- O `parking_id` e o `request_type_id` do opening-check e do on-call-charge-check são lidos como inteiro. A busca é feita só entre os pátios e tipos de artigo permitidos ao usuário.
- Tipo de artigo inexistente e tipo não permitido para o pátio recebem a mesma resposta: 403 `REQUEST_TYPE_NOT_ALLOWED_FOR_PARKING`.
- O app mapeia o código novo com mensagem fixa, sem exibir o texto do servidor.

## Justificativa
- Resposta diferente para "não existe" e "não é seu" revela quais ids de pátio existem para qualquer usuário logado.
- Mensagem de acesso ao pátio atual não revela outros pátios do usuário.

## Consequências
- Versões antigas do app que não conhecem o código mostram a mensagem genérica de "não foi possível validar"; o PR declara isso.
- ERP sobe antes do app.
- Ficou fora de escopo: `Estacionamento inválido ou inexistente.` ainda aparece no login (`parkpro/domain.py`) e no artigo interno (`parkpro/domain.py`, `parkpro/views.py`).
- A regra "mesma resposta para inexistente e não autorizado" vale para este projeto. Virar padrão global só com confirmação.

## Atualização (2026-11-26)
- Erro de rede do boto (`BotoCoreError`) na checagem de pátio vira 503 `PARKING_SCOPE_UNAVAILABLE`, com `log()`. Antes saía como 500 sem log.
- Usuário de Dashboard apagado no Cognito (`UserNotFoundException`) é tratado como sem acesso (400 `PARKING_NOT_IN_USER_SCOPE`), e não como falha temporária. Decidido na revisão da PR #979 (commit `a07b2117`).
- Os textos de recusa do opening-check vêm de `TICKET_ERROR_MESSAGES`, como na criação. Antes o 403 divergia (sem acento).
- A PR #979 foi mesclada no `master` em 2026-11-26. As mesmas mudanças foram levadas para a release `26.11.23.5` na PR #986 (base `26.11.23.5`, sem revisor).
- Pendente: a conta de teste `operador1` do pátio 1550 foi aceita pelo ERP real durante os testes. Dono da conta precisa conferir e trocar ou desativar. Credencial não registrada aqui.

## Lado do app (ParkPro), atualizado em 2026-11-26
- Decisão: o login de operador limpa o pátio selecionado e a organização da conta anterior antes de iniciar a nova sessão. Não foi colocado no logout, porque o login é o ponto em que a conta nova passa a valer.
- Decisão: `PARKING_NOT_IN_USER_SCOPE`, `REQUEST_TYPE_NOT_ALLOWED_FOR_PARKING` e `PARKING_SCOPE_UNAVAILABLE` têm mensagem fixa no app (`Ticket.error.ts` e `TicketOpeningCheck.error.ts`). A mensagem do servidor não aparece na tela.
- Cadeia de PRs (ParkPro): [#191](https://github.com/cloudpark/cloudpark-parkpro/pull/191) para `test` (mesclada em 2026-11-26, merge `855a8e880`); [#192](https://github.com/cloudpark/cloudpark-parkpro/pull/192) para `stable`; [#193](https://github.com/cloudpark/cloudpark-parkpro/pull/193) para `release_candidate`. As três têm o mesmo conteúdo do app, sem revisor.
- Pendente: o PR do ERP (`cloudpark/cloudpark-erp/966`, commit `53e0074f`) ainda não foi aberto. Sem ele, a recusa por falta de acesso cai na mensagem genérica.

# 2026-11-23 — Avaliação negativa em plantão sem aceite vai para o próximo dia útil (#906)

- Projeto: [[906 - Avaliação negativa em horário de plantão]]

## Contexto
Avaliação negativa em horário de plantão reabria o chamado como plantão sem a cobrança aceita. O app ParkPro antigo, ainda instalado, não envia `on_call_charge_accepted`.

## Decisão
- Plantão só com aceite da cobrança. Sem aceite, o chamado vai para a fila do próximo dia útil, sem cobrança e sem alarme.
- Campo `on_call_charge_accepted` ausente conta como sem aceite. Isso mantém compatível o app antigo.
- Na sugestão de reabertura, a pergunta "Deseja reabrir o chamado?" vem antes da escolha de plantão.
- A mensagem de reabertura só existe para a fila do próximo dia útil. Reabertura com aceite não recebe mensagem.

## Justificativa
- A cobrança de plantão só pode ser feita com aceite registrado.
- Não quebrar o app já instalado, que ainda não envia o campo novo.

## Consequências
- O app novo precisa mostrar a pergunta de reabertura antes da escolha de plantão.
- Campos novos do bloco `on_call` são opcionais; sem plantão, o bloco vem `null`.
- Quando o app antigo sair de uso, a tolerância ao campo ausente pode ser revista.

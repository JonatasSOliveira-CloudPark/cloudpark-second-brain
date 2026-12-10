# Promoção para release_candidate — exige aprovação do QA

Aprendizado da promoção da atividade cloudpark-erp#813 para a `release_candidate`.

**Status:** pendente de confirmação. Foi dito pelo dono do projeto ParkPro. Antes de tratar como regra geral da CloudPark, confirmar se vale para todos os projetos.

## A regra
Uma atividade só vai para a `release_candidate` depois de aprovada pelo QA. Isso significa o comentário de aprovação do QA na issue (tabela com "STATUS: Aprovado"). Estar mergeada na `test` não basta. Aprovação de code review (review do PR) também não basta.

## Como conferir
- Na issue, procurar o comentário do QA com a linha de status.
- No PR, a aprovação do revisor de código não conta como aprovação do QA.

## Por que importa
Na conferência da RC do ParkPro, duas atividades estavam mergeadas na `test` e sem aprovação do QA. Sem a checagem, elas iriam para a RC sem validação.

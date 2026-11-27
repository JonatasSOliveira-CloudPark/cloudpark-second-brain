# 2026-11-17 - Informar local incorreto na chegada sem GPS (#176)

**Abrangência:** projeto (ParkPro). **Status:** decidido e implementado. PR #184 mesclada em `test` (2026-11-18). PR #190 aberta para `release_candidate` (2026-11-24).

## Contexto
O técnico chega ao endereço da visita e nem sempre encontra o local certo. Precisa de uma saída que avise o suporte, em vez de registrar uma chegada errada. A task (#176) citava validação por localização como opção, mas recomendava a versão simples primeiro.

## Decisão
- Na visita em deslocamento ou no local, o técnico toca em "Não é o local correto" e escolhe um motivo: Endereço cadastrado incorreto, Pátio com mais de uma unidade/entrada, Não encontrei o local, ou Outro.
- A observação é obrigatória só em "Outro". Nos demais motivos é opcional.
- O app não coleta a localização do aparelho nesta versão. O critério de localização da task fica para uma versão futura.
- A visita vai para o status `wrong_location` ("Local incorreto, aguardando correção") até o suporte liberar no ERP. Depois da liberação, volta para "Técnico notificado".
- Confirmar fica desabilitado durante o envio.

## Justificativa
- O QA confirmou, em 2026-11-17, que o técnico não precisa informar GPS ou localização nesta versão.
- Um motivo fixo e uma observação só quando for "Outro" tornam o registro consultável sem depender de texto livre.
- O status próprio deixa a visita fora das ações de chegada e de início de serviço, até a correção.

## Consequências
- A PR do ERP (`cloudpark-erp` #943, branch `cloudpark/cloudpark-parkpro/176`) foi mesclada em `master`. Ela precisa chegar a `release_candidate` antes da PR #190, senão o endpoint `wrong-location` dá 404 na RC.
- A localização do técnico fica de fora. Se algum dia entrar, exige permissão de localização, texto em pt-BR e build nativo nas lojas.
- No ERP, o status `wrong_location` entrou nas opções de status do `FieldVisit` (migração 0025 da branch da #176).

Relacionado: [[ParkPro - Notas técnicas]], [[CloudPark ERP - Notas técnicas]], [[Git - replicar PR mesclada em outra branch base]]

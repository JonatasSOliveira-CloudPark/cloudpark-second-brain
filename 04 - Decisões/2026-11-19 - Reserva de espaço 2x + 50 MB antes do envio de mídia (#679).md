# 2026-11-19 - Reserva de espaço 2x + 50 MB antes do envio de mídia (#679)

**Abrangência:** projeto (ParkPro, chat de ticket). **Status:** confirmado. Implementado na branch da #679 e mesclado na `test` pela PR #186. Notas do projeto em [[ParkPro - Notas técnicas]].

## Contexto
Enviar foto ou vídeo sem espaço livre no aparelho falhava no meio do fluxo: cópia para o cache, normalização da imagem e upload. O usuário via erro genérico, e a mensagem às vezes já tinha sido criada na conversa.

## Decisão
Antes de criar a mensagem, o app exige espaço livre de pelo menos **2 × tamanho do arquivo + 50 MB**. Se não houver, mostra o modal "Armazenamento cheio" e não envia nada.

## Justificativa
- 2× cobre o pior caso do fluxo atual: a cópia para o cache e a saída da normalização ocupam espaço ao mesmo tempo que o original.
- 50 MB é a folga para o sistema continuar funcionando durante o envio.
- A checagem roda antes de criar a mensagem, então a conversa não fica com envio pela metade.

## Consequências
- Um vídeo de 100 MB exige cerca de 250 MB livres. Um celular com menos espaço não consegue enviar, mesmo que o arquivo coubesse sem a cópia.
- Se o espaço livre não puder ser lido, a checagem não bloqueia o envio (commit `2093b76d`).
- Erro de disco que aparecer depois da checagem (leitura, download, cópia, base64 ou normalização) vira o mesmo erro de armazenamento cheio.
- Os números são uma estimativa, não medida no aparelho. Reavaliar se o usuário relatar bloqueio com espaço suficiente.

Relacionado: [[App mobile - fila de envio com reenvio automático]]

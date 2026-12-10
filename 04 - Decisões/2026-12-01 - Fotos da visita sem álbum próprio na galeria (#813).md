# 2026-12-01 — Fotos da visita sem álbum próprio na galeria (#813)

**Projeto:** ParkPro. **Atividade:** cloudpark-erp#813 (fotos da galeria na finalização da visita).
**Status:** confirmado (decisão do dono).

## Contexto
A issue 813 pede que as fotos tiradas pelo app também sejam salvas num álbum próprio (ex.: "ParkPro") na galeria do celular.

## Decisão
As fotos da câmera são salvas na galeria padrão do aparelho, com permissão só de escrita. Não há álbum próprio nesta entrega. O critério da issue fica como não atendido, com a justificativa registrada no PR #196 e no comentário de entrega da issue.

## Justificativa
- Criar o álbum exige permissão ampla: leitura de todas as imagens no Android 13 em diante e acesso total à biblioteca no iOS.
- Essas permissões pesam na revisão das lojas e na confiança do usuário.
- O ganho de agrupar em álbum é pequeno frente a esse custo.

## Consequências
- Se o critério for cobrado de novo, a alternativa é pedir a permissão ampla e aceitar o risco na loja. Ver [[expo-media-library - galeria, álbum e permissões]].
- O QA precisa ser avisado de que o critério do álbum não é cumprido, para não reprovar a atividade por ele.

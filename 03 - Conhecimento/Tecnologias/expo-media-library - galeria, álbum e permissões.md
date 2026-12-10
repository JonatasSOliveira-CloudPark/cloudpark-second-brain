# expo-media-library — galeria, álbum e permissões

Aprendizado da atividade cloudpark-erp#813 (fotos da visita), com base no código-fonte da `expo-media-library` 55.0.21.

**Status:** confirmado pela fonte da lib. O iOS com permissão só de escrita ainda não foi validado em aparelho.

## O que a lib exige
- **Salvar na galeria, iOS, permissão só de adição:** `saveToLibraryAsync` funciona. `createAssetAsync` grava a foto, mas depois tenta buscar o asset criado, e essa busca falha com acesso só de adição. A chamada é rejeitada mesmo com a foto gravada.
- **Álbum, iOS:** `getAlbumAsync`, `createAlbumAsync` e `addAssetsToAlbumAsync` exigem acesso total (`accessPrivileges == "all"`).
- **Álbum, Android 13 em diante:** `getAlbumAsync` exige permissão de leitura de mídia. Com a permissão bloqueada, a chamada lança erro.
- **Salvar, Android até a API 32:** `createAssetAsync` depende de `WRITE_EXTERNAL_STORAGE`. Na API 33 em diante, não pede permissão extra para gravar.

## Armadilha de teste
O mock de `saveToLibraryAsync` prova só a chamada. Ele não reproduz a falha de busca do asset com acesso só de adição. Esse caso só se confirma em aparelho iOS.

Ver a decisão relacionada: [[2026-12-01 - Fotos da visita sem álbum próprio na galeria (#813)]].

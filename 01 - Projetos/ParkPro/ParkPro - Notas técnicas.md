# ParkPro — Notas técnicas

Conhecimento do app `cloudpark/parkpro` (React Native/Expo) confirmado no código. As regras gerais do repo ficam no `CLAUDE.md` e no `AGENTS.md` dele; aqui entra só o que não está lá. Data da verificação: 2026-10-15.

## Chat de ticket (cliente)
- Arquivos: `src/presentation/pages/customer/support/Chat/` (hooks e stores) e `src/presentation/components/organism/Chat/`.
- **Está preso ao cliente em vários pontos:**
  - rotas `/v1/parkpro/...` fixas em `HttpTicketMessage.repository`, `HttpMedia.repository` e `HttpTicket.repository`;
  - `SenderType.CUSTOMER` fixo na mensagem otimista (`organism/Chat/index.tsx`) e na presença;
  - perfil do ParkPro em `useChatUser`;
  - status pelo tópico `user/:userId/tickets/status`;
  - "mensagem minha" comparando só o id (`CustomBubble`, `AudioPlayer` e o `user._id` do GiftedChat; ver [[react-native-gifted-chat - identidade do remetente]]).
- **Envio e reenvio (PR #151, ainda não mesclada em 2026-10-15):** a fila fica em `useTicketMessages`.
  - Só segura as mensagens seguintes a falha com `sendFailure.waitsForConnection` (conexão, timeout, 5xx, 408, 429).
  - O anexo recusado no aparelho lança `AttachmentRejectedError` e vira falha definitiva.
  - Timeout e erro de rede com o aparelho conectado usam o temporizador de 5 s, 20 s e 60 s.
  - Offline, o app espera o MQTT reconectar, a volta ao app, um push ou o NetInfo.
  - Envio e anexo usam `CHAT_SEND_GLOBAL_ERRORS`, que suprime o modal global também em 5xx.
  - Aprendizados: [[App mobile - fila de envio com reenvio automático]].
- O `TicketErrorFactory` troca a mensagem do 409 `ACTIVE_TICKET_EXISTS` por um texto fixo ("artigo nesse pátio"). Num fluxo novo, use a mensagem que o backend devolve.
- Vídeo que não reproduz (#723): conversão para H.264 720p em andamento no PR cloudpark-parkpro#161 (branch `cloudpark/cloudpark-erp/723-test`, base `test`). Confirmado no código do PR: o picker da galeria usa `videoExportPreset` H.264 720p (`chatMediaPicker.options.ts`) e a câmera grava com `videoCodec: "h264"`; a mensagem do commit diz que a exportação vale no iOS e o Android segue com o arquivo original. Decisão: [[2026-10-22 - Vídeo que não reproduz no chat (#723)]]; navegador: [[Vídeo HEVC em MOV - reprodução e download no navegador]].

## Bug conhecido: status do chat apagado por evento de SLA
- **Sintoma:** com o chat do cliente aberto, `status` e `status_label` do ticket ficam `undefined` no `ticket.store`. Isso aparece no chat e na `TicketInfo`, que usa o mesmo store, até recarregar.
- **Causa:** o ERP publica no `user/:userId/tickets/status` o evento `ticket_sla_states_updated`, que vem sem `status` (task `update_sla_states_task`, só para ticket não `ENDED`, quando o estado de SLA muda). O `useTicketStatus` não filtra `event_type` e aplica qualquer evento; o `TicketStatusEventDTO` só declara `ticket_closed` e `ticket_reopened`.
- **Impacto:** o envio de mensagens não é liberado indevidamente, porque o evento só chega para ticket aberto.
- **Correção:** aplicar só os eventos que trazem status: `ticket_closed`, `ticket_reopened` e `ticket_end_pause` (fim da pausa, que o cliente já aplicava corretamente). Ignorar `ticket_sla_states_updated`. Feita em 2026-10-15 na branch `cloudpark/cloudpark-erp/732` (`TicketStatusService` + `isTicketStatusEvent`, commit `240398c`), ainda sem PR.

## Vídeo no chat (erp#723, 2026-10-22)
- Decisão: [[2026-10-22 - Vídeo do chat em H.264 720p (erp#723)]].
- Código: `Chat/components/chatMediaPicker.constants.ts` (preset da galeria no iOS), `Chat/components/Actions.tsx` (aviso de falha) e `CameraOverlay/index.tsx` (H.264 e 720p só no modo vídeo).
- Estado: PR [#161](https://github.com/cloudpark/cloudpark-parkpro/pull/161) mergeada em `test` (2026-10-23). RC: PR [#169](https://github.com/cloudpark/cloudpark-parkpro/pull/169) para `release_candidate` aberta (2026-10-30), sem revisor. Teste em aparelho pendente. Causa ainda não confirmada (falta o `ffprobe` do #2330).
- Libs: [[expo-image-picker - preset de exportação de vídeo (iOS)]] e [[react-native-vision-camera - gravação em H.264 e formato 720p]].
- Mock de teste com JSX: [[Jest - jest.mock com JSX e NativeWind]].

## MQTT
- O ERP publica em `parkpro-{stage}/ticket/:ticketId/status` os eventos `ticket_closed`, `ticket_reopened`, `ticket_end_pause` e `ticket_sla_states_updated`. Quem consome esse tópico tem de filtrar por `event_type`.
- O app assina `ticket/:ticketId/queue/receive`, mas o ERP não publica nada nesse tópico (ele só existe no enum `WsTopics`).

## Navegação e push
- O `AppNavigator` monta um stack por persona dentro do mesmo `NavigationContainer`. O `OpenScreenNotificationHandler` só navega se o nome da tela estiver nas `routeNames` do stack atual. Por isso uma tela que o push abre precisa ter o mesmo nome (ex.: `"Chat"`) em todos os stacks que a usam.
- O `TicketChatNotificationHandler` chama `notifications/read` (rota do cliente) quando o chat está aberto em primeiro plano. Na branch da #732, a sessão do técnico só limpa a notificação local.
- **React Navigation 7:** `navigate(nome)` para uma tela que já está mais atrás no stack **empilha uma nova** (só volta com `pop: true`). Para voltar a uma tela existente, use `popTo(nome)`. Com a home do técnico (#732) na base do stack, `popToTop` passou a levar à home, e os retornos para a lista de visitas viraram `popTo("VisitList")`.

## HTTP e sessão
- Um único `axiosClient`. O token vem de `getActiveSession()`, com prioridade suporte > técnico > operador.
- **Rota de outra persona com o token errado abre o diálogo global de erro** (`globalError.interceptor`) e não falha em silêncio. Toda chamada precisa respeitar a persona ativa.
- O MQTT (`src/infra/mqtt/client.ts`) conecta sem credencial por persona. O técnico usa os mesmos tópicos de ticket.
- **Renovação do técnico precisa aceitar o `refresh_token` novo.** O ERP devolve `access_token` e `refresh_token` no refresh. O ramo do técnico em `AuthInterceptor.ts` faz `setTokens({...session.tokens, ...result.value})`, como o do operador. Se ele só copiar o `access_token`, o técnico perde o `technician_id` e o chat trava (bloqueante do rkoball na PR #156, 2026-10-20). O ramo de suporte ainda copia só o `access_token`: não verificado se o ERP rotaciona o refresh do suporte.

## Registro de dispositivo e logout (verificado em 2026-10-14, #739)
- **Logout não desvincula o aparelho no servidor.** Os hooks `supportSessionPersistence` e `fieldTechSessionPersistence` chamam `DELETE /devices/<id>/` depois que o `logout()` do store zerou os tokens → requisição sem `Authorization`, recusada; o `finally` limpa o local mesmo assim. No operador/dashboard (`sessionPersistence` + `Device.service`), o `deleteDevice` nem chama o servidor.
- O registro roda ao montar o stack do modo (`SupportStack.tsx`); falha só vira `Logger.warn`.
- Versões: metadados do dispositivo só a partir da **2.1.1** (01/10/2026). Na 2.1.0, o registro pulava o POST se o token fosse igual ao último salvo (`LAST_FCM_KEY`).
- O `deleteDevice` apaga também o `device_uuid` salvo, gerando UUID novo a cada login. A decisão é mantê-lo estável; ver [[2026-10-14 - Alarme de plantão e auditoria de acesso (#739)]].
- **Efeito visível:** a rota `/support/devices/<id>/` não está em `AUTH_ENDPOINT_PATTERNS`, então o 401 do `DELETE` sem token abre o diálogo "Sessão expirada / Entrar novamente" depois de **todo** logout do plantão.
- **O técnico já desvinculava no botão "Sair da conta":** `VisitList` chama `deleteDevice` antes do `logout()`. Os outros caminhos de logout do técnico não fazem isso.
- Na branch da 732 (2026-10-21), o logout da `Home` usa `useSessionLogout(fieldTechSessionLogout)`, como a `VisitList` da `test`. A branch mãe ainda tem o hook antigo (`deviceId` e `deleteDevice`) até o #739 chegar à `stable`.
- **Os hooks de persistência também rodam no boot sem sessão,** porque o bootstrap chama `logout()`. O operador perdia o `parkpro.device_uuid` a cada abertura do app.
- O `listenTokenRefresh` do plantão não devolve unsubscribe. Cada login acumula um listener, e depois do logout ele faz POST sem auth.
- O técnico (`FieldTechStack`) ignora o resultado do registro.
- `suppressGlobalError` (`true` ou uma lista de status) no config do axios evita o diálogo global. As rotas `.../auth/logout/` novas já casam com `AUTH_ENDPOINT_PATTERNS`, que suprime 401, 403 e 404.
- O `SecureStorageService` lê a chave `mypark.*` antiga quando a `parkpro.*` não existe.
- O `id` do `/support/devices/` só existia para o `DELETE`.
- `GET /support/devices/` devolve uma lista sem paginação, com `fcm_token` e `device_uuid`.
- Contrato novo do ERP (logout por modo, reatribuição de token): [[739 - Alarme de plantão em celular compartilhado]].

## Registro e logout após a PR #155 (estado em 2026-10-20)
- O logout espera só o POST de registro em andamento (`stopAndDrain`). Se o registro estiver na permissão de notificação ou no token FCM, o drain resolve na hora, e nenhum POST sai depois do stop (`ensureSameEpoch`). A espera antiga consumia o orçamento de 5 s sem proteger nada.
- O serviço avisa o início do POST pelo callback `onPostStarted`. Não há timers nem sleeps nisso.
- O aparelho só fica "ativo" quando o token FCM atual é o salvo e está na lista do servidor.
- Falha inesperada vira motivo `unexpected`, retentado em 5, 15 e 30 s. `push_unavailable` fica só para falha de token ou de permissão.
- Cancelamento (`AbortError` ou `CanceledError`) vira `cancelled`: não retenta e não mostra alerta.
- O alerta de falha de registro é adiado nas telas de plantão e volta ao sair. Alerta que o usuário dispensou não volta.
- O operador não mostra alerta de falha de registro (decisão do PO); só registra no log.
- No logout, com aparelho registrado e sem refresh válido, o resultado é erro com o toast "será liberado no próximo login". Sem aparelho registrado, o logout é sucesso.
- O app não chama mais `DELETE /devices/<id>/`. A rota continua no ERP para apps antigos (`TODO(cloudpark-erp#739)`).
- Deduplicação do registro do operador: reaproveita a tentativa em andamento só com o mesmo `signal`. Chamada com outro `signal` faz um POST novo, que o abort alcança.
- PR #155 aprovada pelo rkoball e mesclada em `test` em 2026-10-20. Pendente: validar no aparelho (roteiro de 11 cenários) depois do deploy do ERP #766.

## Versão mínima e atualização forçada (verificado em 2026-10-14)
- **App:**
  - O `globalError.interceptor` lê os headers de versão mínima (`MINIMUM_APP_VERSION_HEADERS`) e também trata o status 426 e os códigos `APP_UPDATE_REQUIRED` e afins. Isso abre um diálogo bloqueante "Atualizar aplicativo".
  - O header só é lido em respostas de sucesso.
  - Nenhum teste cobre esse caminho do header até 2026-10-14.
- **O ERP não envia nenhum header de versão mínima** (verificado na branch 739).
- **Por versão:**

  | Versão | Interceptor de erro global | Headers lidos | `AppVersionGuard` |
  |---|---|---|---|
  | 2.0.0 (15/07/2026) | não | — | não |
  | 2.1.0 (20/07/2026) | sim | `x-min-app-version`, `x-minimum-app-version`, `x-mypark-min-app-version` (sem `x-parkpro-*`) | sim |
  | 2.1.1 (01/10/2026) | sim | inclui `x-parkpro-min-app-version` | sim, e corrige o crash no iOS (fca90ea) |

- O `AppVersionGuard` bloqueia sempre que a loja tem versão mais nova (pela API de atualização da loja). Funciona no Android desde a 2.1.0 e no iOS só a partir da 2.1.1.

## Release 2.2.0 (RC → stable, 2026-10-23)
- PR de promoção: [#164](https://github.com/cloudpark/cloudpark-parkpro/pull/164), `release_candidate` → `stable`, com merge commit. Assignee só o dev, sem reviewer (regra para PR de RC).
- Escopo contra a `stable`: 187 commits, 292 arquivos (+20845 / −3755). Atividades: #739 (90 commits), #686 (20), #732 (18), #506 (2).
- **Dependência:** o ERP de #732 e #739 precisa estar publicado antes do app nas lojas.
- A RC já lê `/v1/parkpro/` no interceptor de erro global (`AUTH_ENDPOINT_PATTERNS`), então a pendência da #506 não se repete nesta promoção.
- Notas enviadas às lojas: chat (reenvio automático e ressincronização), acesso técnico (tela inicial, suporte pelo chat, notificações, pátios por empresa) e plantão (status do alarme na tela inicial, aviso de aparelho não registrado).
- Ficaram fora das notas: melhorias no registro do aparelho, logout, renovação de sessão e avisos repetidos no chat.
- Ver o formato das notas em [[Notas de atualização para lojas]].

## Testes (Jest)
- **Importar o `axios` em tempo de execução pode derrubar a suíte** com `TypeError: Cannot cancel a stream that already has a reader`. O erro vem do adapter `fetch` do axios rodando sobre o `expo/virtual/streams`, e aconteceu em 2026-10-15 num teste de util que importava o `normalizeGlobalHttpError`.
  - Contorno: um helper que só precisa de tipo do axios fica em módulo próprio, com `import type` (ex.: `src/infra/http/isTimeoutError.ts`).
  - Alternativa: usar `jest.mock("@/infra/http/client")`, como fazem os testes de repositório.
- **Checar se um teste de regressão falha sem a correção, sem perder o trabalho:** reverter só os arquivos de produção para o commit anterior (`git show <pai>:<arquivo> > <arquivo>`), manter os testes novos, rodar a suíte e restaurar com `git checkout HEAD -- <arquivos>`. Se o teste importa um export que o código antigo não tem, a falha não prova o comportamento; é preciso um teste de comportamento.
- Teste que dá timeout de 5 s com o código antigo pode estar esperando uma promessa que nunca resolve, e não falhando numa asserção. Ver o motivo antes de concluir.
- **Mock de módulo incompleto quebra o teste antes da asserção.** Se o `jest.mock` não expõe uma função que o código chama, o erro aparece como `X is not a function`, e o teste falha mesmo com o código certo. Ao adicionar uma chamada nova a um módulo mockado, atualizar o mock dos testes que importam esse módulo. Caso: `clearRenewal` em `logoutInBackground.test.tsx` (2026-10-20, PR #157). Outro caso: `getTokenAccount` em `fieldTechRefresh.test.ts`, que o `AuthInterceptor` passou a chamar (2026-10-21).
- Em 2026-10-20 o `pnpm typecheck` da `test` tinha erros em 6 arquivos de teste e um tipo em `react-native-gifted-chat` (ver a nota da lib). Não são de código de produção. Ficaram para outra atividade.

## Visualizador de imagem do chat (#774, 2026-10-26)
- Arquivos: `src/presentation/components/organism/Chat/components/ImageViewer.tsx` (gestos, carregamento e erro), `CustomMessageImage.tsx` (miniatura) e `utils/imageZoom.utils.ts` (limites e cálculos puros).
- O `Modal` é o nativo do React Native. O `GestureHandlerRootView` precisa ficar dentro dele.
- `Gesture.Pan().maxPointers(1)`: a pinça fica com dois dedos e o arraste com um, para não brigarem.
- No iOS, o `Modal` mantém o conteúdo na tela durante o fade de saída (`_shouldShowModal` usa `isRendered`). Um reset no fechamento faz a imagem voltar ao centro durante a animação. O reset deve acontecer só ao abrir (`if (!visible) return;`).
- Mensagem sem `image`: o toque fica desabilitado.
- A miniatura e o visualizador usam a mesma URL do anexo. Não há campo de thumbnail. Se a URL for uma versão reduzida, o zoom fica borrado. Não confirmado.
- Decisão: [[2026-10-26 - Visualizador de imagem do chat com gestos manuais (#774)]].

## Versão mínima e atualização em desenvolvimento (2026-10-28)
- `EXPO_PUBLIC_STAGE` define o adaptador de atualização: `dev` usa o mock, o resto consulta a loja. O mesmo valor define o tópico MQTT (`parkpro-${stage}`), então não serve para pular a verificação.
- Para pular a verificação só em desenvolvimento, use `EXPO_PUBLIC_SKIP_APP_VERSION_CHECK=true` no `.env` local, com `__DEV__` verdadeiro. Ver [[2026-10-28 - Flag para pular verificação de versão só em desenvolvimento]].
- Um build instalado (QA ou release) tem o JavaScript embutido e não lê o `.env` do computador. Para mudanças de variável valerem no aparelho, é preciso gerar um build novo.
- Com `pnpm start`, o Expo grava as variáveis `EXPO_PUBLIC_*` no bundle. Depois de mudar o `.env`, rode `pnpm start -c`.
- Vários worktrees do mesmo repo podem ter servidores Metro na porta 8081. Confira qual pasta está servindo antes de depurar.

## Ambiente de desenvolvimento: banner, ONLINE e LogBox (#679, 2026-11-23)
- `EXPO_PUBLIC_SHOW_ENVIRONMENT_INDICATOR=false` esconde o banner "AMBIENTE DE TESTES". Fora de prod, o padrão é mostrar.
- `EXPO_PUBLIC_HIDE_LOGBOX=true` chama `LogBox.ignoreAllLogs(true)`, só com `__DEV__`. Não afeta builds de QA ou produção.
- `EXPO_PUBLIC_SHOW_OFFLINE_TOGGLE=false` esconde a tag ONLINE/OFFLINE.
- As três ficam no `.env` local (git-ignored). Para valer, rode `pnpm start -c`. Úteis para capturas de tela de guia.

## Testes: limite de memória e mock do reanimated (2026-10-28)
- Sem limite de workers, o jest sobe até um processo por núcleo. Numa máquina de 7 GB, isso estourou a memória e travou o computador.
- Para rodar com segurança localmente: `systemd-run --user --scope -q -p MemoryMax=4G -p MemorySwapMax=0 env NODE_OPTIONS=--max-old-space-size=1024 pnpm exec jest -w 3 <caminhos>`.
- Mock de `useSharedValue` que devolve um objeto novo a cada render faz qualquer efeito com esse valor nas deps rodar a cada render, e um reset feito nesse efeito apaga o estado logo depois de ser definido. Use um valor estável dentro da factory do mock (ex.: `useState` dentro dela).

## Upload de foto da visita (v2) e erro 403 (verificado em 2026-10-26)
- A foto do técnico vai para `POST /v2/parkpro/field/visits/{id}/photos/` (`HttpFieldVisit.repository.ts`, `uploadPhoto`). Os demais endpoints de visita usam `/v1/parkpro/field/visits/` (`BASE_PATH`). O caminho v2 está escrito direto no método.
- `uploadPhoto` não passa `suppressGlobalError`. Por isso, qualquer 403 abre o diálogo global "Acesso negado" (`globalError.interceptor`), além do toast da própria tela.
- O diálogo usa a mensagem do backend só quando o corpo tem `error` (string, com `code` no topo) ou `error: {code, message}` (`apiErrorPayload.utils.ts`). Sem isso, aparece o texto padrão de `Forbidden`.
- O toast de `PhotoDescription` usa `getPhotoUploadErrorMessage`. Sem `code` nem `error` no corpo, mostra "Erro ao enviar foto" com a mensagem técnica do Axios ("Request failed with status code 403").
- Os 403 que a view de foto do ERP devolve sempre trazem `error` e `code: "FORBIDDEN"` (`fieldcontrol/views.py`). Logo, um 403 com o texto genérico não veio dessa view. Ver [[Erro HTTP com mensagem genérica - origem fora da view]].
- Pendente: o 403 do upload da visita 53 em 2026-10-26, às 16:23, teve esse formato. A suspeita é o WAF do edge (`CrossSiteScripting_BODY` em Block). Não confirmada: depende do log do WAF com `terminatingRuleId`. Ver [[CloudPark ERP - Notas técnicas]], seção "Edge público, middleware e WAF".

## Questionário de conclusão (#166, mesclado em 2026-11-03/04)
- A conclusão usa a rota v2 do ERP (`conclude/v2/`). A v1 segue só com a descrição, para o app antigo. Ver [[2026-11-04 - Questionário de conclusão - rota v2 e convivência com o app antigo]].
- Se o questionário não carrega, a tela mostra "Tentar novamente" e não conclui: não há fallback offline nesta entrega. Ver [[2026-11-04 - Questionário indisponível sem fallback offline (#166)]].
- Rascunho local (AsyncStorage): salva enquanto o técnico preenche, restaura com o aviso "Respostas recuperadas" e é apagado ao concluir, ao sair da conta e quando a visita sai de andamento.
- Mudança de versão do questionário na mesma visita: mantém as respostas cujo id existe na nova versão e com o tipo certo; o aviso lista as descartadas pelo texto da pergunta. Rascunhos antigos sem o texto guardado mostram "pergunta removida".
- Assinatura: o canvas precisa da 5.1.1 da biblioteca. Ver [[react-native-signature-canvas - canvas 0x0 na 5.0.2]].

## Ambiente local (worktree e node_modules)
- O `node_modules` de um worktree pode ser um symlink para o checkout principal. Nesse caso, `pnpm install` ou `pnpm add` no worktree altera a árvore compartilhada, e o pnpm pode recusar com `ERR_PNPM_UNEXPECTED_VIRTUAL_STORE`. Para checar só o lockfile, usar `pnpm install --lockfile-only --frozen-lockfile`.
- Confirmado em 2026-11-26: depois de trocar para uma branch que adiciona dependência nativa (`expo-clipboard`, #172), o APK instalado no celular dá "Cannot find native module 'ExpoClipboard'". Solução: `pnpm exec expo run:android`, que recompila e reinstala. Trocar só o código e recarregar o Metro não basta.
- Pendente (2026-11-26): depois desse rebuild, o app mostrou "TypeError: Cannot read property 'EventEmitter' of undefined" em `expo-modules-core` (`globalThis.expo` vazio). O `expo prebuild --clean` não resolveu, e as versões de `expo-modules-core` batem. Causa não confirmada. Pendente: comparar com um build da `test` antes de mexer no código.
- Confirmado em 2026-11-26: a `stable` tem 2 erros de TypeScript em `src/presentation/pages/field-tech/VisitDetails/components/VisitInfoCard.test.tsx` (arquivo de teste, já existentes). Não são da #966. Pendente: corrigir em commit separado.

## Build iOS: EAS e CircleCI (verificado em 2026-11-09)
- O CircleCI escolhe o perfil pela branch: `test` usa o perfil `test`, `stable` usa `production` e `release_candidate` usa `release_candidate` (`.circleci/config.yml`, bloco "Build & Submit"). O comando é `eas-cli@20.4.0 build --non-interactive --auto-submit-with-profile <perfil>`.
- Todos os perfis iOS usam `credentialsSource: remote`: certificado e provisioning profile ficam no Expo, não no computador.
- Erro visto em 2026-11-09 (perfil `test`): "Provisioning Profile has expired", seguido de "No certificate exists with serial number ...". O EAS tentou regerar o profile com um certificado de distribuição que não aparece mais na conta Apple. Causa: **hipótese**, não confirmada. Pendente: recriar o certificado e o profile com `eas credentials -p ios`.
- `eas credentials` pede login de uma conta Expo. Esse login precisa ser de quem é dono do projeto. O `EXPO_TOKEN` do CircleCI também precisa pertencer à mesma organização Expo.

## Reforço de plantão (#616, 2026-11-10)
- Canal `oncall_reinforcement_v1` e sons próprios (`oncall_reinforcement_android.mp3` e `oncall_reinforcement_ios.caf`). Build nativo novo para os sons.
- Com o app aberto, o push chega por `onMessage` (`NotificationBootstrap`) e o handler exibe a notificação com som. Com o app em segundo plano ou fechado, o FCM exibe o bloco de notificação sem passar pelo JS.
- Para não tirar o foco do alarme de outro chamado, o reforço não navega quando a rota atual é `OnCallAlarm`, `AcceptCall`, `CallSuccess` ou `AlreadyTaken`.
- Na parada, o app cancela o reforço exibido pelo próprio app (`cancelNotification(id)`) e o exibido pelo sistema com `cancelNotification("0", tag)`. Ver [[FCM + sessão em app mobile - logout e aparelho compartilhado]].
- **iOS:** não há `foregroundPresentationOptions` configurado; com o app aberto, o reforço pode não tocar. Pendente de teste no aparelho.
- Diagnóstico de bandeja no Android: `adb shell dumpsys notification --noredact | grep -i "Reforço de plantão"`. Filtrar pelo id ou tag (`oncall-reinf`) não encontra o lembrete no `dumpsys`; filtrar pelo título encontra.

## Relacionados
- [[732 - Falar com Suporte (técnico)]]
- [[739 - Alarme de plantão em celular compartilhado]]
- [[CloudPark ERP - Notas técnicas]]
- [[Erro HTTP com mensagem genérica - origem fora da view]]
- [[2026-11-09 - Mapa e cópia do endereço com mensagem fixa (#172)]]

## Aceite de plantão (#881)
- Arquivos: `src/presentation/pages/support-attendant/OnCall/` (`OnCallAlarmScreen` e `AcceptCallScreen`) e `src/domain/services/OnCall.service.ts`.
- A mensagem vem de `getAcceptMessage` (GET `/v1/parkpro/support/on-call/accept-message/`, timeout 4 s, sem modal global). Falha vira campo vazio e aviso.
- `respond` aceita como sucesso a resposta terminal (`already_taken`, `already_responded`, `notification_not_found`, `ticket_not_found`) e trata 400 com `detail` como erro do backend.
- A volta do aceite é tratada no foco da tela de alarme; ver [[React Navigation - voltar de tela com estado de fluxo preso]].
- Decisão: [[2026-11-11 - Mensagem automática do aceite configurada no ERP (#881)]].

## Fotos da visita (#813)
**Status:** confirmado no código revisado. Ainda sem aprovação do QA.
- Fila de fotos por técnico, guardada no aparelho, com caminho relativo à pasta de fotos. O `Idempotency-Key` do envio é o id local da foto, então o reenvio não duplica no ERP.
- Falha temporária (rede, 5xx, 408, 429) volta a pendente com backoff de até 5 min e retoma ao voltar a rede ou ao abrir a visita. Os 4xx (exceto 401 e 404 de sessão) são falha permanente.
- Concluir espera as fotos subirem, com o botão "Aguardar" e teto de 10 min. Cancelar, Pedir retorno e Sair da conta ficam bloqueados enquanto houver foto não enviada.
- Fotos da câmera vão para a galeria padrão, sem álbum próprio: [[2026-12-01 - Fotos da visita sem álbum próprio na galeria (#813)]]. Detalhes da permissão: [[expo-media-library - galeria, álbum e permissões]].
- Depende do ERP (cloudpark-erp#998, mergeado em 01/12): GET da lista de fotos e envio com envelope `{success, data}`.

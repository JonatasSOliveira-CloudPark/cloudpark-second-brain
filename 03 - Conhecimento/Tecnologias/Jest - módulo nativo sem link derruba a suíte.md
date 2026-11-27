# Jest — módulo nativo sem link derruba a suíte

**Abrangência:** tecnologia (React Native + Jest). **Status:** confirmado (2026-11-17, suíte da tela de visita do técnico).

## Sintoma
A suíte de uma tela não roda. O erro é `Invariant Violation: __fbBatchedBridgeConfig is not set, cannot invoke native modules`, com o stack apontando para o import de um módulo nativo.

## Causa
A tela importa, direta ou por um componente filho, um módulo que depende de código nativo (ex.: `expo-clipboard`, `react-native-keyboard-controller`). O teste não o mocka, e o Jest tenta carregar o módulo nativo. A falha acontece mesmo que o teste nunca use esse módulo.

## O que funcionou
- `jest.mock("<módulo>", () => ({ ... }))` no próprio arquivo de teste, com um stub mínimo do export usado.
- Para `react-native-keyboard-controller`, o stub de `KeyboardAwareScrollView` repassa as props para um `ScrollView` do react-native. O padrão já existe em `TicketEvaluation/index.test.tsx`.

## Armadilhas
- Um teste que já falhava na base (ex.: `test`) com esse erro não é causado pela mudança. Confirmar isso rodando a suíte na base em um worktree temporário.
- O mock precisa estar no arquivo da tela (`index.test.tsx`), não só no teste do componente filho. Cada suíte carrega os próprios módulos.

Relacionado: [[Jest - jest.mock com JSX e NativeWind]], [[Testes - provar que o teste reproduz o bug]]

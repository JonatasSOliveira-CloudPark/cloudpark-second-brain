# React Native — campo de texto em modal atrás do teclado

**Abrangência:** tecnologia (React Native, ParkPro). **Status:** confirmado no aparelho (2026-11-17, modal de local incorreto).

## Sintoma
Num modal do react-native-paper (`Portal` + `Modal`), o campo de observação fica atrás do teclado. O técnico digita sem ver o texto.

## Causa
O conteúdo do modal está num `ScrollView` comum. Ele não sobe quando o teclado abre, e o campo, que fica embaixo, é coberto.

## Solução que funcionou
- Trocar o `ScrollView` do conteúdo por `KeyboardAwareScrollView`, de `react-native-keyboard-controller`, com `keyboardShouldPersistTaps="handled"` e `bottomOffset`.
- O `bottomOffset` usado foi 140, o mesmo do modal de avaliação do ticket (`src/presentation/modals/TicketEvaluation/index.tsx`).
- O `KeyboardProvider` já está no `App.tsx`, então não há setup extra.

## Armadilhas
- `FormModal` usa outro padrão (listeners de `keyboardWillShow`/`keyboardDidShow` e `paddingBottom`). Os dois coexistem no app. Para modal novo, o padrão do `KeyboardAwareScrollView` é o que já foi validado no aparelho.
- O Jest não reproduz o teclado. A correção só pode ser confirmada no aparelho. Ver [[Jest - módulo nativo sem link derruba a suíte]] para o mock do módulo nos testes.

Relacionado: [[ParkPro - Notas técnicas]], [[Android - capturar telas e navegar com adb]]

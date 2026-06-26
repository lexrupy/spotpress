# hide_overlay() chamado dentro de capture_screenshot()

- **Arquivo**: `spotpress/spotlight.py:396`
- **Severidade**: 🔴 Crítica

## Descrição
`capture_screenshot()` chama `self.hide_overlay()` que define `overlay_hidden = True` e `self.hide()`.
Isso é chamado de dentro de `show_overlay()` que tem o lock `_showing_overlay`.
O `showFullScreen()` no final de `capture_screenshot` tenta reexibir, mas o estado
`overlay_hidden=True` permanece incorreto.

## Possível correção
Separar a lógica de esconder para captura da lógica de esconder do usuário.
Usar uma flag `_hidden_for_capture` em vez de modificar `overlay_hidden`.

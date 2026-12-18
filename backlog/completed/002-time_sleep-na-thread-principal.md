# time.sleep(0.5) na thread principal do Qt

- **Arquivo**: `spotpress/spotlight.py` (`capture_screenshot`)
- **Severidade**: 🔴 Crítica

## Descrição
`time.sleep(0.5)` dentro de `capture_screenshot()` bloqueava a event loop do Qt
por 500ms. A UI congelava durante a captura.

## Resolução
A espera passou para um `QTimer` de disparo único. O overlay fica escondido,
o lock continua segurado, e só o callback faz `grabWindow` e mostra a janela
de novo. `apply_mode_change()` deixou de capturar uma segunda vez antes de
`show_overlay()`.

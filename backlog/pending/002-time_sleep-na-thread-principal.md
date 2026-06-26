# time.sleep(0.5) na thread principal do Qt

- **Arquivo**: `spotpress/spotlight.py:399`
- **Severidade**: 🔴 Crítica

## Descrição
`time.sleep(0.5)` dentro de `capture_screenshot()` bloqueia a event loop do Qt
por 500ms. A UI congela completamente durante a captura, causando experiência
ruim para o usuário.

## Possível correção
Substituir por `QTimer` + async, ou usar `QApplication.processEvents()` em loop
com polling curto em vez de sleep. Ou capturar em background thread.

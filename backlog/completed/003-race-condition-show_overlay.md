# Race condition em show_overlay()

- **Arquivo**: `spotpress/spotlight.py:207-215`
- **Severidade**: 🔴 Crítica

## Descrição
A flag `_showing_overlay` tenta prevenir reentrância, mas entre a checagem
(linha 208) e a atribuição (linha 215) não há mutex/lock. Se duas threads
chamarem `show_overlay()` simultaneamente, ambas podem passar da verificação
e executar o bloco crítico.

## Possível correção
Usar `threading.Lock` ou `QMutex` para proteger o bloco, ou usar a própria flag
com `compare-and-swap`.

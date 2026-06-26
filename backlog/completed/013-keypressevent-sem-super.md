# keyPressEvent sem chamar super()

- **Arquivos**:
  - `spotpress/spotlight.py:793`
  - `spotpress/ui/preferences_window.py:390`
- **Severidade**: 🟡 Média

## Descrição
Os métodos `keyPressEvent` não chamam `super().keyPressEvent(event)`.
Isso impede a propagação de eventos de tecla para widgets pai, podendo
quebrar atalhos padrão do Qt como Tab, Enter, e navegação por foco.

## Possível correção
Chamar `super().keyPressEvent(event)` no final do método (após processar
os atalhos customizados).

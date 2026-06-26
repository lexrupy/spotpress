# load_defaults() não seta todos os campos

- **Arquivo**: `spotpress/ui/preferences_tab.py:430-449`
- **Severidade**: 🟢 Leve

## Descrição
`load_defaults()` não seta `spotlight_bg_blur` nem `magnify_bg_blur`.
Os spinboxes ficam no valor mínimo (1), enquanto os defaults implícitos
da load_config usam fallback 5. Há inconsistência entre reset e
carregamento normal.

## Possível correção
Adicionar `self.spotlight_bg_blur.setValue(5)` e
`self.magnify_bg_blur.setValue(5)` em `load_defaults()`.

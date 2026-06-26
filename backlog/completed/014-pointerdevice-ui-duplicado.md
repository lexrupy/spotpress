# Atribuição duplicada de ui em emit_key_chord

- **Arquivo**: `spotpress/hw/lnx/pointerdevice.py:219-220`
- **Severidade**: 🟢 Leve

## Descrição
```python
def emit_key_chord(self, keys):
    ui = self._ctx.ui
    ui = self._ctx.ui  # ← duplicado, código morto
```
A linha 220 é redundante. Não causa erro, mas indica um acidente de
digitação ou refatoração incompleta.

## Possível correção
Remover a linha duplicada.

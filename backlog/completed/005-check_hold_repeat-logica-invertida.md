# check_hold_repeat() com lógica invertida

- **Arquivo**: `spotpress/hw/lnx/baseusorangedotai.py:198-207`
- **Severidade**: 🔴 Crítica

## Descrição
```python
timer = now - hold_time
if hold_start and timer < self.LONG_PRESS_INTERVAL:
```
O repeat só inicia se `timer < 0.6s` (LONG_PRESS_INTERVAL). Se o usuário
segurar o botão MOUSE continuamente por mais de 0.6s, a condição falha e
o repeat nunca começa. O repeat deveria iniciar QUANDO timer >= threshold,
não o contrário.

## Possível correção
Inverter a condição para `timer >= self.LONG_PRESS_INTERVAL`, ou repensar
a lógica de hold/repeat.

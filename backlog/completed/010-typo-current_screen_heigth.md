# Typo no atributo _current_screen_heigth

- **Arquivo**: `spotpress/appcontext.py:38`
- **Severidade**: 🟡 Média

## Descrição
```python
self._current_screen_heigth = 600  # 'heigth' ao invés de 'height'
```
O property é `current_screen_height` (grafia correta). O nome interno
inconsistente não quebra funcionalidade, mas dificulta manutenção e
pode causar confusão.

## Possível correção
Renomear para `self._current_screen_height`.

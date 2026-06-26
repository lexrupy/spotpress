# _mouse_down_time = 0 causa lógica quebrada em eventos REL

- **Arquivo**: `spotpress/hw/lnx/nordicasacompositedevice.py:171`
- **Severidade**: 🟡 Média

## Descrição
```python
self._last_mouse_movement = 0
self._mouse_down_time = 0

# Em handle_event para EV_REL:
if self._last_mouse_movement - self._mouse_down_time > 1.5:
```
Se o mouse nunca foi pressionado (BTN_LEFT), `_mouse_down_time` permanece 0.
Após ~1.5s de execução, `_last_mouse_movement` será > 1.5, fazendo
`time.time() - 0 > 1.5` ser sempre True. Isso faz com que qualquer movimento
de mouse dispare `MOUSE_MOVE` mesmo sem o botão estar pressionado.

## Possível correção
Inicializar `_mouse_down_time` como `None` e verificar se é None antes
de fazer a subtração.

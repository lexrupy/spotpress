# GenericVRBox chama método inexistente next_color()

- **Arquivo**: `spotpress/hw/lnx/genericvrbox.py:174,177`
- **Severidade**: 🔴 Crítica

## Descrição
`do_action()` nos cases `"G1"`, `"G1++"`, `"G2"`, `"G2++"` chamam
`ow.next_color()` quando o modo é LASER. Esse método não existe em
`SpotlightOverlayWindow`. Os métodos reais são:
`next_laser_color(step)`, `next_pen_color(step)`, `next_overlay_color(dir)`.

Isso causa `AttributeError` em runtime quando um botão G1/G2 é pressionado
no modo LASER.

## Possível correção
Substituir `ow.next_color()` por `ow.next_laser_color(1)` (ou similar).

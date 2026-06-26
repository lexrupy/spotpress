# VirtualPointer.is_known_device() retorna True para qualquer path

- **Arquivo**: `spotpress/hw/lnx/virtualdevice.py:36-37`
- **Severidade**: 🔴 Crítica

## Descrição
`VirtualPointer.is_known_device()` retorna `True` incondicionalmente.
Embora VirtualPointer não esteja em `DEVICE_CLASSES` (evitando falsificação
no scan inicial), o método é publicamente acessível. Qualquer código que
chame `VirtualPointer.is_known_device(path)` receberá True, podendo causar
comportamentos inesperados se usado em outros contextos.

Além disso, `add_known_path` e `remove_known_path` também retornam `True`
sempre, mascarando possíveis problemas de rastreamento de paths.

## Possível correção
Limitar `is_known_device` para só retornar True quando `device_info == "virtual"`,
ou remover o override completamente.

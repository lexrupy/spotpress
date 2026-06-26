# del _monitored_devices[VirtualPointer] sem lock

- **Arquivo**: `spotpress/hw/lnx/devices.py:109-111`
- **Severidade**: 🟢 Leve

## Descrição
```python
if len(self._monitored_devices) > 1:
    if VirtualPointer in self._monitored_devices:
        del self._monitored_devices[VirtualPointer]
```
O dicionário `_monitored_devices` é modificado sem lock. Embora não haja
iteração ativa no momento, outros métodos acessam o dict concorrentemente
(sinal `_notify_callbacks` para a UI thread). Race condition potencial.

## Possível correção
Envolver o acesso com o `_switch_lock` existente ou criar um lock específico
para o dicionário.

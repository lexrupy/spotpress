# Threading.Timers sem daemon=True

- **Arquivos**:
  - `spotpress/hw/lnx/baseusorangedotai.py`
  - `spotpress/hw/lnx/nordicasasmartcontrol.py`
  - `spotpress/hw/lnx/nordicasacompositedevice.py`
- **Severidade**: 🟢 Baixa

## Descrição
Vários `threading.Timer(...)` eram criados sem `daemon=True`. No Baseus, o
timer de pressão longa e o de repetição também não eram cancelados no `stop()`.

## Resolução
Todos os timers de controle passam a ser daemon. O `stop()` do Baseus cancela
o timer de pressão longa e o de repetição, além dos cliques pendentes.

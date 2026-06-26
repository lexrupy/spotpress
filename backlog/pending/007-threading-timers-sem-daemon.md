# Threading.Timers sem daemon=True

- **Arquivos**:
  - `spotpress/hw/lnx/baseusorangedotai.py:116`
  - `spotpress/hw/lnx/nordicasasmartcontrol.py:120`
- **Severidade**: 🟢 Baixa

## Descrição
Vários `threading.Timer(...)` são criados sem `daemon=True`. Se o programa
tentar encerrar com timers pendentes ativos, essas threads impedem a saída
do processo porque não são daemon. Alguns timers são cancelados em `stop()`.

Impacto real mínimo: no máximo um pequeno delay (~1s) ao fechar o app.
Alguns timers cancelados em `stop()`, outros podem vazar, mas sem
consequências graves.

## Possível correção
Adicionar `daemon=True` em todos os `threading.Timer()` ou garantir que todos
os timers sejam cancelados no `stop()` de cada device.

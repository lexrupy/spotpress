# atexit.register comentado para limpeza do socket IPC

- **Arquivo**: `spotpress/ipc.py:6`
- **Severidade**: 🟡 Média

## Descrição
```python
# atexit.register(lambda: QLocalServer.removeServer(SOCKET_NAME))
```
A limpeza do socket Unix foi comentada. Se o programa crashar, o socket
`/tmp/spotpress_socket_<user>` não é removido, impedindo que uma nova
instância seja iniciada até remoção manual.

## Possível correção
Descomentar e garantir que funcione corretamente, ou usar um bloco
`try/finally` no main.

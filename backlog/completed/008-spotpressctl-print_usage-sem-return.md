# spotpressctl.py sem return após print_usage()

- **Arquivo**: `spotpress/spotpressctl.py:71`
- **Severidade**: 🟡 Média

## Descrição
```python
if not is_valid_command(command):
    print(f"Unknown or invalid command: {command}\n")
    print_usage()
# ← sem return! O fluxo continua para baixo
```
Funciona porque `print_usage()` termina com `sys.exit(1)`, mas se alguém
mudar `print_usage()` para não dar exit, o código continua executando com
comando inválido.

## Possível correção
Adicionar `sys.exit(1)` ou `return` após `print_usage()`.

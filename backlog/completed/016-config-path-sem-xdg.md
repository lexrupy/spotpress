# CONFIG_PATH não segue padrão XDG

- **Arquivo**: `spotpress/utils.py:108-109`
- **Severidade**: 🟢 Leve

## Descrição
```python
CONFIG_PATH = os.path.expanduser(os.path.join("~", ".config", "spotpress", "config.ini"))
```
Usa `~/.config/` hardcoded em vez de respeitar `$XDG_CONFIG_HOME`.
Em sistemas que usam `$XDG_CONFIG_HOME` diferente (ex: Flatpak, Snaps),
o config não será encontrado.

## Possível correção
Usar `os.environ.get("XDG_CONFIG_HOME", os.path.expanduser("~/.config"))`.

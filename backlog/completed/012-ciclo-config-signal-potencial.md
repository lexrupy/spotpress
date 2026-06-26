# Ciclo config → signal → UI potencial

- **Arquivo**: `spotpress/ui/preferences_tab.py:348-375`
- **Severidade**: 🟡 Média

## Descrição
`update_context_config()` seta `cfg["key"] = value` no `ObservableDict`,
que dispara `_on_config_changed()` → `configChanged.emit(key, value)` →
`_on_config_changed_signal()`, que modifica os mesmos widgets Qt.

Atualmente não há loop porque os widgets (QSpinBox, QComboBox, etc.) não
disparam signals quando setados programaticamente, mas isso é um padrão
frágil — qualquer mudança futura pode causar loop infinito.

## Possível correção
Separar "user-initiated changes" de "programmatic updates" com flags
ou blocos `blockSignals(True)`.

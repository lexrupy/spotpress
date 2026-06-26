# Botão LASER do Baseus não faz nada

- **Arquivo**: `spotpress/hw/lnx/baseusorangedotai.py:362`
- **Severidade**: 🟢 Leve (fechado como intencional)

## Descrição
O botão "LASER" do controle Baseus Orange Dot AI estava mapeado mas
ignorado com `pass`. Analisado e confirmado: o hardware do Baseus envia
este evento mas ele não tem função mapeada — é um botão físico sem
equivalente funcional. Mantido como `pass`.

## Resolução
Nenhuma alteração necessária. Task fechada como intencional.

# Double-press Esc sem feedback visual

- **Arquivo**: `spotpress/spotlight.py:136-141`
- **Severidade**: 🟢 Leve

## Descrição
O atalho de double-press Escape para sair do overlay não dá feedback
visual. O usuário pode não saber que precisa pressionar duas vezes,
e não há indicação de que o primeiro pressionamento foi registrado.

## Possível correção
Mostrar um tooltip/toast "Pressione ESC novamente para sair" no
primeiro pressionamento, ou aumentar o timeout para 1.5s com feedback.

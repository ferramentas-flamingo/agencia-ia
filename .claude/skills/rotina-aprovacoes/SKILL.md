---
name: rotina-aprovacoes
description: Lista posts parados na aprovação do cliente no mLabs e itens que precisam de ajuste, por cliente da Flamingo. Usada pela rotina de sexta ou quando pedirem "o que está pendente de aprovação".
---

# Rotina de aprovações

Somente leitura.

1. `list_workflows` filtrando itens em aprovação ou com ajuste solicitado.
2. Cruze com `clientes.md` para agrupar por cliente (só Flamingo e Trafion ativos).
3. Para cada item: cliente, data prevista do post, há quantos dias aguarda, status.
4. Destaque itens cuja data de publicação é em até 3 dias (risco de atraso).
5. Sugira uma mensagem de cobrança curta e educada por cliente, para a equipe mandar. Não envie nada.

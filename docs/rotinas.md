# Rotinas automáticas

Tarefas agendadas no Claude (horário de Brasília). Cada uma abre uma sessão nova com este repositório e roda uma skill.

| Rotina | Quando | Skill | Faz alterações? |
|---|---|---|---|
| Checagem diária | Seg a sex, 7h43 | `/rotina-diaria` | Não |
| Resumo semanal Flamingo | Segunda, 8h17 | `/flamingo-relatorio-mensal` em modo semanal (últimos 7 dias, todos os clientes) | Não |
| Pendências de aprovação | Sexta, 15h47 | `/rotina-aprovacoes` | Não |
| Relatórios do mês | Dia 1, 9h13 | `/flamingo-relatorio-mensal` para cada cliente Flamingo | Cria docs de rascunho |

Para criar, pausar ou mudar uma rotina, peça ao Claude ("pausa a rotina diária", "muda o resumo semanal para terça").

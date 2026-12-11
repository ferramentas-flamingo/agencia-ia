---
name: flamingo-relatorio-mensal
description: Gera o relatório mensal de resultados de um cliente da Flamingo com métricas do mLabs, comparação com o mês anterior, melhores posts e recomendações. Use quando pedirem "relatório do mês", "resultados" ou "métricas" de cliente da Flamingo.
---

# Relatório mensal — Flamingo

Argumentos: cliente e mês (padrão = mês anterior completo).

1. Confirme o cliente em `clientes.md` (Flamingo) e leia a ficha.
2. Puxe do mLabs com o `profileId`:
   - `get_performance_summary` e `get_aggregated_metrics` do mês
   - `compare_periods` mês vs. mês anterior
   - `get_follower_growth`
   - `get_top_content` / `get_ranking_posts` (top 3 e piores 3)
   - `get_audience_insights` (se disponível)
3. Monte o relatório (Claude Docs, se disponível; senão markdown):
   1. Resumo em 3 frases para o cliente (linguagem simples)
   2. Números principais em tabela: alcance, impressões, engajamento, taxa de engajamento, seguidores (+/-), com variação %
   3. Top 3 posts e por que funcionaram
   4. O que não funcionou
   5. 3 recomendações para o próximo mês
4. Informe o período exato. Se uma métrica não vier da API, escreva "não disponível" e nunca estime.
5. Sugira o que atualizar na seção "Histórico / aprendizados" da ficha e, com ok, atualize.

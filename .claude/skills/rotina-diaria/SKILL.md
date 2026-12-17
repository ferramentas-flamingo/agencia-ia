---
name: rotina-diaria
description: Checagem diária da operação, com os posts agendados para hoje e as falhas de publicação de todos os clientes ativos da Flamingo e da Trafion. Usada pela rotina automática da manhã ou quando pedirem "como está hoje" ou "teve falha de post".
---

# Rotina diária

Somente leitura. Não altere nada.

1. Leia `clientes.md` e considere apenas clientes ativos com profileId (ignore ex-clientes, "a identificar" e clientes fora do mLabs, como a Lockhome).
2. `get_post_notifications` com todos os profileIds ativos: totais do dia (enviados, pendentes, erros).
3. `list_channels` (uma chamada por cliente) para achar **canais desconectados**; cruze com os posts agendados para avisar quais vão falhar.
4. Para cada cliente, **uma chamada por vez** (o mLabs bloqueia muitas chamadas em paralelo com "Too Many Requests"; se acontecer, repita só a que falhou): `list_scheduled_posts` de hoje até daqui a 3 dias, sem filtro de status. Datas em UTC na resposta: converta para horário de Brasília (UTC−3).
   Obs.: `list_schedule_logs` é de relatórios, não de posts. Não use para falhas de publicação.
5. Entregue um resumo curto, separado por empresa:
   - 🔴 Canais desconectados (e posts que vão falhar por isso) e erros/falhas (status failed) primeiro
   - 📅 Hoje: cliente, horário, formato, redes, ✅ publicado ou ⏳ aguardando
   - Próximos 3 dias por cliente
   - ⚠️ Clientes ativos sem nada agendado nos próximos 3 dias e, quando a ficha tiver calendário aprovado (ex.: IBTED), posts do calendário que não estão agendados
6. Se não houver nenhum problema, diga isso em uma linha.

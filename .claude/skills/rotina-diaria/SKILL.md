---
name: rotina-diaria
description: Checagem diária da operação, com os posts agendados para hoje e as falhas de publicação de todos os clientes ativos da Flamingo e da Trafion. Usada pela rotina automática da manhã ou quando pedirem "como está hoje" ou "teve falha de post".
---

# Rotina diária

Somente leitura. Não altere nada.

1. Leia `clientes.md` e considere apenas clientes ativos (ignore ex-clientes e "a identificar").
2. Para cada cliente: `list_scheduled_posts` (hoje) e `list_schedule_logs` (últimas 24h, falhas).
3. Verifique também `get_post_notifications` para avisos de canal desconectado.
4. Entregue um resumo curto, separado por empresa:
   - 🔴 Falhas e canais desconectados (ação necessária) primeiro
   - 📅 Agendados de hoje: cliente, horário, formato
   - Clientes sem nada agendado nos próximos 3 dias
5. Se não houver nenhum problema, diga isso em uma linha.

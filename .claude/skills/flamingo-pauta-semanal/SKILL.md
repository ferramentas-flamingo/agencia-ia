---
name: flamingo-pauta-semanal
description: Cria a pauta semanal de conteúdo de um cliente da Flamingo (feed, reels, stories) com base na ficha do cliente e no desempenho recente no mLabs. Use quando pedirem "pauta", "calendário da semana" ou "ideias de posts" para um cliente da Flamingo.
---

# Pauta semanal — Flamingo

Argumento: nome do cliente (e opcionalmente a semana; padrão = próxima segunda a domingo).

1. Encontre o cliente em `clientes.md`, seção Flamingo. Se for da Trafion ou ex-cliente, pare e avise.
2. Leia a ficha `flamingo/clientes/<cliente>.md`. Se tom de voz, pilares ou frequência estiverem vazios, pergunte antes de continuar (pode sugerir valores para aprovação).
3. Consulte o mLabs com o `profileId`:
   - `get_top_content` / `get_ranking_posts` dos últimos 30 dias → o que mais funcionou
   - `get_best_posting_times` → melhores horários
   - `list_scheduled_posts` → o que já está agendado na semana (não duplicar)
4. Monte a pauta respeitando a frequência da ficha e alternando os pilares. Considere datas comemorativas da semana relevantes ao nicho.
5. Entregue em tabela:

| Dia | Horário | Formato | Pilar | Tema | Gancho (1ª linha) | Ideia visual | CTA |

6. Ao final, 2 linhas: "por que esta pauta" (com base nos dados) e o que ficou de fora.
7. Pergunte se quer gerar as legendas (`/flamingo-legendas`) ou criar as artes no Canva. Não agende nada.

## Pacote de produção
Antes de produzir, leia a seção "Pacote de produção" da ficha do cliente (identidade visual, modelos de design e vídeo, copy de referência) e siga o que estiver lá. Se a seção estiver vazia, avise que ainda não há modelo aprovado e siga o tom de voz e os pilares. Se a equipe aprovar um modelo novo na conversa, registre na ficha (regra de memória do CLAUDE.md).

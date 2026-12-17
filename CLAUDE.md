# Agência — Flamingo + Trafion

Este arquivo é lido pelo Claude em toda sessão. Ele define quem somos e como trabalhamos.

## As duas empresas
| Empresa | O que faz | Pasta |
|---|---|---|
| **Flamingo** | Social media para clientes recorrentes (conteúdo, agendamento, aprovação, relatórios) | `flamingo/` |
| **Trafion** | Lançamentos e infoprodutos (aquecimento, conteúdo de lançamento, debriefing) | `trafion/` |

**Regra de ouro: nunca misturar as duas.** Antes de qualquer tarefa, identifique de qual empresa é o cliente
consultando `clientes.md`. Se o cliente não estiver lá, pergunte antes de agir.

## Memória da agência (regra permanente)
Este repositório é a memória oficial. **Tudo o que a equipe informar ao Claude que tenha valor para o futuro vai para cá, no mesmo momento, com commit e push:**
- Dados de cliente (tom de voz, regras, produtos, contatos, preferências, aprovações e reprovações) → ficha do cliente.
- Cliente que entra, sai ou muda de empresa → `clientes.md` (e a ficha).
- Decisões de processo, padrões de copy, design ou vídeo → ficha do cliente ou `CLAUDE.md` da empresa.
- Aprendizados de relatórios e lançamentos → seção "Histórico / aprendizados" da ficha.
Ao terminar, diga em uma linha o que foi salvo e onde. Se a sessão não tiver este repositório anexado com permissão de escrita, avise que a informação NÃO foi salva.
Nunca salvar senhas, tokens, CPF ou dados pessoais de leads e alunos.

## Separação Flamingo × Trafion
- Cada empresa tem a sua pasta (`flamingo/`, `trafion/`), suas skills (`flamingo-*`, `trafion-*`) e sua seção em `clientes.md`.
- Antes de usar qualquer informação, confira de qual empresa é o cliente. Nunca usar ficha, tom, oferta ou dados de uma empresa em tarefa da outra.
- Regras específicas de cada empresa ficam em `flamingo/CLAUDE.md` e `trafion/CLAUDE.md`.

## Ferramentas
- **mLabs**: operação de redes (agendar, aprovar, métricas, relatórios). Use sempre o `profileId` listado em `clientes.md`; não busque por nome (há nomes duplicados).
- **Canva**: artes. Use o brand kit do cliente quando existir.
- **Google Drive**: materiais do cliente (contratos, fotos, briefings originais). Link da pasta fica na ficha do cliente.
- **Claude Docs**: relatórios e documentos para enviar ao cliente.

## Regras de segurança (obrigatórias)
1. **Nunca publicar, agendar, excluir ou enviar mensagem a cliente sem confirmação explícita** de alguém da equipe na conversa.
2. Posts criados pelo Claude entram no mLabs como **rascunho ou no workflow de aprovação**, nunca publicados direto.
3. Não usar dados de um cliente em conteúdo de outro.
4. Métricas: sempre informar o período consultado. Não inventar número; se a API não retornar, dizer que não retornou.
5. Ex-clientes (lista em `clientes.md`) não recebem nenhuma ação.

## Padrões de escrita
- Português do Brasil. Tom de voz: o da ficha do cliente (`<empresa>/clientes/<cliente>.md`). Sem ficha preenchida → pedir o tom antes de escrever.
- Legendas: gancho na 1ª linha, parágrafos curtos, CTA no final, hashtags só se a ficha pedir.
- Datas no formato DD/MM/AAAA; fuso America/Sao_Paulo.

## Skills disponíveis
| Comando | Empresa | Para quê |
|---|---|---|
| `/flamingo-pauta-semanal` | Flamingo | Pauta da semana de um cliente |
| `/flamingo-legendas` | Flamingo | Legendas no tom do cliente |
| `/flamingo-aprovacao` | Flamingo | Mandar posts para aprovação no mLabs |
| `/flamingo-relatorio-mensal` | Flamingo | Relatório mensal com métricas do mLabs |
| `/trafion-plano-aquecimento` | Trafion | Plano de conteúdo de aquecimento de lançamento |
| `/trafion-debriefing` | Trafion | Análise pós-lançamento |
| `/rotina-diaria` | Ambas | Checagem diária: agendados do dia e falhas |
| `/rotina-aprovacoes` | Flamingo | Posts parados na aprovação |
| `/novo-cliente` | Ambas | Cadastra um cliente novo neste repositório |

## Onde fica cada coisa
- `clientes.md`: lista oficial de clientes, empresa e ID no mLabs
- `flamingo/clientes/*.md` e `trafion/clientes/*.md`: ficha de cada cliente
- `_modelos/`: modelos de ficha
- `docs/rotinas.md`: rotinas automáticas agendadas

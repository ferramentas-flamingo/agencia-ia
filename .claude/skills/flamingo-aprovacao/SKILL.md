---
name: flamingo-aprovacao
description: Sobe posts prontos para o mLabs e envia para aprovação do cliente (workflow), gerando o link de aprovação. Use quando pedirem "mandar para aprovação", "subir no mLabs" ou "gerar link de aprovação".
---

# Envio para aprovação — Flamingo

**Esta skill altera dados no mLabs. Confirme com a pessoa antes de cada envio.**

1. Confirme cliente e `profileId` em `clientes.md`.
2. Liste o que será enviado (data, horário, rede, legenda resumida, mídia) e peça um "ok" explícito.
3. Com o ok:
   - Mídias: `prepare_media_upload` / `upload_media` (ou `attach_media`).
   - Use `get_workflow_options` para ver os fluxos disponíveis e `create_workflow` para criar o item.
   - `set_workflow_post_content` com legenda e mídias.
   - `send_workflow_to_approval` e depois `create_workflow_approval_link`.
4. Confira com `get_workflow` que cada item ficou no status esperado. Não repita uma criação que deu erro ambíguo sem verificar antes.
5. Entregue: lista de itens criados + link de aprovação + mensagem curta pronta para mandar ao cliente no WhatsApp.
6. Nunca publique direto.

## Pacote de produção
Antes de produzir, leia a seção "Pacote de produção" da ficha do cliente (identidade visual, modelos de design e vídeo, copy de referência) e siga o que estiver lá. Se a seção estiver vazia, avise que ainda não há modelo aprovado e siga o tom de voz e os pilares. Se a equipe aprovar um modelo novo na conversa, registre na ficha (regra de memória do CLAUDE.md).

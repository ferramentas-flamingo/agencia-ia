---
name: novo-cliente
description: Cadastra um novo cliente (Flamingo ou Trafion) neste repositório, cria a ficha a partir do modelo e vincula o perfil do mLabs. Use quando pedirem "novo cliente", "cadastrar cliente" ou quando um cliente não estiver em clientes.md.
---

# Novo cliente

1. Pergunte: nome, empresa (Flamingo ou Trafion), redes e responsável.
2. Busque o perfil no mLabs com `list_profiles` (search pelo nome). Se houver mais de um ou nenhum, mostre as opções e pergunte.
3. Crie a ficha a partir de `_modelos/ficha-flamingo.md` ou `_modelos/ficha-trafion.md`, em `<empresa>/clientes/<nome-em-minusculas-com-hifen>.md`.
4. Faça uma entrevista rápida (negócio, público, tom de voz, pilares/oferta) e preencha a ficha.
5. Adicione a linha na tabela correta de `clientes.md`.
6. Para clientes que saíram: mova a linha para "Ex-clientes" em `clientes.md` (não apague a ficha).
7. Faça commit com a mensagem "cliente: adiciona <nome>".

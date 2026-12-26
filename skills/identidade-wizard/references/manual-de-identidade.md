# Manual de Identidade — o painel de fichas (referência viva da skill)

> Pedido de Felipe Britto (26 dez 2026): o Manual de Identidade tem que estar FÁCIL de achar — no Painel do Muse, agregado nesta skill e registrado no SOUL.md. Este arquivo é a referência canônica do manual dentro da identidade-wizard.

## O que é

O Manual de Identidade é o conjunto de **três fichas (character sheets)** que fixam o rosto, a marca, o guarda-roupa e o alter ego de uma pessoa/personagem, para a IA parar de trocar o rosto a cada geração. É a base de TODA produção visual com a pessoa: nenhuma peça nasce sem consultar as fichas.

## As três fichas

1. **Ficha 1 — Identidade e marca (o CEO):** rosto em destaque grande (frente, sorriso, 3/4, perfil), expressões completas, a pessoa real e a logo oficial da marca.
2. **Ficha 2 — Guarda-roupa e cenários:** os looks numerados (roupas em preto/grafite/carvão + lima/prata), acessórios, poses expandidas e os cenários (estúdio, escritório, palco, externo).
3. **Ficha 3 — Alter ego e universo:** o personagem (retrato principal + skins/versões rotuladas), seus cenários e props. No Sistema Britto: **Mr. Token** — skins Estúdio (headset, sem máscara), Patrulha (gorro + máscara) e Missão (capuz + máscara, chuva); traje de couro preto texturizado, capa preta com borda lima, escudo "T" lima luminoso.

## Como se produz (método fixo — não improvisar)

- A folha nasce **inteira numa única chamada de geração de imagem**, pelo prompt-fonte "Character Sheet_GG" (canvas 3:4, fundo claro, grade editorial, 7 seções) preenchido com o design system e o branding da pessoa. Montagem manual de pedaços é proibida (reprovada pelo dono).
- **Inputs obrigatórios como IMAGEM:** foto real da pessoa + arquivos reais da logo. Logo NUNCA é gerada por IA; entra do arquivo oficial.
- **Regra anti-inchaço:** toda geração carrega "build slim and natural, exactly as in the reference photo — never bulkier/heavier/swollen".
- **A matéria-prima é UMA AMOSTRA:** 1 vídeo de ~45 segundos bem gravado, falando pra câmera (fundo neutro, áudio limpo, bem iluminado; de perto, de longe, de frente, de lado). Dele saem o rosto de referência e a voz clonada (a voz mora na ElevenLabs da pessoa; aqui gera-se sósia em clipes curtos).
- Conferência antes de mostrar: rosto item a item contra a referência, logo contra o ativo real, ortografia e legibilidade. Peça não conferida não é "pronta".

## Referência canônica — as pranchas ORIGINAIS (travado por Felipe, 26 dez 2026)

A referência de rosto/identidade aprovada do Sistema Britto são as **três pranchas originais** abaixo. São as ÚNICAS fontes certas: toda produção visual usa essas pranchas como IMAGEM DE ENTRADA.

- **Personagem (continuidade):** `/home/hatch/workspace/user/media_library/image/Mr-Token-01-Continuidade.png`
- **Universo:** `/home/hatch/workspace/user/media_library/image/Mr-Token-02-Universo.png`
- **Marca (branding kit):** `/home/hatch/workspace/user/media_library/image/Mr-Token-03-Branding.png` (o mesmo arquivo vive também em `~/workspace/instagram/carrossel-mrtoken-social/ficha-3-marca.png` — checksum idêntico)

Cópias fiéis (checksum igual aos originais) ficam nesta skill, em `references/exemplo-sistema-britto/`, com os nomes originais (`Mr-Token-01-Continuidade.png`, `Mr-Token-02-Universo.png`, `Mr-Token-03-Branding.png`).

> ⚠️ **AVISO — NÃO usar como referência:** os PNGs/PDFs regerados na pasta `manual-identidade/` do projeto (`~/workspace/instagram/carrossel-mrtoken-social/manual-identidade/ficha-1-ceo-marca`, `ficha-2-guarda-roupa-cenarios`, `ficha-3-alter-ego-universo`, versões de 26 dez 14h29) **NÃO são a referência — o rosto sai errado neles**. São rascunhos de reorganização, não fonte de identidade. Na dúvida entre um arquivo regerado e as pranchas originais, valem as originais.

### Correspondência com a estrutura final das fichas

- **Ficha 1 — CEO + Marca** ← base da marca na **prancha 03** (branding kit) + referência real do CEO (`~/workspace/instagram/identidade-felipe/referencia-atual/` e a foto real em alta).
- **Ficha 2 — Guarda-roupa e Cenários Reais** ← uniformes da prancha 03 + cenários reais da prancha 02 (só os reais; os ficcionais ficam na Ficha 3).
- **Ficha 3 — Alter Ego e Universo** ← **prancha 01** (o personagem Mr. Token completo) + **prancha 02** (o universo ficcional dele).

## Exemplo trabalhado — Sistema Britto

- Brand: logo lima **#A4E605→#57AD02**, prata #DCDCDC→#808080, fundo #0A0A0A. (O lima #4ADE80 é a cor do personagem/DNA das peças, não da logo.)
- Projeto-fonte e histórico completo: `~/workspace/instagram/carrossel-mrtoken-social/` (índice vivo em `pranchas-definitivas.md`); referências reais do Felipe em `~/workspace/instagram/identidade-felipe/referencia-atual/`.

## Para o Muse de cada cliente

Ao instalar a Agência, rode este manual para a pessoa: peça a amostra de 45s no setup, gere as três fichas dela pelo método acima e deixe o manual dela salvo e fácil (painel + esta skill). O exemplo do Sistema Britto é o gabarito de qualidade — nunca copie o rosto ou a marca do Felipe para outro cliente.

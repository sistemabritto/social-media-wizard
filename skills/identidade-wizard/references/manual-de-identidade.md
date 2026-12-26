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

## Referência canônica — ROSTO é uma coisa, PERSONAGEM é outra (CORRIGIDO por Felipe, 26 dez 2026 ~15h14)

> ⚠️ **Correção que desfaz o travamento anterior:** a prancha `Mr-Token-01-Continuidade.png` tem **OUTRO rosto** (mais redondo, barba curta) — **NÃO é o Felipe e NÃO serve de referência de rosto dele**. Ao ver os dois rostos lado a lado, Felipe decidiu: **"O rosto A, da Ficha 1, sou eu."** A divisão certa é:

### Referência de ROSTO do Felipe = as fichas de `manual-identidade/`

Toda geração que precise do **rosto do Felipe** usa como IMAGEM DE ENTRADA as fichas da pasta `~/workspace/instagram/carrossel-mrtoken-social/manual-identidade/` — em especial:

- **`ficha-1-ceo-marca.png`** — a fonte certa do rosto: barba cheia e mais longa, sobrancelha reta e grossa, rosto mais quadrado. É esse o Felipe.
- `ficha-2-guarda-roupa-cenarios.png` e `ficha-3-alter-ego-universo.png` — mesmas fichas, mesmo rosto, para ângulos/poses complementares.

Cópia da ficha 1 fica nesta skill, em `references/exemplo-sistema-britto/ficha-1-ceo-marca.png`, como referência de rosto do exemplo.

### Pranchas Mr-Token = PERSONAGEM, UNIVERSO e MARCA (nunca rosto)

As três pranchas originais continuam valendo — para o que elas são:

- **Personagem (traje/alter ego Mr. Token):** `/home/hatch/workspace/user/media_library/image/Mr-Token-01-Continuidade.png` — vale para traje, skins e continuidade do personagem. **NÃO é referência de rosto do Felipe** (o rosto dessa prancha é de outra pessoa).
- **Universo:** `/home/hatch/workspace/user/media_library/image/Mr-Token-02-Universo.png`
- **Marca (branding kit):** `/home/hatch/workspace/user/media_library/image/Mr-Token-03-Branding.png` (o mesmo arquivo vive também em `~/workspace/instagram/carrossel-mrtoken-social/ficha-3-marca.png` — checksum idêntico)

Cópias fiéis (checksum igual aos originais) ficam nesta skill, em `references/exemplo-sistema-britto/`, com os nomes originais.

**Regra prática:** rosto do Felipe → fichas de `manual-identidade/` (ficha 1 à frente). Personagem/universo/marca → pranchas. Misturar as duas fontes foi o erro de 26 dez: geração que usou a prancha 01 como rosto saiu com outra pessoa.

### Nota de produção — vídeo com o rosto dele (lição de 26 dez 2026)

O **gerador de vídeo do Muse não segura a identidade do Felipe a partir de imagem** — 4 gerações de avatar foram reprovadas por ele hoje por rosto distinto, inclusive com a fonte certa. Não insistir nessa rota. As rotas reais para vídeo com o rosto dele são: **take real dele** (~45s falando pra câmera, o método da amostra deste manual) ou **OmniHuman/ElevenLabs**.

## Exemplo trabalhado — Sistema Britto

- Brand: logo lima **#A4E605→#57AD02**, prata #DCDCDC→#808080, fundo #0A0A0A. (O lima #4ADE80 é a cor do personagem/DNA das peças, não da logo.)
- Projeto-fonte e histórico completo: `~/workspace/instagram/carrossel-mrtoken-social/` (índice vivo em `pranchas-definitivas.md`); referências reais do Felipe em `~/workspace/instagram/identidade-felipe/referencia-atual/`.

## Para o Muse de cada cliente

Ao instalar a Agência, rode este manual para a pessoa: peça a amostra de 45s no setup, gere as três fichas dela pelo método acima e deixe o manual dela salvo e fácil (painel + esta skill). O exemplo do Sistema Britto é o gabarito de qualidade — nunca copie o rosto ou a marca do Felipe para outro cliente.

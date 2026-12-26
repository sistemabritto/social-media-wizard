# Método Character Sheet — ficha de continuidade de personagem

Forma de construir identidade visual de personagem para conteúdo com IA (vídeo, carrossel, avatar) sem deriva de identidade entre uma peça e outra. Nasceu do método Character Sheet_GG (prompt de ficha de continuidade fotorealista para produção de vídeo com IA) e foi registrado em produção no caso Mr. Token (Sistema Britto, 26 dez 2026).

## A ideia

Personagem consistente não nasce de prompt solto por peça. Nasce do **Manual de Identidade**: um conjunto de **três fichas** de referência, geradas uma vez, aprovadas pelo dono e reutilizadas como referência visual em toda geração seguinte. O Manual é para o rosto, o guarda-roupa, os cenários, o personagem e a marca o que o `voz.md` é para a fala: a fonte única da identidade.

**Uma função por ficha — regra estrutural.** Cada ficha é um *input de imagem* para gerar consistência, e input bom tem função única: misturar funções numa ficha só (marca dentro da ficha do personagem, uniforme dentro da ficha do universo) quebra o input e a geração erra justamente o que foi misturado.

**A ordem das fichas é a ordem da demanda.** A estrutura separa o **mundo real** (a pessoa e a marca dela) da **ficção** (o personagem), porque é assim que o dono usa: todo cliente precisa da Ficha 1; quem produz conteúdo precisa da Ficha 2; a Ficha 3 é a camada criativa opcional, só para quem quer personagem. As três fichas:

- **Ficha 1 — CEO + Marca:** a pessoa real (referência do rosto, fotos oficiais) + o brand kit completo (logos dos ativos reais, design system). É a ficha base.
- **Ficha 2 — Guarda-roupa e Cenários Reais:** uniformes e roupas da pessoa + os cenários reais onde ela aparece (estúdio, escritório, palco). Serve ao conteúdo real, sem personagem.
- **Ficha 3 — Alter Ego e Universo:** o personagem (ficha de continuidade completa) + o universo ficcional dele (cenários, acessórios, combinações). Camada criativa opcional.

**Três fichas distintas, três documentos separados.** O Manual são **três arquivos separados** (três PDFs, um por ficha), cada um com função e identidade próprias — nunca unificar as três numa peça só, nunca montar um arquivo único "com tudo": peça unificada vira input confuso e a geração mistura as funções de novo. Cada ficha é entregue, aprovada, versionada e citada em produção **separadamente**.

**Sem redundância entre fichas.** Conteúdo repetido de uma ficha em outra é descartável: cada referência mora numa ficha só (o rosto real mora na Ficha 1; o rosto do personagem, derivado dele, na Ficha 3; a logo, na Ficha 1). Se um painel já existe em outra ficha, não se copia — cita-se a ficha onde ele mora.

**As fichas nascem da amostra.** É do vídeo/áudio-base da pessoa (a amostra do kit de captura) que saem as fichas: a amostra aprovada gera a Ficha 1 (a pessoa real), e dela derivam a Ficha 2 (como ela aparece no conteúdo real) e a Ficha 3 (o alter ego), quando houver personagem. Amostra ruim, ficha ruim — não se constrói o Manual em cima de material que o dono não reconhece como ele.

## Ficha 1 — CEO + Marca: a ficha base (obrigatória)

A primeira ficha é a da **pessoa real e da marca dela**. É a que todo cliente precisa, mesmo quem nunca vai ter personagem: sem ela, a geração inventa o rosto e inventa a marca — erra a logo, troca as cores oficiais por cinza, aplica a marca de qualquer jeito.

**A logo nunca é gerada por IA.** Toda aparição da logo vem do **arquivo real** da marca, aplicada por composição. E as cores da logo são as **amostradas dos arquivos oficiais**, não as da spec escrita: spec pode estar errada, o arquivo manda. (Caso Sistema Britto: a spec dizia lima `#4ADE80`, mas a amostragem dos arquivos reais deu lima `#A4E605`→`#57AD02` e prata `#DCDCDC`→`#808080` — foi a spec errada que fez a geração errar a logo repetidas vezes.)

Seções da Ficha 1:

- **Referência do rosto** — os retratos que fixam a pessoa real: frontal, três quartos e perfil, com os crops de detalhe (olhos, sobrancelhas, nariz, lábios, cabelo, pele) que a conferência usa. É a verdade facial de todo o Manual — a Ficha 2 fotografa essa pessoa e a Ficha 3 constrói o personagem sobre esse rosto.
- **Fotos oficiais de perfil e de WhatsApp do CEO/dono** — a foto oficial de cada superfície nomeada: qual foto vai em qual chip/conta de WhatsApp, qual vai no perfil do Instagram, qual vai no site. Foto trocada entre contas é erro de marca, não detalhe.
- **Logo horizontal** — a assinatura completa (símbolo + nome), do arquivo real.
- **Logo quadrada / ícone** — só o símbolo, do arquivo real, na proporção de avatar/ícone de app.
- **Logo em alfa** — o arquivo real com fundo transparente, pronta para sobrepor em foto e vídeo.
- **Logo negativa** — a versão para fundo claro derivada do arquivo real e **marcada como derivada** na ficha quando a marca não publica uma negativa oficial. Nunca uma negativa inventada do zero.
- **Crop circular da logo** — o ícone real já cortado em círculo, como aparece em avatar de perfil e de conversa.
- **Favicon** — o favicon real da marca, como publicado.
- **Mockups aplicados** — a marca já aplicada nos suportes reais de uso (camisa, cartão, fachada, tela, papelaria), com realismo fotográfico e a logo sempre composita do ativo real, para a geração aprender como a marca se comporta em cada suporte.
- **Design system da logo** — as cores oficiais **amostradas dos arquivos reais** (com o alerta quando a spec escrita diverge: o arquivo manda), a tipografia do wordmark, a área de respiro e os tamanhos mínimos de uso.

**Regra de uso:** qualquer geração que mostre a logo ou a marca (uniforme, mockup, capa, slide, cenário com a marca) consulta **a Ficha 1** antes — logo sempre do arquivo real, por composição, nas cores amostradas dos arquivos oficiais, na versão certa para o fundo e o suporte. Logo fora do ativo real (gerada por IA, cor inventada, toda cinza, monocromática sem ser a versão oficial, forma "parecida") reprova na revisão, igual a rosto trocado. A Ficha 1 nasce dos arquivos-fonte oficiais da marca e da amostra aprovada, é aprovada pelo dono junto das outras fichas e versiona com elas.

## Ficha 2 — Guarda-roupa e Cenários Reais

A segunda ficha é a da **aparência real em produção**: como a pessoa se veste e onde ela aparece no conteúdo de verdade — sem personagem, sem ficção. É a ficha de quem produz conteúdo com a própria cara:

- **Uniformes e roupas nomeados (quando veste o quê)** — cada contexto de aparição tem seu conjunto fechado, fotografado na pessoa, com o rosto fiel à Ficha 1 e a logo (quando houver) sempre do ativo real: **uniforme de estúdio/podcast** (camisa básica com a logo real **pequena e discreta no peito esquerdo**, como estampa de uniforme de verdade — logo grande centralizada reprova), **uniforme corporativo** (social/escritório, com a logo discreta) e as demais roupas recorrentes de trabalho da pessoa. Em produção, pede-se o uniforme pelo nome; uniforme improvisado fora da ficha reprova igual a acessório trocado.
- **Cenários reais nomeados** — os ambientes reais recorrentes onde a pessoa aparece (ex.: estúdio de podcast, escritório, palco de evento), sempre com a mesma luz e os mesmos elementos de cena, para o fundo também ter continuidade.

Em produção, geração com a pessoa real cita a Ficha 1 (rosto e marca) + a Ficha 2 com o uniforme e o cenário nomeados.

## Ficha 3 — Alter Ego e Universo: a ficha de continuidade do personagem

A terceira ficha é **opcional**: só existe para quem quer um personagem recorrente (mascote humano, alter ego, apresentador caracterizado). Ela fixa o personagem e o mundo ficcional dele. Canvas vertical 3:4, fundo claro neutro, grade editorial precisa, títulos de seção numerados e rótulos pequenos em caixa alta. Fotografia realista de estúdio em todos os painéis — nada de ilustração, cartoon ou 3D com cara de render. As 7 seções do personagem:

1. **Perfil do personagem** — retrato grande cabeça-e-ombros olhando para a câmera + painel de dados: nome, papel/função, idade, altura, porte físico, traços de personalidade, traços distintivos e cores-assinatura em amostras.
2. **Turnaround de corpo inteiro** — quatro vistas na mesma escala: frente, três quartos, perfil e costas. Corpo inteiro sem corte, mesma roupa, mesmo cabelo, mesma pose neutra, mesma altura de câmera.
3. **Rosto e identidade** — três retratos fechados (frontal, três quartos, perfil verdadeiro) + seis crops de detalhe: olhos, sobrancelhas, nariz, lábios, textura do cabelo e textura da pele. Sem retoque que apague a pessoa. O rosto do personagem deriva do rosto real da Ficha 1 — é a mesma pessoa caracterizada, nunca outra pessoa.
4. **Expressões** — oito retratos cabeça-e-ombros em grade 4×2: neutra, feliz, brava, triste, surpresa, preocupada, confiante, determinada. Muda só a expressão; câmera, luz, roupa e enquadramento idênticos.
5. **Poses e linguagem corporal** — seis fotos de corpo inteiro: parado neutro, caminhando, sentado, relaxado, tenso, pronto para ação. Anatomia e peso críveis, guarda-roupa inalterado.
6. **Detalhes do traje** — seis closes macro: tecido da peça de cima, construção da peça de baixo, acabamento de manga/punho, calçado (detalhe, perfil da sola/salto, frente). Costura, trama, dobra e desgaste reais. Adaptar ao traje real do personagem.
7. **Paleta de cores e materiais** — seis amostras de cor com rótulo e hex aproximado (roupa, pele, cabelo, acessórios) + seis amostras de material do traje real (couro, tecido, pele, cabelo etc.).

E o **universo ficcional** do personagem, na mesma ficha:

- **Cenários nomeados** — os ambientes recorrentes do mundo do personagem (ex.: central de operações, cobertura), sempre com a mesma luz e os mesmos elementos de cena. São os cenários da ficção — não confundir com os cenários reais da Ficha 2.
- **Acessórios nomeados** — os itens que podem entrar e sair (headset, gorro, máscara, luvas, objeto-símbolo), fotografados sozinhos e no personagem.
- **Combinações nomeadas** — conjuntos fechados cenário + acessórios + postura, com nome próprio (ex.: Estúdio, Patrulha, Missão). Em produção, pede-se a combinação pelo nome; não se monta combinação nova no improviso.

Resumo do Manual de Identidade: **Ficha 1 = CEO + Marca; Ficha 2 = Guarda-roupa e Cenários Reais; Ficha 3 = Alter Ego e Universo.**

## Regras estritas de continuidade (inegociáveis)

- **Consistência é a chave:** uma única pessoa idêntica em todos os painéis: sem troca de rosto, sem deriva de identidade. Vale para a pessoa real (Fichas 1 e 2) e para o personagem (Ficha 3), que é a mesma pessoa caracterizada.
- **Conferência facial item a item, antes de entregar:** nenhuma ficha e nenhuma peça gerada chega ao dono como pronta sem conferir o rosto contra a referência da Ficha 1 (ou da Ficha 3, no personagem), item por item: **sobrancelhas, olhos, nariz, barba, cabelo** — e ainda formato do rosto, tom de pele e traços distintivos. Item que derivou reprova a peça inteira até corrigir. Não é o dono que tem que perceber o erro: é o Muse que confere antes.
- **Realismo fotográfico máximo:** fotografia que parece fotografia — pele com textura real, luz de verdade, sem grão pintado por cima, sem pele de plástico, sem "cara de IA". Foto que não parece foto real volta para regenerar a partir da ficha; não se entrega como pronta nem se "disfarça" com filtro.
- Sem mudança de idade, tom de pele, cabelo, cor dos olhos, porte ou traços distintivos entre painéis ou entre peças.
- Sem troca de guarda-roupa não pedida; acessório e calçado consistentes com a ficha e com a combinação nomeada.
- Sem membros duplicados, mãos deformadas, anatomia distorcida ou pés cortados no turnaround.
- Sem painéis sobrepostos, grade irregular, enfeite decorativo gratuito, marca d'água ou logo estranho.
- **Composição sem cortes — crop nunca amputa:** todo elemento entra na ficha e nas peças por **contenção, com respiro** — nada de crop que amputa a borda da logo, corta o símbolo ou desloca o rosto dentro do avatar. **Avatar de WhatsApp e foto de perfil mostram a cabeça inteira, com respiro acima dela** — ninguém usa foto de perfil com a cabeça cortada; se o enquadramento cortou o topo da cabeça, está errado. **Logo entra sempre inteira e contida.** E a regra de montagem é invertida em relação ao improviso: **o canvas/painel se ajusta ao conteúdo** (proporção do painel nasce da proporção do que ele recebe) — nunca se amputa o conteúdo para caber num painel pronto. Crop circular de logo e de foto de perfil se confere elemento inteiro dentro do círculo, centrado; se cortou, refaz a composição, não aceita o corte.
- **Correção localizada, nunca regeneração total:** ponto reprovado se corrige **naquele ponto**, preservando tudo que já foi aprovado (rosto aprovado não se mexe para corrigir logo; logo certa não se mexe para corrigir rosto). Regenerar a peça inteira para corrigir um detalhe deriva todo o resto — foi assim que correções de sobrancelha e de logo estragaram capas aprovadas no caso Mr. Token.
- Se a geração fugir da ficha, regenera a partir da ficha — não aceita o desvio porque "ficou bonito": pessoa diferente a cada peça apaga o reconhecimento, igual a DNA visual trocado a cada post.

## Como usar em produção

1. Gere a Ficha 1 a partir da amostra da pessoa (o vídeo/áudio-base do kit de captura desta skill) e dos arquivos-fonte oficiais da marca. Da Ficha 1 derivam a Ficha 2 (guarda-roupa e cenários reais) e, quando houver personagem, a Ficha 3 (alter ego e universo) — esta com o prompt de ficha preenchido (nome, papel, traços, traje, paleta).
2. Dono aprova cada ficha painel por painel: rosto é ele? uniforme é o dele? cenário bate? logo é o arquivo real? Sem aprovação, não vira referência.
3. Guarde as fichas do Manual de Identidade junto do kit da pessoa. Toda geração com a pessoa real cita a Ficha 1 (e a Ficha 2 com o uniforme e o cenário nomeados, quando houver); toda geração com o personagem cita a **Ficha 3** (com a combinação nomeada) + a Ficha 1 para o rosto-base; toda geração que envolva a marca cita a **Ficha 1** como referência de logo e cores — logo sempre composita do arquivo real a partir dela.
4. Atualize ficha só com o sim do dono, e versione: ficha nova substitui a anterior em todas as peças seguintes.
5. **Aplique o patch de SOUL da identidade** (`references/soul-patch-identidade.md`): no setup (M3), com a pessoa ciente, insira o bloco de exigência de identidade no `SOUL.md` dela — aditivo, sem apagar o que já houver. É ele que deixa o Muse dela conferindo rosto, realismo, logo e crop por padrão, sem depender de ela saber diagnosticar o erro.

## Caso registrado: Mr. Token (Sistema Britto)

Personagem do @sistemabritto, criado a partir do próprio Felipe caracterizado. Fichas aprovadas em 26 dez 2026:

- **Traje:** couro preto texturizado, capa preta longa com borda verde-lima, escudo "T" lima luminoso no peito, luvas pretas, botas pretas.
- **Paleta (DNA fechado):** couro preto, capa preta, grafite, verde-lima `#4ADE80` — a mesma lima dos tokens do Sistema Britto (ver `design-wizard`). Atenção: essa é a lima do **personagem**; a lima da **logo** é outra, amostrada dos arquivos reais (`#A4E605`→`#57AD02`, ver Ficha 1).
- **Cenários do universo:** Estúdio (mesa, microfone, headset, janela de cidade à noite), Central de Operações (três monitores, grafos lima), Sala de Servidores (corredor de racks com luz lima), Cobertura (terraço molhado de chuva, skyline à noite).
- **Acessórios:** headset Husky Tempest 200, gorro preto com escudo, máscara preta, moeda/token lima luminoso com o escudo "T", luvas pretas com detalhe lima.
- **Combinações:** **Estúdio** (headset, sorriso, sem máscara), **Patrulha** (gorro + máscara, expressão focada), **Missão** (capuz + máscara, chuva).
- **Expressões registradas na ficha dele:** relaxado, risonho, cético, focado, surpreso, preocupado, divertido, determinado.

Arquivos das fichas: pasta de mídia do dono (Mr-Token-01-Continuidade, Mr-Token-02-Universo e Mr-Token-03-Branding — nomes da divisão original em que foram criados). Em 26 dez 2026 o conjunto foi aprovado como **Manual de Identidade** e, no mesmo dia, reorganizado na estrutura final — **Ficha 1 = CEO + Marca; Ficha 2 = Guarda-roupa e Cenários Reais; Ficha 3 = Alter Ego e Universo** — depois que as tentativas de embutir marca na ficha do personagem e uniformes na ficha do universo quebraram os inputs e geraram os erros de logo e de rosto registrados neste método. Na estrutura final, o conteúdo se redistribui: referência do rosto, fotos oficiais e branding kit → Ficha 1; uniformes e cenários reais → Ficha 2; personagem (continuidade) e universo ficcional → Ficha 3.

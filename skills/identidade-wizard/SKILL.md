---
name: identidade-wizard
description: Captura a identidade de quem aparece no conteúdo, em três frentes. Um, kit de captura para clone visual e de voz: quais fotos pedir, vídeo curto começando e terminando parado, áudio limpo de 1 a 2 minutos, consentimento e limites honestos da ferramenta. Dois, extração do estilo de linguagem: lê legendas, transcreve vídeos, observa como a pessoa responde direct e comentário e monta o mapa de voz dela para toda copy sair falando como ela. Três, o Manual de Identidade: três fichas de referência (CEO + Marca, Guarda-roupa e Cenários Reais, Alter Ego e Universo) que fixam rosto, marca, roupas e cenários para toda geração sair com a mesma pessoa. Use quando pedirem clone, avatar, voz clonada, foto de referência, tom de voz, estilo de escrita, ficha de personagem ou continuidade visual, mesmo que a pessoa não cite a skill pelo nome.
metadata:
  version: "1.2.0"
  updated: "2026-12-26"
---

# /identidade-wizard

Copy boa com voz errada não vende. Esta skill captura quem a pessoa é na câmera e no texto, para o conteúdo sair com a cara e o jeito dela, não com jeito de robô.

Duas frentes, nesta ordem: primeiro o mapa de voz, que melhora tudo que já existe. Depois o kit de captura, que prepara foto, vídeo e áudio para clone visual e de voz. Junto dela vem a terceira frente: o Manual de Identidade, que fixa a pessoa real, a marca, o guarda-roupa, os cenários e — quando houver — o personagem e o universo dele em três fichas de referência.

## Regra de ouro

**Nada publica, envia ou apaga sem o sim do dono.** Clone, avatar e voz clonada só da própria pessoa, com consentimento dela, registrado. Nunca capture rosto ou voz de terceiro para imitar sem autorização expressa dessa pessoa.

## Antes da captura

Leia o público prioritário, a situação de compra e a transformação de negocio.md. Na Agência de bolso, confira M1 e M2 de primeiros-passos.md antes de fechar M3. Se faltar contexto, faça uma pergunta e mantenha o estudo provisório. Para uso avulso aproveite o briefing. Não condicione um pedido só de texto a gravar vídeo.

Para marca, avatar ou personagem leia [direção visual](references/direcao-visual.md) e registre a ficha em identidade.md. Se for só design, dispense a captura pessoal. Se for só voz escrita, comece com textos reais. A amostra para clone é uma frente opcional.

## Para clone autorizado, peça o vídeo-base

Antes de qualquer caça a material antigo, peça à pessoa **um vídeo dela falando pra câmera, de 1 a 2 minutos**, e explique que ele serve de base dupla: rosto para avatar e voz para clonagem. Instrução exata para passar:

- Vertical, câmera parada na altura dos olhos, luz de frente, fundo simples.
- Começa parado olhando pra câmera por 2 segundos, termina do mesmo jeito.
- No meio, fala natural como fala com cliente: frase curta, frase longa, pergunta, número por extenso, nome da empresa e do produto. Gesticula como gesticula, vira um pouco a cabeça para cada lado.
- Lugar silencioso, sem música, sem outra voz, sem fone grande cobrindo a orelha.
- Roupa de trabalho, sem filtro de beleza, sem óculos de sol, sem boné cobrindo a testa.

Com esse vídeo você extrai frames do rosto, o áudio limpo da voz e a transcrição pro mapa de voz. Um pedido só resolve as três frentes. Foto complementar e áudio avulso só se o vídeo vier curto ou com problema.

### Lição aprendida: não cace amostra em vídeo antigo

Tentar clonar voz a partir de Reels antigos já publicados falha, e custa horas de tentativa. Modos de falha reais, todos observados:

- **Voz de performance com fone:** vídeo de anúncio com fone grande achata o timbre; o clone aprende a média de setups diferentes e a pessoa não reconhece a própria voz.
- **Voz tratada/limpa:** vídeo que a pessoa já editou e limpou ensina o artefato, não a voz.
- **Aceleração:** tutorial acelerado clona pressa e pitch errado.
- **Ruído clonado junto:** chiado do ambiente entra no clone; limpar depois com denoise agressivo achata de novo.
- **Emenda de setups:** juntar cortes de vídeos diferentes mistura microfone, sala e energia; o resultado não é ninguém.
- **Compressão da plataforma:** áudio que passou pelo Instagram já perdeu o que o clone precisa.

Se a pessoa insistir em aproveitar vídeo antigo, ouça com ela, aprove o timbre antes de clonar e trate como plano B. O caminho sério é o vídeo-base gravado pra isso.

## Frente 1: mapa de voz

### O que ler

- Legendas dos posts recentes da pessoa, as que ela escreveu, não as que uma ferramenta escreveu por ela.
- Transcrição dos vídeos dela falando para a câmera. Transcreva localmente quando der; se não der, peça o roteiro ou o texto que ela falou.
- Respostas dela em direct e comentário, com permissão dela para ler. É ali que o jeito real aparece, sem pose de post.
- Mensagens que ela manda no dia a dia para cliente e equipe, se ela quiser mostrar.

### Começo rápido

Só peça o que é preciso para o primeiro mapa: **três a cinco textos que ela mesma escreveu** (legenda, mensagem, e-mail) ou **um áudio ou vídeo de um a dois minutos** falando do negócio. Marque como "a confirmar" o que tiver pouco material. Depois mostre um texto antes e depois, com o mapa aplicado, e pergunte: "é assim que você falaria?". A resposta entra no mapa.

Antes de salvar, tire nome, telefone e qualquer dado de cliente dos exemplos.

### O que montar

Um mapa de voz curto, salvo em `voz.md`, na mesma pasta do `negocio.md` do time (no Muse e no Grok Bot, a pasta `agencia-de-bolso`). Use o modelo `templates/voz.md`. Todo cargo que escreve lê esse arquivo antes. Sem acesso a arquivo, guarde na memória e mostre o texto para a pessoa copiar.

O mapa cobre:

- **Aberturas:** como ela começa conversa e vídeo. Palavra por palavra, do jeito que ela fala.
- **Palavras dela:** termos, gírias e expressões que ela repete. E as que ela nunca usa.
- **Ritmo:** frase curta ou longa, onde ela respira, como ela fecha uma ideia.
- **Pontuação real:** se ela não usa ponto final seco em mensagem, a copy de direct também não usa. Ponto final em toda frase é marca de robô.
- **Tratamento:** você, tu, nome da pessoa, apelido. Um só, o dela.
- **O que ela nunca diria:** corporativês, promessa que ela não faz, assunto que ela evita.
- **A oferta na boca dela:** como ela explica o que vende, para quem e por que é escolhida, sem texto de folheto.
- **Exemplos vivos:** três a cinco trechos reais dela, um de legenda, um de vídeo, um de direct. Exemplo vale mais que adjetivo.

### Como aplicar

- Toda copy, legenda, roteiro e mensagem de direct passa pelo mapa de voz antes de entregar.
- Se o texto soar como outra pessoa, reescreva. Não entregue com aviso de que soa estranho.
- O mapa muda o jeito de falar, nunca o fato: número, preço, prazo e promessa continuam vindo do `negocio.md`.
- Atualize o `voz.md` quando a pessoa corrigir um texto. Correção dela é dado, não opinião.
- Sem material suficiente, diga o que falta e peça. Não invente estilo.

## Frente 2: kit de captura para clone visual e de voz

Peça o kit completo de uma vez, com instrução clara. Captura ruim gera clone ruim, e regravar custa mais que caprichar na primeira.

### Fotos

- Cinco a seis fotos do peito para cima, rosto bem visível, sem óculos de sol, sem boné cobrindo a testa.
- Ângulos: de frente, três quartos para cada lado, olhando para a câmera e olhando um pouco para o lado.
- Luz natural de frente, janela ou rua com sombra. Sem contraluz, sem flash estourado, sem filtro de beleza.
- Fundo simples. Roupa que a pessoa usa para trabalhar, não fantasia de ocasião.
- Expressão neutra em algumas, sorrindo em outras. Boca fechada e boca entreaberta.

### Vídeo curto

- Um vídeo vertical de 1 a 2 minutos, sem corte, câmera parada na altura dos olhos.
- Começa parado, olhando para a câmera, por uns 2 segundos. Termina do mesmo jeito, parado por uns 2 segundos.
- No meio, a pessoa fala natural, gesticula como gesticula, vira um pouco a cabeça para cada lado.
- Luz de frente, fundo simples, sem música, sem outra voz ao fundo.

### Áudio para voz

- Um áudio limpo de 1 a 2 minutos falando, gravado em lugar silencioso, celular perto da boca sem encostar.
- Texto variado: frase curta, frase longa, pergunta, número falado por extenso, nome da empresa e do produto do jeito que ela pronuncia.
- Sem eco de banheiro, sem ventilador, sem rua. Se der para ouvir o ambiente, regrave.

### Consentimento e limites honestos

- Clone de rosto e de voz só da própria pessoa, com o sim dela. Registre esse sim junto do kit.
- Diga a verdade sobre a ferramenta: gerar clipes curtos com um sósia e voz sintetizada é uma coisa. Clone permanente, que fala qualquer texto com a voz clonada, é serviço externo especializado, com conta e consentimento gravado pela própria pessoa lá dentro. Não prometa o que a ferramenta da conversa não entrega.
- Vídeo gerado com sósia não é a pessoa de verdade. Se o conteúdo puder confundir quem assiste, deixe isso claro na peça ou na legenda.
- O kit fica guardado onde o dono mandar. Não suba foto, vídeo ou áudio dele em serviço externo sem ele aprovar o serviço e o envio.

## Frente 3: ficha de continuidade de personagem (Character Sheet) — o Manual de Identidade

A identidade visual se fixa no **Manual de Identidade**: um conjunto de **três fichas** fotorealistas, geradas uma vez a partir da amostra da pessoa (o vídeo/áudio-base do kit de captura), aprovadas pelo dono painel por painel e citadas como referência em toda peça seguinte. **Uma função por ficha** — cada ficha é um input de imagem para gerar consistência, e misturar funções numa ficha só quebra o input. **A ordem das fichas é a ordem da demanda**, separando o mundo real (a pessoa e a marca) da ficção (o personagem): a Ficha 1 todo cliente precisa; a Ficha 2, quem produz conteúdo; a Ficha 3 é a camada criativa opcional, só para quem vira personagem recorrente do próprio conteúdo — sem ela, foto solta não segura a identidade do personagem e cada geração sai uma pessoa diferente:

1. **Ficha 1 — CEO + Marca** — a pessoa real: referência do rosto (retratos frontal, três quartos e perfil + crops de detalhe) e fotos oficiais de perfil e de WhatsApp do dono (qual foto em qual chip/conta) — + o **brand kit completo**: logos dos **ativos reais** (horizontal, quadrada/ícone, em alfa, negativa derivada marcada como derivada, crop circular, favicon), mockups aplicados com realismo e o **design system da logo** (cores amostradas dos arquivos reais, tipografia do wordmark, área de respiro, tamanhos mínimos). É a ficha base.
2. **Ficha 2 — Guarda-roupa e Cenários Reais** — **uniformes e roupas nomeados** da pessoa (estúdio/podcast com a logo real pequena e discreta no peito esquerdo, corporativo social/escritório com a logo discreta, roupas recorrentes de trabalho — cada um fotografado na pessoa e com o uso indicado: quando veste o quê; em produção, pede-se o uniforme pelo nome, e uniforme improvisado fora da ficha reprova igual a acessório trocado) + **cenários reais nomeados** (estúdio, escritório, palco), com a mesma luz e os mesmos elementos de cena. Serve ao conteúdo real, sem personagem.
3. **Ficha 3 — Alter Ego e Universo** — o **personagem**: ficha de continuidade completa (perfil, turnaround de corpo inteiro, rosto e identidade, expressões, poses, detalhes do traje, paleta de cores/materiais) — + o **universo ficcional** dele: cenários nomeados, acessórios nomeados e combinações nomeadas (pede-se a combinação pelo nome; não se monta combinação nova no improviso). O rosto do personagem deriva do rosto real da Ficha 1: é a mesma pessoa caracterizada, nunca outra pessoa.

Resumo do Manual de Identidade: **Ficha 1 = CEO + Marca; Ficha 2 = Guarda-roupa e Cenários Reais; Ficha 3 = Alter Ego e Universo.**

Regras do Manual que não se negociam:

- **Consistência é a chave** — o rosto sai idêntico ao das fichas em toda geração, e **nenhuma ficha ou peça chega ao dono como pronta sem conferência facial item a item contra a referência (sobrancelhas, olhos, nariz, barba, cabelo**, formato do rosto, tom de pele, traços distintivos). Quem confere é o Muse, antes de entregar — não é o dono que tem que perceber o erro.
- **Realismo fotográfico máximo** — fotografia que parece fotografia: pele com textura real, luz de verdade, sem grão pintado, sem pele de plástico, sem cara de IA. Foto que não parece foto real volta para regenerar a partir da ficha.
- **Três fichas distintas, três documentos separados** — o Manual são três arquivos separados (um PDF por ficha), cada um com função e identidade próprias, entregues, aprovados, versionados e citados em produção separadamente. Nunca unificar as três numa peça só.
- **Sem redundância entre fichas** — conteúdo repetido de uma ficha em outra é descartável; cada referência mora numa ficha só (rosto real na Ficha 1, logo na Ficha 1, personagem na Ficha 3). Se o painel já existe em outra ficha, cita-se a ficha — não se copia.
- **A logo nunca é gerada por IA** — sempre do arquivo real, aplicada por composição. Toda geração que envolva a marca consulta a Ficha 1 antes; logo fora do ativo real (gerada, cor inventada, toda cinza, forma "parecida") reprova na revisão, igual a rosto trocado.
- **As cores da logo são as amostradas dos arquivos oficiais** — a spec escrita pode estar errada, o arquivo manda. Caso registrado (Sistema Britto): a spec dizia lima `#4ADE80`, mas a amostragem dos arquivos reais deu lima `#A4E605`→`#57AD02` e prata `#DCDCDC`→`#808080` — foi a spec errada que fez a geração errar a logo repetidas vezes.
- **As fichas nascem da amostra** — é do vídeo/áudio-base aprovado que sai a Ficha 1 (a pessoa real), e dela derivam a Ficha 2 (guarda-roupa e cenários reais) e a Ficha 3 (o alter ego), quando houver personagem. Amostra ruim, ficha ruim.
- **Correção localizada, nunca regeneração total** — ponto reprovado se corrige naquele ponto, preservando tudo que já foi aprovado. Regenerar a peça inteira para corrigir um detalhe deriva todo o resto.
- **Composição sem cortes — crop nunca amputa** — todo elemento entra por contenção, com respiro: nada de crop que ampute a borda da logo ou desloque o rosto dentro do avatar; **avatar de WhatsApp e foto de perfil mostram a cabeça inteira, com respiro acima dela**; **a logo entra sempre inteira e contida**; e **o canvas/painel se ajusta ao conteúdo** (a proporção do painel nasce da proporção do que ele recebe) — nunca se amputa o conteúdo para caber num painel pronto. Crop circular se confere com o elemento inteiro e centrado dentro do círculo.

**Patch de SOUL do cliente:** no setup da identidade (M3 da jornada de primeiros-passos), aplique o bloco de `references/soul-patch-identidade.md` no `SOUL.md` da pessoa — com ela ciente, de forma aditiva, sem apagar o que já houver lá. O patch deixa o Muse dela exigente com consistência de rosto, realismo, logo do arquivo real e crop por padrão, porque o cliente não sabe diagnosticar esses erros — a conferência tem que ser do sistema, não do olho dele.

Regras estritas de continuidade: uma única pessoa idêntica em todos os painéis e peças, sem deriva de rosto, idade, tom de pele, cabelo ou traje — vale para a pessoa real e para o personagem, que é a mesma pessoa caracterizada; se a geração fugir da ficha, regenera a partir da ficha — não aceita o desvio porque "ficou bonito".

## Saídas

- Mapa de voz em `voz.md`, pronto para as outras skills lerem.
- Kit de captura conferido, com lista do que veio bom e do que precisa regravar.
- Instrução do próximo passo para clone, com o limite honesto da ferramenta escolhida.

## Aceite

Confira as frentes contratadas. Para escrita, mapa de voz com exemplos reais e uma aplicação aprovada. Para visual, identidade.md e aplicação conferida contra as fontes. Para clone, kit com consentimento e materiais verificados. Registre lacunas e aceite no marco M3, quando aplicável. Não prometa clone que a ferramenta não cumpre.

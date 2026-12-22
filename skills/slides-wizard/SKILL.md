---
name: slides-wizard
description: Monta carrosséis (Instagram 4:5 ou 1:1) e apresentações completas (16:9) a partir da estrutura do /viral-copy-wizard: headline, gancho, beats da Estrutura de Linguagem e CTA. Use quando pedirem carrossel, deck, slides de oferta ou apresentação comercial. Prefere o Open Design como motor de layout; o open-slide é renderer opcional, com crédito MIT.
---

# /slides-wizard

Do roteiro ao carrossel ou ao deck, no ritmo de um anúncio bem escrito: um gancho que segura, beats que caminham, um convite claro no fim.

A estrutura de texto vem do `/viral-copy-wizard` (Protocolo Headline + Estrutura de Linguagem @sistemabritto). O visual prefere o [Open Design](https://github.com/nexu-io/open-design) (Apache 2.0). Como caminho opcional, o [open-slide](https://github.com/open-slide/open-slide) (MIT © Yiwei Ho) renderiza um deck em React num canvas 1920×1080, com export HTML, PDF e PPTX.

Esta skill não se mistura com o `/design-wizard`: aquela incrementa design de operação em geral; esta vende narrativa em lâminas. As duas se conversam no layout, cada uma no seu comando.

## Quando usar

- Carrossel de oferta ou de autoridade (4:5 ou 1:1), 8 a 10 cards.
- Apresentação 16:9 (deck de venda, aula curta, pitch).
- Transformar um roteiro já feito pelo `/viral-copy-wizard` em slides.

## Entradas

- Roteiro ou brief (idealmente já passado no `/viral-copy-wizard`).
- Formato: carrossel 4:5 ou 1:1, ou deck 16:9.
- Identidade: logos e tokens do Sistema Britto ou da marca do cliente.

## Saídas

- Outline das lâminas alinhado aos beats (uma ideia por card/slide).
- Projeto no Open Design, ou export PNG/PDF/PPTX.
- Legenda do carrossel (com “conversar”, CTA de cadastro quando for anúncio, sem WhatsApp na legenda de anúncio da Meta).
- Créditos no relatório.

## Passos

1. Se não houver roteiro, rode ou simule o `/viral-copy-wizard`: Big Idea, uma estrutura só, gancho, CTA.
2. Quebre em lâminas seguindo `references/estrutura-carrossel-deck.md`. Card 1 = gancho. Meio = beats. Penúltimo = prova ou objeção. Último = CTA visível. No celular, o texto principal cabe sem milímetro de corpo 8 pt.
3. Aplique a identidade: a da marca do cliente ou, em peça Sistema Britto, os tokens `#0a0a0a`, `#4ADE80` e prata, com os logos oficiais do site. Área segura de Reels/feed: confira a recomendação atual da Meta antes de fechar o export (não invente percentual de memória).
4. Monte no Open Design. Se a pessoa quiser deck em React, use o open-slide (`npx @open-slide/cli` ou as skills `/create-slide`, `/create-theme`) e preserve o aviso MIT do Yiwei Ho.
5. Entregue export + legenda + créditos. Não publique, não suba anúncio.

## Regras

- Uma estrutura de linguagem por peça, como no `/viral-copy-wizard`.
- “Conversar”, não o verbo proibido de fala. “Discreto”, quando couber, não o termo de ocultar identidade.
- Não vendorizar o código do Open Design nem do open-slide neste pack.
- Não unificar esta skill com o `/design-wizard`.

## Aceite

Um carrossel de 8 a 10 cards (ou um deck curto) a partir de um roteiro de exemplo, com crédito ao Open Design e, se o renderer opcional for usado, ao open-slide / Yiwei Ho.

## Créditos

Ver o `NOTICE` na raiz do repositório.

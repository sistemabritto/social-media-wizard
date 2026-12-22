# Fluxo completo

## Entradas

| Entrada | Obrigatória | Se faltar |
|---|---|---|
| Blocos de texto (ganchos, miolos, CTAs) | Sim | Peça à `/viral-copy-wizard` em modo anúncio. Não escreva copy por conta própria aqui. |
| Etapa do funil e destino do CTA | Sim | A `/viral-copy-wizard` pergunta. O destino é a página, não o WhatsApp. |
| Opções do dono: preço e data no vídeo | Sim | Pergunte. Registre em `opcoes` da ficha. |
| Palavra-gatilho de cada CTA | Sim | Vem do CTA. Duas palavras, uma por CTA, permitem ler qual convite pesou. |
| Canal do Instagram e fuso | Para agendar | Pergunte ao dono e registre na grade. |
| Quantos Reels | Sim | Proponha: veja `references/combinatoria.md`. Avise do limite observado de 10 Reels de teste por conta (o 11º voltou erro em 12/11/2026; janela exata não confirmada). |

## 1. Ficha

Monte o `ficha.json` com o formato do bloco `ficha-data` de `templates/ficha.html`. Cada bloco tem código, mecanismo, duração, fala (`lines`), texto na tela, visual e nota. Os CTAs levam `palavra`. Junte as variações de headline escrita (texto na tela do primeiro gancho; testam só o texto, não a fala), a legenda, o comentário fixado e os textos da automação (palavra-gatilho, DM, respostas públicas).

Entrega: no Claude, artefato com o template preenchido; fora dele, o HTML de arquivo único, gerado com `match_takes.py --so-html --gerar-html`. A pessoa abre no celular, grava olhando a ficha e marca "Gravado".

Antes de mostrar, confira nas regras da marca do `SKILL.md`: número com fonte, sem escassez falsa, primeira pessoa só se for verdade, e preço ou data fora do vídeo se o dono pediu.

## 2 e 3. Recebimento e identificação

Veja `references/recebimento-pelo-celular.md`.

## 4. Plano

```
python3 scripts/plan_mix.py --ficha ficha.json --total 20 --saida <trabalho>/plano   # grava <trabalho>/plano.json e .csv
```

Mostre a tabela do plano (código de cada Reel, tipo e o que testa) e a exposição por peça. Veja `references/combinatoria.md`.

## 4b. Gate e aprovação da grade

Antes de renderizar, mostre ao dono a grade inteira: a tabela do plano, todas as headlines e todas as legendas e comentários (não uma amostra). Ele responde por escrito. Registre o ok com `render_mix.py --registrar-ok "texto do ok, como veio" ...` (os mesmos argumentos do render): ele grava em `aprovacao` o texto e o sha256 do plano, das headlines e das legendas daquele momento. Depois rode com `--so-conferir`: o gate bloqueia placeholder `{...}` (`{username}` e `{nome}` só valem na DM e nas respostas públicas), número sem fonte, grade sem ok e conteúdo que mudou depois do ok (nesse caso, mostre a grade de novo e registre outro ok). Corrija e rode de novo; só então renderize.

## 5 e 6. Render e conferência

Renderize as combinações na pasta de trabalho do Muse (nunca dentro de repositório git). Antes de agendar, mostre à pessoa um ou dois Reels (a capa e o MP4) e a tabela de duração e volume. Renderizar não publica nada. Detalhes em `references/render.md`.

## 7. Agendamento

Agende pelo conector de Instagram do Muse, com uma grade que traz o código de cada Reel, o arquivo do vídeo e o da capa, a legenda com a palavra-gatilho do CTA daquele Reel, o comentário fixado e o horário:

- **Capa:** envie a capa junto com o vídeo, no campo de capa do conector.
- **Reel de teste do Instagram:** quando a conta aceitar, um vídeo só por post.
- **Graduação:** manual ou por desempenho é escolha do dono. Pergunte, registre a escolha na grade e não troque por conta própria. Manual é a sugestão, porque o método pede leitura em 24 a 48 horas e decisão dele.
- **Cadência:** um a cada 10 minutos.
- **Primeiro Reel:** publique só o primeiro e confira no perfil que saiu sem erro antes de agendar os demais. É ele que mostra se a conta aceita Reel de teste.
- **Ok escrito por lote:** nada é agendado sem o ok escrito do dono para aquele lote (aquelas contas, aqueles arquivos, aqueles horários). Mudou a grade, peça outro ok. Você nunca escreve um ok que ninguém deu.
- **Limite:** Limite observado: 10 Reels de teste por conta. Em 12/11/2026 o 11º voltou "Instagram Trial Reel publish limit reached for this account"; a janela exata (provavelmente 24 h) não foi confirmada. Com mais de 10 Reels, espalhe a grade por dias ou alterne contas.
- Guarde a grade com o horário de cada Reel: a leitura do resultado precisa dela.

## 8. Resultado

Em 24 a 48 horas, veja `references/leitura-do-resultado.md`.

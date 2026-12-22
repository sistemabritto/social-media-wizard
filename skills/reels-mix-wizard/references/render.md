# Render e subida

## Render

```
python3 scripts/render_mix.py --plano plano.json --takes takes.json --ficha ficha.json \
    --brutos <trabalho>/brutos --saida <trabalho>/render --trabalho <trabalho>/norm \
    [--reels R01,R07] [--legendas --transcricoes <trabalho>/transcricoes] [--fonte arquivo.ttf]
```

Para cada Reel:

1. **Normaliza cada bloco** (uma vez por combinação de bruto, corte e fps, reaproveitada entre Reels; o cache é por hash do conteúdo do bruto, então trocar o take ou o corte do mesmo bloco nunca reaproveita o arquivo antigo): corta o trecho de `takes.json`, leva para 1080x1920, fps constante (30 por padrão; aceita 24, 25 e 60) e áudio de 48 kHz em estéreo. Vídeo perto de 9:16 preenche o quadro (corte nas bordas); vídeo de outra proporção entra inteiro, com faixas pretas. Bloco sem áudio ganha silêncio.
2. **Concatena** ganchos, miolo e CTA na ordem do plano.
3. **Headline escrita**: o texto de `H<n>` da ficha aparece a partir de 0,2 s e fica 3 s (`--headline-inicio`, `--headline-duracao`), em caixa escura translúcida, no topo, com até 3 linhas.
4. **Volume**: loudnorm em duas passagens, alvo de -14 LUFS e pico de -1 dBTP. O manifesto registra o volume e o pico medidos depois do encode. Se o áudio inteiro for silêncio (a medição volta -inf), a segunda passagem é pulada, o ganho fica fixo em 0 dB e o manifesto traz `aviso_audio`.
5. **Saída**: MP4 H.264 (yuv420p, CRF 18), AAC 192 kb/s a 48 kHz, `faststart`, e a capa JPG tirada com a headline na tela. Tudo em `render-manifest.json`.

O render só começa se a ficha passar no gate (placeholder, número sem fonte e ok da grade preso por hash ao conteúdo; veja o `SKILL.md`).

Reels com bloco sem take param o render (ou são pulados com `--ignorar-faltantes`, e o manifesto lista quais).

## Área segura

Em 1080x1920, a interface do Instagram cobre o topo (cerca de 260 px) e a base (cerca de 480 px, com legenda do post e botões) e as laterais (72 px, mais a coluna de botões à direita). A headline fica abaixo de 330 px, com 96 px de margem lateral até o texto. As legendas queimadas ficam acima de 540 px da base. São margens práticas, não medida oficial; a interface muda.

## Fonte

Ordem: `--fonte`, variável `REELS_MIX_FONT`, Space Grotesk (Bold se houver), DM Sans, e por último DejaVu Sans Bold. O nome da fonte usada vai no manifesto. Fontes variáveis podem sair no peso padrão; prefira um arquivo estático Bold. Sem nenhuma fonte, o script para e pede `--fonte`.

## Legendas queimadas (opcional)

`--legendas` usa os tempos das palavras das transcrições (`--transcricoes`, a pasta gerada pelo `match_takes.py`), grupos de até 4 palavras, deslocados pelo corte e pela posição do bloco na linha do tempo. Sem transcrição do bloco, ele fica sem legenda. Legenda e headline são desenhadas pelo libass (filtro `subtitles` do ffmpeg).

## Pasta de trabalho

Tudo pesado fica em pasta de trabalho do Muse, fora de repositório git. Só ficam guardados os JSON, CSV e relatórios pequenos.

## Conferência antes de agendar

- Confira cada MP4 e cada capa: arquivo abre, duração bate com o plano, volume no alvo.
- Mostre um ou dois Reels ao dono antes de agendar o lote.
- Nada é publicado nesta etapa. Agendamento é pelo conector de Instagram do Muse, depois do ok escrito do dono, como está em `references/fluxo.md`.
- Apagar brutos e blocos normalizados só depois que o lote estiver agendado e conferido, e só com ok do dono.

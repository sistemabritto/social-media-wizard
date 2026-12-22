# Recebimento pelo celular e identificação dos takes

## Padrão: envio na conversa com o Muse

A pessoa envia os vídeos brutos direto na conversa com o Muse dela, do celular, sem nomear nada. Os arquivos caem na pasta de trabalho do Muse.

1. Entregue a ficha e peça os brutos na conversa, um bloco por arquivo.
2. Quando ela enviar, liste o que chegou, com nome e duração, e diga quantos vídeos vieram.
3. Guarde os brutos numa pasta de trabalho fora de repositório git.
4. Identifique os takes (abaixo).
5. Atualize a ficha marcando `recebido` em cada bloco e mostre o que falta gravar.

## Alternativa: pasta do Google Drive

Se o envio na conversa falhar, a pessoa sobe os vídeos em uma pasta do Drive. Baixe a pasta para a pasta de trabalho (conector do Drive do Muse ou o download dela) e siga da identificação. O resto do fluxo é igual.

## Identificação automática

```
python3 scripts/match_takes.py --ficha ficha.json --brutos <trabalho>/brutos --saida <trabalho> --atualizar-ficha --gerar-html ficha.html
```

- Transcreve cada bruto localmente com faster-whisper (modelo `small`, idioma `pt`, tempo por palavra). Rode com o Python do ambiente do editonny, que já tem faster-whisper e numpy; em outro Python, `pip install faster-whisper`. O áudio é decodificado pelo ffmpeg, então a versão do PyAV não importa. O modelo é baixado na primeira execução.
- Compara a transcrição com a fala de cada bloco, palavra por palavra e em ordem, tolerando erro pequeno de reconhecimento. A nota combina cobertura (quanto da fala da ficha foi dita) e limpeza (quanto do take é fala da ficha).
- Vários takes do mesmo bloco: fica o de maior nota (mais completo e limpo); no empate, o mais curto. Os outros entram no relatório como descartados.
- Corte: do começo da primeira palavra casada ao fim da última, com margem de 0,2 s (`--margem`). O silêncio e a falsa partida antes da fala saem; o `render_mix.py` usa esses tempos.
- `--minimo` (0,55) é a nota mínima. Abaixo disso o arquivo vai para "não casou". `--folga` (0,10) marca como ambíguo o take cujo segundo melhor bloco tem nota próxima.

Cada transcrição fica em `transcricoes/<arquivo com extensão>.json` (por exemplo `IMG_0001.mp4.json`) e só é reaproveitada se o tamanho e a data do bruto não mudaram. O formato antigo (`IMG_0001.json`) ainda é aceito se tiver o tamanho e a data do mesmo bruto, ou, sem esses dados, se só existir um bruto com aquele nome-base. Saídas: `takes.json` (bloco, arquivo, início, fim, confiança), `relatorio-takes.md` e `.json` (bloco, arquivo, take escolhido, confiança, descartados, arquivos que não casaram e blocos sem take) e `transcricoes/`.

## Como ler o relatório

- Bloco sem take: peça à pessoa para gravar (ou regravar) só esse.
- Arquivo que não casou: ouça o trecho. Pode ser um take muito diferente da fala da ficha, áudio ruim ou bloco fora da ficha. Pergunte antes de descartar.
- Ambíguo: dois blocos com falas parecidas. Confira o take antes de renderizar.

## Limites

- Um bloco por arquivo. Se a pessoa gravar vários blocos no mesmo vídeo, o script casa só o melhor bloco do arquivo.
- Fala muito diferente da ficha (improviso) baixa a nota. Ajuste a ficha para a fala gravada ou regrave.
- Transcrição em CPU leva alguns segundos por minuto de vídeo. Os brutos são curtos.

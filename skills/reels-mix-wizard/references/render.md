# Montagem e conferência

Monte cada Reel do plano com as ferramentas de vídeo do Muse, seguindo as especificações abaixo. As especificações são o padrão de saída da skill, valem em qualquer editor.

## Especificações de cada Reel

1. **Corte e formato de cada bloco:** corte o trecho anotado na identificação (início e fim do take), leve para 1080x1920, fps constante (30 por padrão; 24, 25 e 60 também servem, desde que iguais no Reel inteiro) e áudio de 48 kHz em estéreo. Vídeo perto de 9:16 preenche o quadro (corte nas bordas); vídeo de outra proporção entra inteiro, com faixas pretas. Bloco sem áudio ganha silêncio, para a linha do tempo não quebrar.
2. **Ordem:** ganchos, miolo e CTA na ordem do plano.
3. **Headline escrita:** o texto da headline do plano aparece a partir de 0,2 s e fica 3 s, em caixa escura translúcida, no topo, com até 3 linhas, respeitando a área segura abaixo.
4. **Volume:** normalize para alvo de -14 LUFS e pico de -1 dBTP, medindo depois da montagem. Se o áudio inteiro for silêncio, mantenha o ganho como está e avise no relatório.
5. **Saída:** MP4 H.264, áudio AAC a 48 kHz, e a capa em JPG tirada de um quadro com a headline na tela. Nomeie os arquivos pelo código do Reel (R01, R02...) e anote num manifesto simples: código, blocos usados, duração, volume medido e arquivo da capa.

A montagem só começa se a ficha passar no gate (campo em aberto, número sem fonte e ok da grade registrado; veja o `SKILL.md`).

Reel com bloco sem take não é montado. Liste os que ficaram de fora e o motivo, em vez de entregar a grade faltando peça sem avisar.

**Sem edição de vídeo disponível:** entregue o plano de montagem por Reel (ordem dos blocos, tempos de corte de cada take, headline, legenda, comentário fixado e capa sugerida) para a pessoa montar no editor dela. Diga que os vídeos ainda não foram montados. Nunca entregue a grade como se os MP4 existissem.

## Área segura

Em 1080x1920, a interface do Instagram cobre o topo (cerca de 260 px) e a base (cerca de 480 px, com legenda do post e botões) e as laterais (72 px, mais a coluna de botões à direita). A headline fica abaixo de 330 px, com 96 px de margem lateral até o texto. As legendas queimadas ficam acima de 540 px da base. São margens práticas, não medida oficial; a interface muda.

## Fonte da headline

Use uma fonte legível no celular, de preferência a da marca da pessoa. Sem fonte da marca, use uma sem serifa forte, em caixa alta ou título, com contraste alto sobre a caixa escura. Anote a fonte usada no manifesto, para o próximo lote sair igual.

## Legendas queimadas (opcional)

Quando o dono pedir, queime as legendas a partir da transcrição de cada bloco, em grupos de até 4 palavras, deslocadas pelo corte e pela posição do bloco na linha do tempo. Bloco sem transcrição fica sem legenda, e isso entra no relatório. Confira a sincronia em um Reel antes de montar o lote inteiro.

## Pasta de trabalho

Tudo pesado fica em pasta de trabalho do Muse, fora de repositório git. Só ficam guardados a ficha, o plano, o manifesto e os relatórios pequenos.

## Conferência antes de agendar

- Confira cada MP4 e cada capa: arquivo abre, duração bate com o plano, volume no alvo.
- Mostre um ou dois Reels ao dono antes de agendar o lote.
- Nada é publicado nesta etapa. Agendamento é pelo conector de Instagram do Muse, depois do ok escrito do dono, quando o conector estiver conectado. Sem conector, entregue o pacote pronto para a pessoa publicar, como está em `references/fluxo.md`, e não diga que agendou.
- Apagar brutos e blocos cortados só depois que o lote estiver publicado e conferido, e só com ok do dono.

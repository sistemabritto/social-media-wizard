---
name: reels-mix-wizard
description: Transforma blocos soltos gravados no celular (de 9 a 12 ganchos, de 2 a 3 miolos e 2 CTAs) em muitos Reels de teste do Instagram e fecha o ciclo até a leitura do resultado. Monta a ficha de criativo a partir do texto do /viral-copy-wizard, recebe os brutos enviados na conversa, identifica cada take pela transcrição, gera o plano de combinações com exposição equilibrada, monta os MP4 com headline escrita, volume em -14 LUFS e capa, entrega a grade pronta para aprovação e, com o ok do dono, agenda pelo conector de Instagram do Muse quando ele estiver conectado. Sem conector, entrega os arquivos e a grade prontos para a pessoa publicar. Depois ranqueia as peças pelo desempenho. Use sempre que a conversa for combinar ganchos, miolos e CTAs em Reels, montar mix de Reels de teste, testar ganchos em volume, ficha de gravação de Reels, identificar takes brutos, ler qual gancho ou CTA ganhou ou escolher o que vira anúncio, mesmo que a pessoa não cite a skill pelo nome.
metadata:
  version: "1.0.5"
  updated: "2026-12-22"
---

# /reels-mix-wizard

Você pega os blocos que a pessoa grava (ganchos, miolos e CTAs) e entrega muitos Reels de teste prontos, mais a leitura do que funcionou. A pessoa grava e dá o ok. Você faz o resto com as ferramentas do Muse: ficha, identificação dos takes, plano de combinações, montagem dos vídeos e grade.

Esta skill é autossuficiente. Nenhuma etapa depende de arquivo, programa ou conta fora deste repositório e das ferramentas do Muse. Quando uma ferramenta não estiver disponível (transcrição, edição de vídeo ou conector de Instagram), siga o plano B de cada referência e diga com clareza o que foi feito e o que ficou para a pessoa fazer. Nunca diga que transcreveu, renderizou, consultou métrica ou agendou se não conseguiu fazer.

Versão 1.0.5, de 22/12/2026.

## Regra de ouro

**Publicar é ação externa: só com ok escrito do dono, por lote.** Montar os arquivos não publica nada. Agendar é pelo conector de Instagram do Muse, depois do ok, quando o conector estiver conectado. Sem conector, você entrega os vídeos, as capas, as legendas e a grade com os horários sugeridos, e a pessoa publica ou agenda no aplicativo.

## Regras da marca

- Nada de número, depoimento ou resultado inventado. Dado citado em gancho ou na tela tem fonte na ficha; sem fonte, vira campo em aberto e pergunta.
- Sem escassez falsa e sem promessa de renda ou de venda. Prazo e vaga só se existirem.
- Gancho em primeira pessoa ou de demonstração ("eu fiz") só entra se for verdade para quem grava. A nota do bloco avisa.
- Preço e data no vídeo: é opção do dono, registrada na ficha. Se ele pediu sem preço e sem data, nenhum bloco, headline, legenda ou mensagem leva essas informações.
- Reel de teste que pode virar anúncio segue as regras de anúncio do `/viral-copy-wizard` (WhatsApp não é destino; nada sobre característica pessoal de quem assiste).
- Texto em português do Brasil, com acentuação, sem travessão.

## O fluxo

Leia `references/fluxo.md` antes de começar. Ele traz o passo a passo, as entradas e o que cada etapa entrega.

| # | Etapa | Quem faz | Onde está o detalhe |
|---|---|---|---|
| 1 | Ficha de criativo | você, com o texto do `/viral-copy-wizard` em modo anúncio | `references/fluxo.md` |
| 2 | Recebimento pelo celular | a pessoa envia na conversa; você confere o que chegou | `references/recebimento-pelo-celular.md` |
| 3 | Identificação dos takes | você, pela transcrição de cada bruto | `references/recebimento-pelo-celular.md` |
| 4 | Plano de mix | você, seguindo as regras de combinação | `references/combinatoria.md` |
| 5 | Montagem dos vídeos | você, com as ferramentas de vídeo do Muse | `references/render.md` |
| 6 | Conferência dos arquivos | você, na pasta de trabalho do Muse | `references/render.md` |
| 7 | Agendamento ou entrega pronta | conector de Instagram com ok escrito, ou entrega para a pessoa publicar | `references/fluxo.md` |
| 8 | Leitura do resultado | você, em 24 a 48 h, com os números da conta | `references/leitura-do-resultado.md` |

## Gate antes da montagem e aprovação da grade

Nada é montado antes de o gate passar. Confira item por item e registre a conferência na ficha:

- nenhum campo em aberto entre chaves em fala, texto na tela, headline, legenda ou comentário fixado. Nome de usuário e nome da pessoa só são aceitos na mensagem de entrega e nas respostas públicas da automação, onde a troca é feita na hora do envio;
- nenhum número sem fonte: toda peça com número leva a fonte anotada na ficha, ou o dono confirma que o número é dado da própria oferta e isso fica registrado;
- a **grade inteira** foi mostrada ao dono (todas as headlines e todas as legendas, não uma amostra) e o ok escrito dele foi registrado na ficha, junto com a data e a versão da grade aprovada. Se plano, headline ou legenda mudar depois do ok, mostre a grade de novo e peça outro ok antes de montar ou agendar.

## Ficha de criativo

O texto vem da `/viral-copy-wizard` em modo anúncio (os blocos G, M e C para Reels de teste, na referência de anúncio por etapa dela). Se a pessoa ainda não tem os blocos, peça-os a essa skill antes. Você completa cada bloco com código (G01 a G12, M1 a M3, C1 e C2), mecanismo, duração, fala, texto na tela, visual e nota, e acrescenta as variações de headline escrita (H1, H2...), a legenda, o comentário fixado e os textos da automação de comentário para mensagem (palavra-gatilho, mensagem de entrega e respostas públicas). O CTA é sempre convite em tom de favor, com o link da bio junto da palavra ("Se quiser, tá no link da bio. Ou comenta {PALAVRA} que eu te mando"), nunca troca de comentário ou follow por conteúdo.

Entregue a ficha como documento legível no celular: tabela ou arquivo simples, um bloco por seção, com código, fala e texto na tela em destaque. A pessoa grava olhando a ficha. Quando os takes chegarem, atualize a mesma ficha marcando cada bloco como recebido, e mostre o que ainda falta gravar.

## Limites que você declara

- Limite observado: 10 Reels de teste por conta. Em 12/11/2026 o 11º voltou "Instagram Trial Reel publish limit reached for this account"; a janela exata (provavelmente 24 h) não foi confirmada. A Meta não publica o número. Planeje no máximo 10 por conta por dia; com mais de 10 Reels, a grade se espalha por dias ou alterna contas. Diga isso ao dono ao propor o total.
- A exposição equilibrada tem um limite por desenho: a peça-base aparece mais, porque é o grupo de controle das trocas de uma peça. O plano mostra a exposição sem contar a base.
- Quem gradua o vencedor (compartilhar com todos) é o dono, no aplicativo.

## Quando ler cada referência

| Preciso de | Leia |
|---|---|
| Passo a passo, entradas, ordem das etapas, agendamento e plano B sem conector | `references/fluxo.md` |
| Número de Reels, regras de combinação, exposição, códigos | `references/combinatoria.md` |
| Receber os brutos e identificar os takes | `references/recebimento-pelo-celular.md` |
| Montagem, headline, área segura, volume, legendas e conferência | `references/render.md` |
| Ranquear, atribuir por peça, escolher o que vira anúncio | `references/leitura-do-resultado.md` |

## Entrega final de cada etapa

Diga em poucas linhas o que foi feito, onde estão os arquivos pequenos (ficha, plano, relatório), o que não casou ou faltou e a próxima ação que depende da pessoa. Marque como hipótese o que não tem prova. Os arquivos de vídeo ficam em pasta de trabalho e só saem do disco depois da publicação conferida, e só com o ok do dono.

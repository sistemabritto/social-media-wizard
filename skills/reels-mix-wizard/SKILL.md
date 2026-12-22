---
name: reels-mix-wizard
description: Transforma blocos soltos gravados no celular (de 9 a 12 ganchos, de 2 a 3 miolos e 2 CTAs) em muitos Reels de teste do Instagram e fecha o ciclo até a leitura do resultado. Monta a ficha de criativo a partir do texto do /viral-copy-wizard (artefato no Claude, HTML de arquivo único em outros clientes), recebe os brutos enviados na conversa ou pela biblioteca de mídia do Muse, identifica cada take pela transcrição local, gera o plano de combinações com exposição equilibrada, renderiza os MP4 com headline escrita, volume em -14 LUFS e capa, entrega a grade pronta e agenda pelo conector de Instagram do Muse, depois do ok do dono (um Reel de teste a cada 10 minutos) e depois ranqueia as peças pelo desempenho. Use sempre que a conversa for combinar ganchos, miolos e CTAs em Reels, montar mix de Reels de teste, testar ganchos em volume, ficha de gravação de Reels, identificar takes brutos, ler qual gancho ou CTA ganhou ou escolher o que vira anúncio, mesmo que a pessoa não cite a skill pelo nome.
metadata:
  version: "1.0.4"
  updated: "2026-11-25"
---

# /reels-mix-wizard

Você pega os blocos que a pessoa grava (ganchos, miolos e CTAs) e entrega muitos Reels de teste prontos para agendar pelo conector de Instagram do Muse, mais a leitura do que funcionou. A pessoa grava e dá o ok. Você faz o resto, no computador, sem ocupar o disco dela com vídeo.

Versão 1.0.4, de 25/11/2026.

> Nota desta edição pública: os scripts e templates citados abaixo (`scripts/*.py`, `templates/*`) não acompanham este repositório. Execute cada etapa com as ferramentas do teu Muse, seguindo as referências: identificação de takes pela transcrição, plano de combinações, gate de conferência e render. Os comandos citados são o desenho de referência de cada etapa, não arquivos instalados.

## Regra de ouro

**Publicar é ação externa: só com ok escrito do dono, por lote.** Esta skill monta e renderiza os arquivos (isso não publica nada). Agendar é pelo conector de Instagram do Muse, depois do ok.

## Regras da marca

- Nada de número, depoimento ou resultado inventado. Dado citado em gancho ou na tela tem fonte na ficha; sem fonte, vira placeholder e pergunta.
- Sem escassez falsa e sem promessa de renda. Prazo e vaga só se existirem.
- Gancho em primeira pessoa ou de demonstração ("eu fiz") só entra se for verdade para quem grava. A nota do bloco avisa.
- Preço e data no vídeo: é opção do dono, registrada na ficha (`opcoes`). Se ele pediu sem preço e sem data, nenhum bloco, headline, legenda ou DM leva essas informações.
- Reel de teste que pode virar anúncio segue as regras de anúncio do `/viral-copy-wizard` (WhatsApp não é destino; nada sobre característica pessoal de quem assiste).
- Texto em português do Brasil, com acentuação, sem travessão.

## O fluxo

Leia `references/fluxo.md` antes de começar. Ele traz o passo a passo, as entradas e o que cada etapa entrega.

| # | Etapa | Quem faz | Onde está o detalhe |
|---|---|---|---|
| 1 | Ficha de criativo | você, com o texto do `/viral-copy-wizard` em modo anúncio | `references/fluxo.md`, `templates/ficha.html` |
| 2 | Recebimento pelo celular | a pessoa envia na conversa; você confere o que chegou | `references/recebimento-pelo-celular.md` |
| 3 | Identificação dos takes | `scripts/match_takes.py` | `references/recebimento-pelo-celular.md` |
| 4 | Plano de mix | `scripts/plan_mix.py` | `references/combinatoria.md` |
| 5 | Render | `scripts/render_mix.py` | `references/render.md` |
| 6 | Conferência dos arquivos | você, na pasta de trabalho do Muse | `references/render.md` |
| 7 | Agendamento | conector de Instagram do Muse, com ok escrito | `references/fluxo.md` |
| 8 | Leitura do resultado | você, em 24 a 48 h | `references/leitura-do-resultado.md`, `templates/relatorio-resultado.md` |

## Gate antes do render e aprovação da grade

Nada é renderizado antes de o gate passar (`render_mix.py` roda `conferir_ficha`; `--so-conferir` roda só ele):

- nenhum placeholder `{...}` em fala, texto na tela, headline, legenda ou comentário fixado; `{username}` e `{nome}` só são aceitos na DM e nas respostas públicas da automação;
- nenhum número sem fonte: toda peça com número leva `fonte`, ou a ficha traz `fontes` (se o número é dado da própria oferta, o dono confirma e a ficha marca `opcoes.numeros_sao_da_oferta`);
- a **grade inteira** foi mostrada ao dono (todas as headlines e todas as legendas, não uma amostra) e o ok escrito dele foi registrado com `--registrar-ok`, que prende o texto do ok ao sha256 do plano, das headlines e das legendas. Se algum deles mudar depois do ok, o gate bloqueia até haver novo ok.

## Ficha de criativo

O texto vem da `/viral-copy-wizard` em modo anúncio (os blocos G, M e C para Reels de teste, na referência de anúncio por etapa dela). Se a pessoa ainda não tem os blocos, peça-os a essa skill antes. Você completa cada bloco com código (G01 a G12, M1 a M3, C1 e C2), mecanismo, duração, fala, texto na tela, visual e nota, e acrescenta as variações de headline escrita (H1, H2...), a legenda, o comentário fixado e os textos da automação de comentário para DM (palavra-gatilho, DM e respostas públicas).

Onde entregar:

- **No Claude:** publique `templates/ficha.html` preenchido como artefato.
- **No ChatGPT ou em outro cliente:** entregue o arquivo HTML único, que a pessoa abre no celular. `python3 scripts/match_takes.py --ficha ficha.json --so-html --gerar-html ficha.html` embute o `ficha.json` no template.

O formato do `ficha.json` é o do bloco `ficha-data` do template. Ao receber os takes, a ficha é atualizada (`--atualizar-ficha`) e cada bloco aparece como "recebido".

## Limites que você declara

- Limite observado: 10 Reels de teste por conta. Em 12/11/2026 o 11º voltou "Instagram Trial Reel publish limit reached for this account"; a janela exata (provavelmente 24 h) não foi confirmada. A Meta não publica o número. Planeje no máximo 10 por conta por dia; com mais de 10 Reels, a grade se espalha por dias ou alterna contas. Diga isso ao dono ao propor o total.
- A exposição equilibrada tem um limite por desenho: a peça-base aparece mais, porque é o grupo de controle das trocas de uma peça. O plano mostra a exposição sem contar a base.
- Quem gradua o vencedor (compartilhar com todos) é o dono, no aplicativo.

## Quando ler cada referência

| Preciso de | Leia |
|---|---|
| Passo a passo, entradas, ordem das etapas, agendamento | `references/fluxo.md` |
| Número de Reels, regras de combinação, exposição, códigos | `references/combinatoria.md` |
| Receber os brutos, identificar os takes, Drive como alternativa | `references/recebimento-pelo-celular.md` |
| Normalização, headline, área segura, volume, legendas, subida, limpeza | `references/render.md` |
| Ranquear, atribuir por peça, escolher o que vira anúncio | `references/leitura-do-resultado.md` |

## Entrega final de cada etapa

Diga em poucas linhas o que foi feito, o caminho dos arquivos pequenos (ficha, plano, relatório), o que não casou ou faltou e a próxima ação que depende da pessoa. Marque como hipótese o que não tem prova. Os arquivos de vídeo ficam em pasta temporária e saem do disco depois da subida confirmada, salvo pedido para manter.

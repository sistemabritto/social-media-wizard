# Combinatória

`scripts/plan_mix.py` gera o plano. Cada Reel tem de 1 a 3 ganchos em sequência, 1 miolo, 1 CTA e 1 headline escrita sobre o primeiro gancho. O código do Reel diz tudo: `R07 = G04+G10+G11|M3|C2|H2` (ganchos G04, G10 e G11 em sequência, miolo M3, CTA C2, headline H2).

```
plan_mix.py --ficha ficha.json --total 20 --saida plano
plan_mix.py --ganchos 12 --miolos 3 --ctas 2 --headlines 3 --total 20 --saida plano
```

Saída: `plano.json` (Reels, parâmetros, exposição, avisos) e `plano.csv` (reel, código, ganchos, miolo, CTA, headline, tipo, troca, palavra-gatilho).

## Regras

- O mesmo gancho não aparece duas vezes no mesmo Reel.
- Nenhuma combinação se repete. Os mesmos ganchos em outra ordem contam como a mesma combinação.
- R01 é a base (primeiro gancho, primeiro miolo, primeiro CTA, primeira headline).
- Depois da base vêm as variações que trocam uma peça por vez (tipos `troca-gancho`, `troca-miolo`, `troca-cta`, `troca-headline`), em rodízio, e as combinações com ganchos empilhados (`empilhado-2`, `empilhado-3`). O que sobra são Reels de um gancho com mais de uma peça diferente da base (`combinada`), escolhidos para equilibrar a exposição.
- A ordem dos códigos é a ordem de publicação: troca e empilhado intercalados, para o horário do dia não favorecer um tipo.
- Exposição equilibrada: a cada vaga entra a combinação que menos desbalanceia quantas vezes cada peça aparece, e quantas vezes cada gancho abre o Reel (é onde a headline aparece).

## Parâmetros

| Flag | Padrão | Efeito |
|---|---|---|
| `--total` | obrigatório | Número de Reels. Passar do número de combinações distintas dá erro. |
| `--max-empilhado` | 3 | Máximo de ganchos em sequência (1 a 3). |
| `--parte-empilhada` | 0.3 | Fração dos Reels com ganchos empilhados. |
| `--parte-trocas` | 0.5 | Fração dos Reels que trocam uma peça só em relação à base. Menos trocas deixa a exposição mais pareada; mais trocas isola melhor a causa da diferença. |
| `--semente` | 7 | Desempate reprodutível. |

## Quantos Reels

Com 12 ganchos, 3 miolos, 2 CTAs e 3 headlines, 20 Reels cobrem todos os ganchos pelo menos duas vezes. Com menos Reels do que ganchos, o plano avisa que nem todo gancho aparece. O limite observado de 10 Reels de teste por conta (o 11º voltou erro em 12/11/2026; a janela exata não foi confirmada) decide quantos dias a grade ocupa.

## O que a exposição significa

A base aparece em todas as trocas, por desenho: ela é o grupo de controle. O plano mostra a diferença entre a peça mais e a menos exposta sem contar a base, e avisa quando passa de 2. Na leitura, a peça-base tem mais Reels do que as outras; isso entra no relatório (`references/leitura-do-resultado.md`).

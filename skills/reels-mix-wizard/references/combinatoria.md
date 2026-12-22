# Combinatória

Você monta o plano seguindo estas regras, sem depender de programa externo. Cada Reel tem de 1 a 3 ganchos em sequência, 1 miolo, 1 CTA e 1 headline escrita sobre o primeiro gancho. O código do Reel diz tudo: `R07 = G04+G10+G11|M3|C2|H2` (ganchos G04, G10 e G11 em sequência, miolo M3, CTA C2, headline H2).

Entregue o plano em tabela, com uma linha por Reel: código, ganchos, miolo, CTA, headline, tipo, o que ele testa e palavra-gatilho. Guarde a mesma tabela em arquivo simples na pasta de trabalho. A leitura do resultado cruza o código de cada Reel com os números da conta.

## Regras

- O mesmo gancho não aparece duas vezes no mesmo Reel.
- Nenhuma combinação se repete. Os mesmos ganchos em outra ordem contam como a mesma combinação.
- R01 é a base (primeiro gancho, primeiro miolo, primeiro CTA, primeira headline).
- Depois da base vêm as variações que trocam uma peça por vez (tipos `troca-gancho`, `troca-miolo`, `troca-cta`, `troca-headline`), em rodízio, e as combinações com ganchos empilhados (`empilhado-2`, `empilhado-3`). O que sobra são Reels de um gancho com mais de uma peça diferente da base (`combinada`), escolhidos para equilibrar a exposição.
- A ordem dos códigos é a ordem de publicação: troca e empilhado intercalados, para o horário do dia não favorecer um tipo.
- Exposição equilibrada: a cada vaga entra a combinação que menos desbalanceia quantas vezes cada peça aparece, e quantas vezes cada gancho abre o Reel (é onde a headline aparece).
- Antes de entregar, confira a tabela inteira: nenhuma combinação repetida, nenhum gancho repetido dentro do mesmo Reel e a contagem de exposição de cada peça anotada ao lado do plano.

## Escolhas do plano

| Escolha | Padrão | Efeito |
|---|---|---|
| Total de Reels | definido com o dono | Número de Reels do lote. Não pode passar do número de combinações distintas que os blocos permitem. |
| Máximo de ganchos empilhados | 3 | Máximo de ganchos em sequência (1 a 3). |
| Parte empilhada | cerca de 3 em cada 10 | Fração dos Reels com ganchos empilhados. |
| Parte de trocas | cerca de metade | Fração dos Reels que trocam uma peça só em relação à base. Menos trocas deixa a exposição mais pareada; mais trocas isola melhor a causa da diferença. |
| Desempate | ordem dos códigos | Quando duas combinações empatam no equilíbrio, entra a de códigos menores, para o plano ser repetível e conferível. |

## Quantos Reels

Com 12 ganchos, 3 miolos, 2 CTAs e 3 headlines, 20 Reels cobrem todos os ganchos pelo menos duas vezes. Com menos Reels do que ganchos, avise no plano que nem todo gancho aparece. O limite observado de 10 Reels de teste por conta (o 11º voltou erro em 12/11/2026; a janela exata não foi confirmada) decide quantos dias a grade ocupa.

## O que a exposição significa

A base aparece em todas as trocas, por desenho: ela é o grupo de controle. O plano mostra a diferença entre a peça mais e a menos exposta sem contar a base, e avisa quando passa de 2. Na leitura, a peça-base tem mais Reels do que as outras; isso entra no relatório (`references/leitura-do-resultado.md`).

---
name: design-wizard
description: Skill de operação de design do Sistema Britto. Use quando pedirem identidade visual, protótipo, peça, revisão de UI ou para aplicar a paleta @sistemabritto (preto #0a0a0a, prata, lima #4ADE80) num projeto. Ela aciona o Open Design (Apache 2.0) como ferramenta, com crédito, e não substitui o /slides-wizard.
---

# /design-wizard

Você incrementa o visual das skills de operação: marca, layout, peça, protótipo. O motor é o [Open Design](https://github.com/nexu-io/open-design) (Apache 2.0, nexu-io), já usado como workspace de design com agente. Esta skill não copia o aplicativo para dentro do pack e não se apresenta como produto oficial da Open Design.

Para página de destino, esta skill cuida da parte visual: layout, hierarquia, tokens e revisão da peça pronta. O texto da página vem do `/viral-copy-wizard`, entregue como texto pronto para colar. Para carrossel ou apresentação de oferta, use o `/slides-wizard` (que pode te chamar para o layout).

## Quando usar

- Aplicar ou revisar o design system (cores, tipo, logo) de uma peça ou de um produto do pack.
- Abrir um brief no Open Design e devolver protótipo, variação ou export.
- Dar um passe de UI numa LP ou num criativo já gerado por outra skill.

## Entradas

- Brief ou referência (URL, print, arquivo, tokens do cliente).
- Se for peça Sistema Britto: tokens do pack (fundo `#0a0a0a`, lima `#4ADE80`, prata, ouro só como acento, Space Grotesk / DM Sans) e os logos oficiais do site sistemabritto.com.br. Para marca de cliente, peça os tokens e os arquivos de logo.
- Formato de saída (PNG, PDF, protótipo no Open Design, notas de revisão).

## Saídas

- Projeto ou export no Open Design, quando a ferramenta estiver instalada.
- Notas de revisão (hierarquia, contraste, área segura, CTA visível no primeiro ecrã do celular).
- Créditos Apache 2.0 no relatório.

## Passos

1. Leia o brief e os tokens. Não invente handle nem paleta.
2. Confirme se o Open Design está disponível no computador da pessoa (clone ou app). Se não estiver, entregue a especificação visual e o roteiro de instalação, sem fingir que o arquivo final já existe.
3. Trabalhe no Open Design: design system, template mais próximo, preview. O fluxo curto está em `references/uso-open-design.md`. Não baixe o repositório inteiro para dentro desta skill.
4. Revise contraste, recorte circular de avatar se houver ícone, e texto (“conversar”, nunca o verbo proibido de fala; “discreto” em ofertas que pedem discrição).
5. Entregue o export e o NOTICE/crédito.

## Regras

- Não forkear nem republicar o Open Design como produto Sistema Britto.
- Não usar logos da Open Design, da Figma ou de redes como se fossem nossos.
- Sem build pesado se a máquina estiver sobrecarregada: prefira especificação + um ajuste pontual.
- Copy das peças segue as regras do pack.

## Aceite

Uma peça (ou um relatório de revisão) com tokens certos, crédito Apache visível e sem código do Open Design vendorizado nesta pasta.

## Créditos

Ver o `NOTICE` na raiz do repositório. Skill original de Felipe Britto / Sistema Britto, licença de uso do repositório, ver LICENSE. Ferramenta: Open Design, Apache 2.0.

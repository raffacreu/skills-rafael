---
name: visual-direction
description: Definir e aplicar hierarquia, composição e um foco por seção — decisões de design conscientes antes de espalhar componentes. Use ao planejar uma tela, redesignar um fluxo ou quando a UI estiver confusa ou sem âncora visual.
---

# Visual Direction

Tomar decisões de design **antes** de enchê-las de widgets. Compose com `anti-ai-ui` (o que evitar) e `typography-color` (tipo/cor).

## Uma composição

- A primeira dobra / tela principal deve ler como **um** propósito, não um painel de controle.
- App utilitário: âncora = tarefa do momento (lista de hoje, lista de compras), não stats.
- Landing/promo: marca + uma headline + um apoio + um CTA + um visual dominante — sem overcrowding.

## Um job por seção

Cada bloco: **um** título, em geral **uma** frase de apoio, **uma** ação primária. Se precisa de dois jobs, são duas seções.

## Hierarquia

1. O que o olho deve ver em 1 segundo? (ação ou informação)
2. Secundário: contexto (data, responsável, contagem)
3. Terciário: metadados — menor, mais quieto, ou atrás de detalhe

Use tamanho, peso, cor e espaço — não um card com sombra para “destacar tudo” (aí nada destaca).

## Composição

- Agrupe pelo significado (atrasadas / hoje / próximos), não por conveniência do grid.
- Alinhamento consistente; evite “quase alinhado”.
- Imagem/ícone: só se carregar significado; ícone genérico em toda linha vira ruído.
- Densidade: rotina no celular tolera lista densa **bem ritmada**; não misture densidades aleatórias na mesma tela.

## Método

1. Escreva em 2 linhas: propósito da tela + hierarquia (primário/secundário).
2. Remova ou rebaixe tudo que não sirva a esse propósito.
3. Só então ajuste tipo/cor (`typography-color`) e espaço (`spacing-rhythm`).

## Saída

```
Propósito: …
Primário / secundário / ruído removido: …
Seções e o job de cada uma: …
```

---
name: anti-ai-ui
description: Evitar o visual genérico de UI gerada por IA — clichês de cor, tipo, glow, pills e clutter — e forçar uma direção visual consciente para produto ou marketing. Use ao criar ou refazer UI, ou quando a tela parecer template.
---

# Anti-AI UI

Objetivo: a interface **não** deve parecer o default estatístico de modelos. Serve para app utilitário **e** superfícies promocionais — ajuste a ousadia ao contexto (casa-rotinas = calmo e legível; landing = pode ser mais expressiva).

## Clichês proibidos (recusar / reverter)

- Roxo-no-branco ou gradiente purple→indigo como tema “moderno”
- Fundo cream quente (#F4F1EA-ish) + serif display + accent terracotta (combo batido)
- Layout “broadsheet”: filetes hairline, zero radius, colunas densas de jornal só por estética
- Glow, neon, multi-shadow empilhada, glassmorphism gratuito
- `rounded-full` pills em cluster; badges flutuantes; stickers no hero
- Stacks default: Inter / Roboto / Arial / system como personalidade única
- Hero com overlay de chips/stats; cards no hero; dashboard de métricas na primeira dobra de um produto que não é analytics
- Emojis decorativos em chrome de produto

## Em vez disso (craft)

1. **Escolha uma direção** em uma frase (“utilitário doméstico calmo, tipografia sóbria, accent único”) e cumpra.
2. **CSS variables** (ou tokens Tailwind do projeto) para fundo, texto, borda, accent — poucos passos de cinza + um accent, não arco-íris.
3. **Tipografia com intenção** — uma família boa (ou par display/body só se o produto pedir); escala clara; evite highlight de uma palavra no título.
4. **Hierarquia** — um foco por região; restante em silêncio visual (peso/cor/espaço, não bordas em tudo).
5. **Atmosfera com medida** — gradiente/textura/imagem só se servir ao produto; em app de lista, **clareza > ornamento**.
6. **Cards** — default sem card; use container só quando a interação/agrupamento exige. Hero nunca é “card grid”.

## Produto utilitário (ex.: casa-rotinas)

- Prefira superfície limpa, contraste alto, accent discreto, listas escaneáveis.
- Não importe “landing hero” para Today/Compras.
- Motion: no máximo feedback de ação (complete/check), não entrance em cascata em cada linha.

## Método

1. Descreva a direção em 1 frase; se já existir visual no app, **case com ele** (não reinvente a marca a cada PR).
2. Diff visual mental vs. lista de clichês — remova ofensores.
3. Compose com `visual-direction`, `spacing-rhythm`, `typography-color`.

## Saída

```
Direção: …
Clichês removidos: …
Ainda genérico?: sim/não — o quê
```

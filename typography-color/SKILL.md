---
name: typography-color
description: Decidir tipografia e cor com intenção — escala de tipo, contraste, accent único, sem depender de cor só para significado. Use ao definir tema visual, tokens ou ao corrigir texto/contraste ilegíveis.
---

# Typography & Color

Decisões de tipo e cor que funcionam em **produto** e em marketing, sem cair nos clichês de `anti-ai-ui`.

## Tipografia

- Escolha **uma** família (ou par display/body justificado). Evite Inter/Roboto/Arial como “a identidade” — se o projeto já padronizou uma stack, **respeite** e aprofunde escala/peso, não troque a cada tela.
- Escala pequena e repetível (ex.: título / corpo / meta) — não sete tamanhos aleatórios.
- Peso: títulos firmes; corpo regular; meta mais leve ou menor — não bold em tudo.
- Comprimento de linha legível; em mobile, evite títulos multilinha gigantes que empurram a ação para baixo da dobra.
- Não destaque uma palavra do título com cor/itálico só por hábito de LLM.

## Cor

- Defina: fundo, superfície, texto, texto muted, borda, **um** accent, estados (perigo/sucesso) — de preferência via variáveis/tokens do projeto.
- Contraste: texto normal ≥ ~4.5:1 sobre o fundo; UI crítica ≥ 3:1.
- **Nunca** só cor para estado (atrasada/ok) — some texto ou ícone (`a11y-casa`).
- Accent para ação primária e links — não pinte bordas e ícones todos de accent.
- Dark mode só se o produto já tiver; não invente no meio de um milestone.

## Produto vs. promo

| | Produto (listas, forms) | Promo / hero |
| --- | --- | --- |
| Tipo | Legível, calmo | Pode ser mais expressivo |
| Cor | Neutros + 1 accent | Atmosfera ok se contraste ok |
| Risco | Baixo contraste em cinzazinho | Gradiente/purple clichê |

## Método

1. Se o app já tem classes/tokens, **reutilize** — não introduza paleta paralela.
2. Liste papéis de texto na tela e mapeie para a escala.
3. Verifique contraste das combinações novas (accent em botão, muted em meta).

## Saída

```
Família / escala: …
Papéis de cor: …
Problemas de contraste: …
```

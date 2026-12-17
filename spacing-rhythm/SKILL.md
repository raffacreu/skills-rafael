---
name: spacing-rhythm
description: Consertar ritmo vertical/horizontal — gaps inconsistentes, aperto, padding irregular e hierarquia espacial. Use quando a UI parecer amontoada, desigual ou “quase alinhada”.
---

# Spacing Rhythm

Espaço é hierarquia. Inconsistência de gap é o cheiro mais comum de vibecode front-end.

## Princípios

1. **Escala finita** — use um ritmo (ex. 4/8/12/16/24/32) via Tailwind (`gap-2`, `p-4`, `space-y-6`…), não valores mágicos únicos por componente (`p-[13px]`).
2. **Mesmo nível, mesmo espaço** — itens de lista irmãos compartilham o mesmo gap; seções o mesmo padding de página.
3. **Agrupar por proximidade** — o que é um conceito fica mais perto; grupos separados ganham mais ar.
4. **Respirar a ação** — CTA/primário não colado no teclado virtual nem no texto; no mobile, padding inferior ≥ safe area mental (~16–24px+).
5. **Não compensar com bordas** — se só um card tem `p-3` e o outro `p-6`, unifique antes de adicionar divisórias.

## Problemas típicos a caçar

- Mistura `gap-2` / `gap-5` / `gap-8` na mesma lista sem motivo
- Título colado no bloco seguinte; meta com espaço demais
- Padding do container ≠ padding do header sticky
- Stack de botões sem `gap`; ícone sem margem do label
- “Quase” alinhamento (label 14px à esquerda, valor 16px)

## Método

1. Escolha a escala do projeto (ou a já usada nas telas vizinhas) e **não invente outra**.
2. Percorra a tela de cima a baixo: anote gaps fora da escala.
3. Unifique; aumente espaço só entre seções de job diferente (`visual-direction`).
4. Re-cheque a 375px (`mobile-first-pass`) — ritmo apertado demais para o polegar.

## Saída

```
Escala adotada: …
Inconsistências corrigidas: …
Ainda irregular: …
```

Compose com `layout-flex` (espaço vs. estrutura).

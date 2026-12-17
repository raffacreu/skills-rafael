---
name: mobile-first-pass
description: Revisar ou implementar UI mobile-first a 375px (depois 1280px), com touch targets >= 44px e layout que não quebra no telefone. Use em telas novas, passadas visuais de milestone ou quando o usuário citar R15 / mobile-first / viewport.
---

# Mobile-First Pass

Alinhado a **R15** do `casa-rotinas` (`AGENTS.md`): desenhe a **375px** primeiro; verifique em **1280px** depois. Targets de toque **≥ 44×44 CSS px**.

## Quando usar

- Nova rota ou formulário
- Antes de marcar milestone “done” (DoD pede 375 e 1280)
- Débito “passada visual em browser real”

## Método

1. **Liste as telas** tocadas pelo pedido (rotas reais: `/`, `/shopping/[id]`, etc.).
2. **375px primeiro** — implemente ou revise como se só existisse o telefone:
   - Conteúdo principal legível sem zoom horizontal.
   - Nav inferior / ações primárias alcançáveis com o polegar.
   - Sem depender de hover.
   - Sem scroll horizontal acidental; `min-w-0` em filhos de flex quando o texto for longo.
3. **Targets** — botões, checkboxes, linhas clicáveis de lista: área útil ≥ 44px (padding conta). Ícones apertados: aumente hit area, não só o glyph.
4. **1280px** — confirme que não “estica feio”: largura máxima sensata do conteúdo, sem faixa vazia inútil nem linha de texto kilométrica. Não invente sidebar/dashboard se o produto é lista + detalhe no celular.
5. **Colapso responsivo** — stacks verticais no mobile; no desktop, só reorganize se melhorar o fluxo (não clone layout de SaaS).

## Anti-padrões

- Desktop-first com media query “remendo” no final
- `w-[480px]` fixo sem alternativa fluida
- Tabelas largas sem alternativa mobile (cards/lista)
- Pill/chips densos demais para o polegar

## Saída

```
Telas: …
375px: ok | problemas (liste)
1280px: ok | problemas
Targets < 44px: …
Veredito: passa | ajustar antes
```

Compose com `ui-states-pass`, `a11y-casa` e `layout-flex` no mesmo lote de UI.

---
name: mobile-first-pass
description: Revisar ou implementar UI mobile-first (viewport estreito primeiro, depois desktop), com touch targets adequados e layout que não quebra no telefone. Use em telas novas ou passadas visuais de responsividade.
---

# Mobile-First Pass

Desenhe o **viewport estreito primeiro** (referência comum: ~375px); verifique um desktop amplo depois (ex. ~1280px). Targets de toque **≥ 44×44 CSS px** para ações frequentes (acima do mínimo WCAG 24px quando o layout permitir).

## Quando usar

- Nova rota, formulário ou componente interativo
- Antes de declarar uma fatia de UI pronta
- Débitos de “só conferi no desktop”

## Método

1. **Liste as telas** tocadas pelo pedido.
2. **Estreito primeiro** — legível sem zoom horizontal; ações primárias alcançáveis; sem depender de hover; sem scroll horizontal acidental (`min-w-0` em filhos de flex com texto longo).
3. **Targets** — botões, checkboxes, linhas clicáveis: área útil ≥ 44px (padding conta).
4. **Desktop** — `max-width` sensato; não invente sidebar/dashboard se o produto é lista + detalhe.
5. **Colapso** — stack no mobile; no desktop, reorganize só se melhorar o fluxo.

## Anti-padrões

- Desktop-first com media query “remendo”
- Larguras fixas sem alternativa fluida
- Tabelas largas sem alternativa mobile
- Chips/pills densos demais para o polegar

## Saída

```
Telas: …
Mobile: ok | problemas
Desktop: ok | problemas
Targets curtos: …
Veredito: passa | ajustar
```

Compose com `ui-states-pass`, `a11y-pass` e `layout-flex`.

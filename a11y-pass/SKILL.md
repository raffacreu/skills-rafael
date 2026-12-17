---
name: a11y-pass
description: Passagem rápida de acessibilidade — labels visíveis, aria-label em ícones, foco em modais, Esc, contraste básico. Use em formulários, dialogs, nav ou ao pedir revisão a11y.
---

# A11y Pass

Barra mínima de acessibilidade para UI de produto. Não substitui auditoria WCAG completa.

## Checklist

### Formulários e controles
- Label visível associado (`<label for>` / wrapping) — placeholder não substitui label.
- Erros de campo ligados ao controle (`aria-describedby` / `aria-invalid` quando fizer sentido).
- Checkboxes/radios com alvo grande o bastante para toque (ver `mobile-first-pass`).

### Ícones e botões
- Ícone sem texto → `aria-label` (ou texto sr-only) no idioma da UI.
- Prefira `<button>` / `<a>` nativos a `<div role="button">`.

### Modais / sheets / dialogs
- Foco move para o dialog ao abrir; Tab cicla **dentro**; Esc fecha; foco volta ao gatilho ao fechar.
- Título acessível (`aria-labelledby` / `aria-label`).

### Teclado e foco
- Ordem de Tab = ordem de leitura.
- `:focus-visible` visível — nunca `outline: none` sem substituto.
- Nada essencial só no hover.

### Cor e movimento
- Não comunique estado só com cor (some texto ou ícone).
- Respeite `prefers-reduced-motion` se houver animação não essencial.

## Método

1. Liste interativos novos/alterados na tela.
2. Percorra o checklist; corrija no stack do projeto (sem puxar library de a11y sem pedido).
3. Smoke: Tab → Esc no modal; leitor de tela só se o fluxo for crítico (auth, pagamento, dados sensíveis).

## Saída

```
Achados: [BLOCKING] / [SHOULD-FIX] / [NIT]
…
Veredito: passa | ajustar
```

Compose com `ui-states-pass`, `ui-copy` e `anti-ai-ui` (contraste > glow).

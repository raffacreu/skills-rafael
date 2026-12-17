---
name: a11y-casa
description: Passagem rápida de acessibilidade para o app doméstico — labels visíveis, aria-label em ícones, foco em modais, Esc, contraste básico. Use em formulários, dialogs, nav e ao citar R16 / a11y.
---

# A11y Casa

Alinhado a **R16** do `casa-rotinas`: todo input tem **label visível**; botões só-ícone têm **`aria-label`**; modais **prendem o foco** e fecham com **Esc**.

Não é auditoria WCAG completa — é a barra mínima do produto + o que mais quebra vibecode.

## Checklist

### Formulários e controles
- Label visível associado (`<label for>` / wrapping) — placeholder não substitui label.
- Erros de campo ligados ao controle (texto +, se possível, `aria-describedby` / `aria-invalid`).
- Checkboxes/radios com alvo grande (ver `mobile-first-pass`).

### Ícones e botões
- Ícone sem texto → `aria-label` (ou texto sr-only) em pt-BR (“Fechar”, “Marcar como concluída”).
- Não use `<div role="button">` se `<button>` resolve.

### Modais / sheets / dialogs
- Foco move para o dialog ao abrir; Tab cicla **dentro**; Esc fecha; foco volta ao gatilho ao fechar.
- Backdrop não “rouba” sem avisar; título acessível (`aria-labelledby` / `aria-label`).

### Teclado e foco
- Ordem de Tab = ordem de leitura.
- `:focus-visible` visível — nunca `outline: none` sem substituto.
- Nada essencial só no hover.

### Cor e movimento
- Não comunique estado só com cor (ícone/texto junto: atrasada, concluída).
- Respeite `prefers-reduced-motion` se houver animação não essencial.

## Método

1. Liste interativos novos/alterados na tela.
2. Percorra o checklist; corrija no código (Svelte 5, sem library de a11y mágica).
3. Smoke mental ou real: Tab → Esc no modal → leitor só se o fluxo for crítico (login, convite).

## Saída

```
Achados: [BLOCKING] / [SHOULD-FIX] / [NIT]
…
Veredito: passa | ajustar
```

Compose com `ui-states-pass` (error anunciável) e `anti-ai-ui` (contraste > glow).

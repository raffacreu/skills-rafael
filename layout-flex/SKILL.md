---
name: layout-flex
description: Disciplina de layout flex/grid — overflow, min/max-width, filhos que encolhem, larguras rígidas e colapso responsivo. Use quando texto corta, scroll horizontal aparece, ou o layout quebra ao redimensionar.
---

# Layout Flex

Conserta os bugs estruturais que engenheiros de front batem com flex/grid no vibecode.

## Regras práticas

1. **Filho de flex que tem texto** → `min-w-0` (ou `min-w-0` + `truncate`/`break-words` consciente). Sem isso, o item não encolhe e estoura a tela.
2. **Larguras** — prefira `max-w-*` + `w-full` a `w-[640px]` fixo; no mobile, largura fluida.
3. **Shrink/grow** — defina quem pode encolher (conteúdo) e quem não (ícone, botão de ícone com tamanho fixo).
4. **Overflow** — `overflow-hidden` só com plano (truncate + title/tooltip ou wrap). Não esconda erro de layout.
5. **Grid** — colunas que colapsam para 1 no mobile; evite `grid-cols-3` sagrado em 375px.
6. **Altura** — `h-screen` + header/nav: calcule `min-h-0` na região que scrolla; senão a página inteira “pula” ou corta.
7. **Absolute/fixed** — modais e FABs respeitam safe areas; não cubram a ação primária da lista.

## Checklist de quebra

- [ ] Scroll horizontal em 375px?
- [ ] Texto longo (nome de tarefa, item de compra) estoura ou empurra o checkbox para fora?
- [ ] Botão some abaixo do fold por stack sem prioridade?
- [ ] `flex` aninhado sem `min-h-0` / `min-w-0` na cadeia de scroll?
- [ ] Imagem/ícone sem tamanho intrínseco controlado?

## Método

1. Reproduza o quebra (viewport estreito + string longa).
2. Ajuste o elo flex/grid culpado — não “remende” com `ml-[-8px]`.
3. Confirme 375 e 1280 (`mobile-first-pass`).
4. Ritmo de gaps com `spacing-rhythm` depois da estrutura estável.

## Saída

```
Quebras: …
Fixes (classes/estrutura): …
Ainda frágil: …
```

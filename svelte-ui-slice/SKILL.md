---
name: svelte-ui-slice
description: Implementar fatia de UI no padrão casa-rotinas — Svelte 5 runes, fetch só via lib/api, Tailwind inline, extrair lib/ui só na 3ª repetição, sem component library. Use ao construir telas/componentes novos no web/.
---

# Svelte UI Slice

Fatia vertical de frontend fiel ao `AGENTS.md` do `casa-rotinas`.

## Stack fixa

- **Svelte 5 runes only:** `$state`, `$derived`, `$effect`, `$props` — sem stores, sem `export let`, sem `$:` .
- **Dados:** um módulo `web/src/lib/api/<domain>.ts` com funções tipadas + types; componentes **nunca** chamam `fetch` direto.
- **Estado servidor:** não duplique em store global; após mutação, recarregue a query afetada.
- **Estilo:** Tailwind utilitário **inline**. Extrair para `web/src/lib/ui/` **somente após a terceira repetição** do mesmo padrão.
- **Proibido:** component library, ORM no front, state-management library.

## Ordem da fatia (quando a task for full-stack)

Se o pedido incluir backend: migration → queries/`sqlc` → handler/teste → **então UI**. Não invente UI para milestone futuro (**R20**).

## Checklist de implementação UI

1. Rota/componente no lugar certo sob `web/src/routes` / `lib`.
2. Tipos e client API atualizados no domínio certo.
3. Datas via `web/src/lib/dates.ts` (**R13**) — sem `toISOString()` caseiro para “dia civil”.
4. JSON da API: `snake_case` na borda; `camelCase` no TS.
5. CSRF: mutações com header `X-Requested-With: casa-rotinas` conforme o client existente.
6. Rode checks front relevantes (`npm test` / `make check` no repo).

## Compose

Antes de declarar a fatia pronta, passe (mentalmente ou invocando):

- `ui-states-pass` · `mobile-first-pass` · `a11y-casa` · `ptbr-ui-copy`
- Opcional craft: `anti-ai-ui`, `spacing-rhythm`, `layout-flex`

## Saída

Resumo: arquivos tocados, domínio API, o que ficou pendente de extrair para `lib/ui`, e quais passes de UI ainda faltam.

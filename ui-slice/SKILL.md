---
name: ui-slice
description: Implementar uma fatia vertical de UI alinhada às convenções do projeto — client de API tipado, estado simples, estilos do stack existente, sem inventar library. Use ao construir telas ou componentes novos.
---

# UI Slice

Fatia de frontend **fiel ao contrato do repositório atual** (`AGENTS.md`, regras do Cursor, README), não a um framework fixo.

## Princípios (em qualquer stack)

1. **Leia as convenções do projeto primeiro** — linguagem de UI, pastas, como buscar dados, o que é proibido (ex.: component library, store global).
2. **Dados via camada do projeto** — módulos/client de API tipados; componentes não espalham `fetch`/SDK cru se o repo já tem wrapper.
3. **Estado servidor simples** — evite duplicar cache global sem necessidade; após mutação, recarregue o que o projeto já usa.
4. **Estilo do stack** — Tailwind/CSS modules/etc. como o repo já faz; extrair componente compartilhado só quando o padrão se repetir de verdade (ex. 3ª vez).
5. **Não invente dependências** — nova UI lib ou state manager só com pedido explícito ou ADR do projeto.

## Ordem quando a task for full-stack

Backend/dados estáveis → API → **então UI**. Não implemente telas de milestone/escopo futuro “porque deu vontade”.

## Checklist

1. Arquivos no lugar certo (`routes/`, `pages/`, `components/`, … conforme o mapa do repo).
2. Tipos e client de API atualizados no domínio certo.
3. Datas, i18n, auth/CSRF — use helpers e headers que o projeto já define.
4. Rode o check/test/lint que o repo exige antes de “pronto”.

## Compose

Antes de declarar a fatia pronta:

- `ui-states-pass` · `mobile-first-pass` · `a11y-pass` · `ui-copy`
- Craft opcional: `anti-ai-ui`, `spacing-rhythm`, `layout-flex`
- Fechar com `verify-before-done`

## Saída

Resumo: arquivos tocados, domínio/API, o que ficou pendente de extrair para shared UI, passes ainda faltando.

> Skill **opcional de stack**: se o projeto tiver regras muito específicas (ex. Svelte 5 runes only), elas vivem no `AGENTS.md` do app — esta skill manda segui-las, não substituí-las.

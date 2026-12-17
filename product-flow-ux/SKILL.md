---
name: product-flow-ux
description: Revisar jornadas principais do produto — poucos passos até a ação primária, feedback claro, sem dead-ends. Use ao mexer em fluxos críticos (onboarding, ação do dia a dia, checkout, settings).
---

# Product Flow UX

Foque na **jornada**, não no pixel isolado. Serve para apps utilitários, dashboards e fluxos mobile/web.

## Critérios

1. **Ação primária óbvia** — em ≤ ~3–4 interações no caminho feliz (ajuste à complexidade real do domínio).
2. **Feedback imediato** — loading/sucesso/erro visíveis; optimistic UI só com rollback claro (`ui-states-pass`).
3. **Sem dead-end** — empty, erro e telas terminais oferecem próximo passo.
4. **Papéis** — controles perigosos ou de admin não se misturam com ações cotidianas sem contexto.
5. **Interruptível** — falha de rede não engole o contexto (lista some → error + retry).
6. **Densidade certa** — informação que a tarefa precisa; sem painel de métricas se o job é “fazer a coisa”.

## Método

1. Nomeie o fluxo em uma frase (“criar conta e chegar na home”, “concluir item da lista”).
2. Conte passos/toques no caminho feliz no viewport principal do produto (muitas vezes mobile).
3. Liste fricções (modal extra, confirmação inútil, label ambígua, navegação confusa).
4. Corrija copy (`ui-copy`) e layout (`mobile-first-pass` / `spacing-rhythm`) só no que bloqueia o fluxo.

## Saída

```
Fluxo: …
Passos (feliz): N
Fricções: …
Mudanças feitas / propostas: …
Veredito: fluido | ainda atrita em …
```

Compose com `visual-direction` (um job por tela) e `ui-states-pass`.

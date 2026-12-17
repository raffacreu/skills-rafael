---
name: ticket-resolve
description: Executar o resultado aprovado de pr-review ou issue-triage — um ticket por vez até commit testado e, se pedido, merge/fechamento. Use depois da auditoria quando o usuário disser para corrigir, implementar ou concluir.
---

# Ticket Resolve

Esta skill é a **fase de execução**. Não reabra o julgamento da auditoria e não faça mudanças que a auditoria não aprovou.

## Pré-condições

1. Existe um relatório de `pr-review` e/ou `issue-triage` nesta conversa com decisões claras.
2. O usuário aprovou a execução (“pode fazer”, “resolve”, ou regra permanente confiável no projeto).
3. Só ignore tickets que a auditoria marcou como bloqueio verdadeiro (malicioso, WIP declarado, decisão só humana, dependência externa inacessível).

Se faltar auditoria, pare e rode `pr-review` / `issue-triage` primeiro.

## Estratégia de branch

Antes de gravar qualquer coisa, detecte a política do projeto (arquivo canônico > default `main`/`master` > splits `release/*`). “Mainline” = o branch de onde o fluxo de release realmente lê.

## Loop por ticket

Para cada ticket aprovado, nesta ordem:

1. **Isolar** — branch ou worktree limpa a partir da base correta; não misture tickets.
2. **Implementar o mínimo** — só o escopo aprovado; sem refactors oportunistas.
3. **Teste que falha primeiro** — quando for bug/comportamento; depois o fix.
4. **Rodar a suíte relevante** — testes focados + lint/format do projeto.
5. **Docs** — README, changelog, migração se o comportamento mudou.
6. **Commit claro** — mensagem que diga o porquê; um ticket por commit ou série linear óbvia.
7. **Só então** push/merge/close se o usuário pediu ações remotas e a política do ambiente permitir.

## Qualidade na execução

- Achados `[SHOULD-FIX]` da auditoria entram neste loop; não “economize” pulando polimento.
- Se algo novo parecer `[BLOCKING]` (segurança, destruição de dados), pare e reporte — não force o merge.
- Preserve mudanças locais alheias ao ticket.

## Encerramento

Liste o que entrou, SHAs, testes rodados, o que ficou de fora e por quê. Sugira `verify-before-done` se o lote foi grande ou arriscado.

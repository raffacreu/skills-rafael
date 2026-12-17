---
name: verify-before-done
description: Montar e executar um plano de verificação antes de declarar uma tarefa pronta — testes, checks manuais, regressões e evidência. Use quando o usuário pedir para validar, smoke-testar ou confirmar que o trabalho está completo.
---

# Verify Before Done

“Pronto” sem evidência não conta. Esta skill força um plano curto de verificação alinhado ao risco da mudança.

## Quando disparar

- Antes de pedir review/merge
- Depois de um lote de `ticket-resolve`
- Quando a tarefa tocou auth, dados, migrations ou APIs públicas

## Passos

1. **Resuma a mudança** em 3–5 bullets (comportamento novo/alterado).
2. **Liste riscos** (o que quebraria se estivesse errado).
3. **Plano de verificação** (do barato ao caro):
   - testes automatizados já existentes que devem cobrir o caso;
   - testes novos necessários (nomeie o caso);
   - comando(s) exatos do projeto (`npm test`, `cargo test`, `pytest`, etc.);
   - checagem manual mínima se UI/fluxo não tiver e2e.
4. **Execute** o plano; capture resultados (pass/fail, não só “ok”).
5. **Gaps** — o que não deu para verificar e o impacto.

## Regras

- Prefira um teste que falharia sem o fix a uma demonstração só feliz.
- Não marque completo se `[BLOCKING]` de `security-pass` ou `pr-review` ainda estiver aberto.
- Se CI existir e for acessível, confira o status do branch/PR além do local.

## Saída

```
Mudança: …
Verificado: …
Falhou / flaky: …
Não verificado: …
Veredito: pronto | quase (faltam X) | não pronto
```

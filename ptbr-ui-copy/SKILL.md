---
name: ptbr-ui-copy
description: Revisar e escrever copy de UI em português brasileiro natural; código, commits e docs técnicos permanecem em inglês. Use em labels, empty states, erros, botões e microcopy do casa-rotinas.
---

# PT-BR UI Copy

Contrato do `casa-rotinas`: **UI em pt-BR**; código, identificadores, comentários, migrations, commits e docs de engenharia em **inglês**.

## Regras

1. **Natural, curto, direto** — tom de app doméstico para casal, não corporativo nem “assistente de IA”.
2. **Consistência** — mesmos verbos para as mesmas ações (`Concluir` / `Pular` / `Reabrir`; `Marcar` / `Desmarcar` em compras).
3. **Empty e erro** — diga o que fazer a seguir (`Criar tarefa`, `Tentar novamente`), não jargão técnico.
4. **Não misture** inglês na UI (`Settings` → `Ajustes`; `Submit` → rótulo da ação real).
5. **Não traduza** nomes de código, rotas de API, nem mensagens de commit.

## Tom a evitar

- “Ops! Algo deu errado no nosso lado 😔” (genérico de SaaS)
- Gerundismo vazio (“Estamos processando sua solicitação…”)
- Tradução literal (`Salvar alterações` em todo lugar quando “Salvar” basta)
- Emojis decorativos em botões/labels (salvo se o produto já usar de forma consistente)

## Método

1. Extraia strings visíveis tocadas pelo diff (botões, títulos, empty, error, `aria-label`).
2. Reescreva em pt-BR; mantenha tamanho adequado a mobile (sem parágrafos em botão).
3. Alinhe plural/gênero quando fizer diferença (“1 item” / “N itens”).
4. `aria-label` também em pt-BR.

## Saída

Tabela curta: **antes → depois** (só o que mudou) + lista do que ficou de propósito em inglês (código).

Compose com `ui-states-pass` e `household-flow-ux`.

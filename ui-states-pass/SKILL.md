---
name: ui-states-pass
description: Garantir empty, loading e error em cada lista/tela tocada, com próxima ação útil no vazio. Use ao criar views, antes do DoD de milestone ou quando citar R14 / estados vazios.
---

# UI States Pass

Alinhado a **R14** do `casa-rotinas`: toda list view trata **empty**, **loading** e **error**. Empty state tem **próxima ação**, não só “nada aqui”.

## Estados obrigatórios

| Estado | O que mostrar | Exemplo de ação |
| --- | --- | --- |
| Loading | Placeholder estável (skeleton ou texto “Carregando…”) sem layout jump severo | — |
| Empty | Mensagem curta em pt-BR + CTA | “Criar primeira tarefa”, “Nova lista” |
| Error | O que falhou em linguagem humana + como tentar de novo | “Tentar novamente” / voltar |
| Happy | Dados reais; não esconda o empty path no código | — |

Também considere, quando couber: **sucesso** após mutação (toast/feedback discreto) e **parcial** (filtro sem resultados ≠ empty global).

## Método

1. Para cada tela/componente de lista no escopo, confirme os três caminhos no código (branches explícitos, não “some o spinner e fica em branco”).
2. Copy do empty/error em **pt-BR** natural (`ptbr-ui-copy` se precisar polir).
3. Empty aponta para a ação do produto (criar item, convidar membro, limpar filtro) — nunca culpe o usuário.
4. Error **não** vaza stack/SQL; use `detail` amigável da API (`problem+json`) ou mensagem genérica + retry.
5. Loading não bloqueia a chrome inteira se só uma região carrega (nav continua utilizável).

## Anti-padrões

- Tela em branco enquanto `fetch` roda
- Empty só com ícone decorativo e zero CTA
- Error = `console.error` sem UI
- Snapshot/fixture só do happy path sem cobrir empty em teste quando a lógica for pura

## Saída

Checklist por tela:

- [ ] loading
- [ ] empty + CTA
- [ ] error + retry/volta
- [ ] happy

Veredito: **passa** / **falta X**.

Compose com `mobile-first-pass` e `household-flow-ux` (fluxos sem dead-end).

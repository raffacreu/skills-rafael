---
name: household-flow-ux
description: Revisar fluxos do app doméstico no celular — Today, concluir/pular, compras, convite — poucos toques, feedback claro, sem dead-ends. Use ao mexer em jornadas principais do casal ou UX de rotina.
---

# Household Flow UX

`casa-rotinas` é app de rotina para **duas pessoas no telefone**, na LAN de casa — não dashboard analítico.

## Fluxos prioritários

| Fluxo | Sucesso |
| --- | --- |
| Today | Ver atrasadas / hoje / próximos; concluir com feedback; pular com motivo sem labirinto |
| Tarefas | Criar/editar recorrência sem terror de formulário; voltar ao Today fácil |
| Compras | Quick-add, marcar item, ver “no carrinho”, arquivar — utilizável com uma mão |
| Convite / setup / senha | Caminho óbvio; tokens/senhas temporárias mostrados **uma vez**, com copy clara |
| Estoque (se no escopo) | Consumir/ajustar sem tela de “ERP” |

## Critérios

1. **Poucos toques** até a ação principal do dia (concluir chore, marcar item).
2. **Feedback imediato** — optimistic ok se houver rollback/erro visível (`ui-states-pass`).
3. **Sem dead-end** — toda tela vazia ou terminal oferece próximo passo.
4. **Dois membros** — ações de dono vs membro não confundem; não exponha controles perigosos sem contexto.
5. **Interruptível** — falha de rede/API não engole o contexto (lista some → error+retry).
6. **Densidade certa** — informação de rotina (o quê / quando / quem), não cards de métrica.

## Método

1. Nomeie o fluxo sob teste em uma frase (“marcar compra na lista aberta”).
2. Conte toques no caminho feliz a 375px; se > ~3–4 até a ação primária, simplifique.
3. Liste fricções (modal extra, confirmação inútil, label ambígua).
4. Corrija copy (`ptbr-ui-copy`) e layout (`mobile-first-pass` / `spacing-rhythm`) só no que bloqueia o fluxo.

## Saída

```
Fluxo: …
Toques (feliz): N
Fricções: …
Mudanças feitas / propostas: …
Veredito: fluido | ainda atrita em …
```

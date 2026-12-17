---
name: ui-states-pass
description: Garantir empty, loading e error em cada lista/tela tocada, com próxima ação útil no vazio. Use ao criar views ou antes de declarar a UI pronta.
---

# UI States Pass

Toda list view / tela de dados trata **empty**, **loading** e **error**. Empty state tem **próxima ação**, não só “nada aqui”.

## Estados obrigatórios

| Estado | O que mostrar | Exemplo de ação |
| --- | --- | --- |
| Loading | Placeholder estável sem layout jump severo | — |
| Empty | Mensagem curta no idioma da UI + CTA | “Criar o primeiro…”, “Nova lista” |
| Error | Linguagem humana + como tentar de novo | “Tentar novamente” / voltar |
| Happy | Dados reais; empty path existe no código | — |

Também: **sucesso** após mutação quando fizer falta; **filtro sem resultados** ≠ empty global.

## Método

1. Para cada tela/lista no escopo, confirme os três caminhos no código.
2. Copy de empty/error via `ui-copy` (idioma do produto).
3. Empty aponta para a ação do produto — não culpa o usuário.
4. Error não vaza stack/SQL; use o formato de erro da API do projeto + retry.
5. Loading regional quando só uma parte da página carrega.

## Anti-padrões

- Tela em branco durante fetch
- Empty só com ícone e zero CTA
- Error só no `console`
- Testes só do happy path quando a lógica de estado for pura e barata de cobrir

## Saída

Checklist por tela: loading · empty+CTA · error+retry · happy → **passa** / **falta X**.

Compose com `mobile-first-pass` e `product-flow-ux`.

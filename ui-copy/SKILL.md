---
name: ui-copy
description: Revisar e escrever microcopy de UI no idioma do produto — natural, curto, consistente; código e commits seguem a convenção do repo (em geral inglês). Use em labels, empty states, erros, botões e aria-labels.
---

# UI Copy

Ajuste strings **visíveis** ao idioma e tom do produto. Identificadores, commits e docs de engenharia seguem a regra do repositório (muitos projetos: UI localizada, código em inglês).

## Regras

1. **Natural, curto, direto** — tom do domínio (utilitário, B2B, consumer), não “assistente de IA”.
2. **Consistência** — mesmos verbos para as mesmas ações em todo o app.
3. **Empty e erro** — diga o próximo passo (`Criar…`, `Tentar novamente`), não jargão técnico.
4. **Não misture idiomas** na UI sem motivo; não deixe `Submit`/`Settings` se o resto está noutro idioma.
5. **Não traduza** nomes de código, rotas de API nem mensagens de commit.

## Tom a evitar

- “Ops! Algo deu errado do nosso lado 😔” genérico de SaaS
- Gerundismo vazio (“Estamos processando sua solicitação…”)
- Tradução literal prolixa quando uma palavra basta
- Emojis decorativos em chrome (salvo padrão já estabelecido do produto)

## Método

1. Extraia strings tocadas pelo diff (botões, títulos, empty, error, `aria-label`).
2. Reescreva no **idioma da UI do projeto**; tamanho adequado a mobile.
3. Plural/gênero quando o idioma exigir.
4. `aria-label` no mesmo idioma da UI.

## Saída

Tabela **antes → depois** + o que permanece em inglês de propósito (código).

Compose com `ui-states-pass` e `product-flow-ux`.

> Exemplo: num app pt-BR, esta skill produz português brasileiro; noutro locale, o mesmo método com o idioma do produto.

---
name: security-pass
description: Passagem estruturada de superfície de risco em código ou PRs — auth, inputs, secrets, dependências e exposição de dados. Use ao pedir revisão de segurança, checklist de risco ou antes de expor uma feature.
---

# Security Pass

Objetivo: achar problemas de segurança **acionáveis** sem transformar a sessão em auditoria formal completa. Complementa `pr-review`; não a substitui em PRs de contribuidores externos.

## Escopo típico

- Diff de um PR ou branch
- Feature nova que toca auth, upload, pagamentos, PII, admin
- Dependência nova ou script de build

## Checklist (varie conforme a stack)

1. **Confiança e auth** — checagens no servidor; IDs não adivinháveis; sessão/cookie com flags adequadas.
2. **Entrada** — validação/escape em queries, templates, shell, paths; desserialização de tipos esperados.
3. **Segredos** — nada em logs, URLs, fixtures commitadas, mensagens de erro verbosas.
4. **Dados** — PII mínima; exports e deletes conscientes; multi-tenant com filtro de dono.
5. **Supply-chain** — lockfile consistente; postinstall suspeito; URLs de download sem pin.
6. **Superfície nova** — rotas, webhooks, CORS, uploads, SSRF via URLs de usuário.

## Método

1. Mapeie a superfície (rotas, jobs, scripts) em poucas frases.
2. Percorra o checklist só onde o diff/feature toca.
3. Classifique: `[BLOCKING]`, `[SHOULD-FIX]`, `[INFO]`.
4. Para cada blocking/should-fix: arquivo, cenário de abuso em uma linha, mitigação mínima sugerida.

## O que não fazer

- Não publicar PoC explorável em issue pública.
- Não pedir nem ecoar secrets reais.
- Não “passar” por falta de tempo: diga o que não foi coberto.

## Saída

Tabela curta de achados + veredito: **ok relativo ao escopo**, **ajustar antes**, ou **bloquear**. Se houver ajustes de código aprovados, encaminhe para `ticket-resolve`.

---
name: project-bootstrap
description: Checklist ao criar ou ligar um projeto novo às skills pessoais — estrutura, AGENTS/regras, ligação do repo de skills, secrets e primeiro fluxo de verificação. Use ao iniciar um repositório ou configurar o ambiente do agente.
---

# Project Bootstrap

Use no começo de um produto ou ao plugar o repo `skills-rafael` numa máquina nova. Não inventa stack: segue o que o usuário já escolheu.

## Checklist

### 1. Repositório do produto

- [ ] Git iniciado, branch default clara (`main`)
- [ ] `.gitignore` adequado à stack
- [ ] README com como rodar localmente
- [ ] Comando de teste documentado (mesmo que ainda falho/vazio)

### 2. Instruções para o agente

- [ ] `AGENTS.md` ou regras do Cursor com: stack, como testar, o que nunca fazer (deploy, secrets)
- [ ] Sem duplicar playbooks longos — aponte para skills do repo mestre

### 3. Ligação das skills

- [ ] Clone/atualize `skills-rafael` em path estável
- [ ] Symlinks (ou path do Cursor) para as skills desejadas
- [ ] Confirme num chat novo que `pr-review` / `verify-before-done` são reconhecíveis

### 4. Segredos e ambiente

- [ ] Nada de token em arquivo versionado
- [ ] `.env.example` sem valores reais, se aplicável
- [ ] Documente quais variáveis o app precisa (nomes só)

### 5. Primeiro fluxo feliz

- [ ] Rodar o comando de teste/lint uma vez
- [ ] Definir como abrir PR e o que a CI deve checar
- [ ] Combinar: mudanças externas passam por `pr-review` antes de merge

## Saída

Lista do que foi feito, o que ficou pendente (com dono: você vs. usuário), e o path do repo de skills em uso nesta máquina.

## Não fazer

- Não copiar o texto das skills para dentro do projeto “para garantir”.
- Não tornar o repo de skills público sem decisão explícita do usuário.
- Não instalar ferramentas globais sem perguntar se o ambiente é compartilhado.

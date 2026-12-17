# skills-rafael

Repositório mestre de **Agent Skills** de Rafael dos Santos Rocha.

Cada pasta é uma skill com um `SKILL.md`. O objetivo é versionar playbooks reutilizáveis (auditoria de PR, triage de issues, verificação antes de “pronto”, etc.) e ligá-los aos harnesses (Cursor, Claude Code, Codex, …) via path ou symlink — sem copiar o texto para cada projeto.

> Inspirado na ideia de um repo pessoal único (como o `my-skills` público de referência), com conteúdo **original**. Não reutilize skills de terceiros verbatim: elas carregam paths, ferramentas e pressupostos de outra pessoa.

## Layout

```
skills-rafael/
  pr-review/              # revisar PRs com ceticismo
  issue-triage/           # validar issues antes de implementar
  ticket-resolve/         # executar o que a auditoria aprovou
  security-pass/          # passagem rápida de superfície de risco
  verify-before-done/     # plano de verificação antes de declarar pronto
  project-bootstrap/      # checklist ao criar/ligar um projeto novo
```

## Uso com Cursor / Agent Skills

1. Clone este repo em um path estável (ex.: `~/Projects/skills-rafael`).
2. Exponha as skills ao Cursor:
   - **Usuário:** symlinks em `~/.cursor/skills/<nome>` → pastas deste repo; ou
   - **Projeto:** symlinks seletivos em `.cursor/skills/` só do que aquele produto precisa.
3. Em um chat novo, invoque pelo nome (`pr-review`, `issue-triage`, …) ou descreva a tarefa coberta pela `description` do frontmatter.
4. Reinicie sessões abertas após adicionar ou renomear skills.

Script rápido de link (ajuste os destinos):

```bash
REPO="$HOME/Projects/skills-rafael"
for skill in "$REPO"/*/; do
  name=$(basename "$skill")
  [[ -f "$skill/SKILL.md" ]] || continue
  mkdir -p "$HOME/.cursor/skills"
  ln -sfn "$skill" "$HOME/.cursor/skills/$name"
done
```

Detalhes e fluxos de atualização: veja a documentação do Project Skills-rafael (`docs/meu-repositorio-skills.md`).

## Adicionar uma skill

```bash
mkdir nova-skill
# escreva nova-skill/SKILL.md com frontmatter name + description
git add nova-skill && git commit -m "skill: adiciona nova-skill"
# recrie o symlink nos destinos do harness
```

## Privacidade

Prefira manter este repositório **privado**. Evite commits de `.env`, tokens, PDFs de avaliação e dumps de sessão (já cobertos pelo `.gitignore`).

## Licença de uso

Conteúdo pessoal. Use e adapte nas suas máquinas; não assuma que paths ou comandos batem com o ambiente de outra pessoa.

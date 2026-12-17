# skills-rafael

Repositório mestre de **Agent Skills** de [@raffacreu](https://github.com/raffacreu) — **genérico para qualquer projeto**.

Cada pasta é uma skill com um `SKILL.md`. Ligue aos harnesses (Cursor, Claude Code, Codex, …) via path ou symlink. Regras específicas de um app (stack, DoD, tenancy) ficam no `AGENTS.md` / regras daquele repositório; estas skills são playbooks reutilizáveis.

> Conteúdo **original**. Skills de terceiros são inspiração, não cópia verbatim.

## Skills

### Qualidade & manutenção

| Skill | Uso |
| --- | --- |
| `pr-review` | Revisar PRs com ceticismo (sem merge na avaliação) |
| `issue-triage` | Validar issues antes de implementar |
| `ticket-resolve` | Executar o que a auditoria aprovou |
| `security-pass` | Checklist rápido auth/tenancy/secrets |
| `verify-before-done` | Evidência antes de declarar “pronto” |
| `project-bootstrap` | Ligar skills / projeto novo |

### UI (qualquer stack — siga o contrato do projeto)

| Skill | Uso |
| --- | --- |
| `mobile-first-pass` | Viewport estreito → desktop; targets de toque |
| `ui-states-pass` | empty / loading / error + CTA |
| `a11y-pass` | labels, aria-label, foco/Esc em modal |
| `ui-copy` | Microcopy no idioma do produto |
| `ui-slice` | Fatia vertical de UI alinhada às convenções do repo |
| `product-flow-ux` | Jornadas: poucos passos, sem dead-ends |

### Craft visual (produto ou promo)

| Skill | Uso |
| --- | --- |
| `anti-ai-ui` | Evitar clichês de “UI de IA” |
| `visual-direction` | Hierarquia, composição, um job por seção |
| `typography-color` | Tipo, contraste, accent |
| `spacing-rhythm` | Escala de espaço e ritmo |
| `layout-flex` | Flex/grid, overflow, min/max, colapso |

**Compose tip:** `ui-slice` + `mobile-first-pass` + `ui-states-pass` + `a11y-pass` + `ui-copy`; no fim `verify-before-done`. Craft: `anti-ai-ui` → `visual-direction` → `typography-color` → `spacing-rhythm` → `layout-flex`.

## Uso com Cursor / Agent Skills

1. Clone em path estável (ex.: `~/Projects/skills-rafael`).
2. Symlinks em `~/.cursor/skills/<nome>` (ou subset no `.cursor/skills/` do app).
3. Invoque pelo nome no chat; reinicie sessão após adicionar skills.

```bash
REPO="$HOME/Projects/skills-rafael"
for skill in "$REPO"/*/; do
  name=$(basename "$skill")
  [[ -f "$skill/SKILL.md" ]] || continue
  mkdir -p "$HOME/.cursor/skills"
  ln -sfn "$skill" "$HOME/.cursor/skills/$name"
done
```

Docs do Project: sob `/cursor/stores/self/docs/` (ex. `meu-repositorio-skills.md`, `skills-ui-ux.md`).

## Adicionar uma skill

```bash
mkdir nova-skill
# escreva nova-skill/SKILL.md (frontmatter name + description)
git add nova-skill && git commit -m "skill: adiciona nova-skill"
```

## Privacidade

Prefira repo **privado**. `.gitignore` bloqueia secrets, binários e caches.

## Licença de uso

Conteúdo pessoal. Adapte paths e ferramentas ao seu ambiente.

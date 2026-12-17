# skills-rafael

Repositório mestre de **Agent Skills** de Rafael dos Santos Rocha.

Cada pasta é uma skill com um `SKILL.md`. O objetivo é versionar playbooks reutilizáveis e ligá-los aos harnesses (Cursor, Claude Code, Codex, …) via path ou symlink — sem copiar o texto para cada projeto.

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

### UI — casa-rotinas (SvelteKit, pt-BR, R14–R16)

| Skill | Uso |
| --- | --- |
| `mobile-first-pass` | 375px → 1280px, targets ≥ 44px |
| `ui-states-pass` | empty / loading / error + CTA |
| `a11y-casa` | labels, aria-label, foco em modal, Esc |
| `ptbr-ui-copy` | Microcopy pt-BR; código em inglês |
| `svelte-ui-slice` | Fatia UI no padrão do repo (runes, lib/api, Tailwind) |
| `household-flow-ux` | Fluxos do casal no celular (Today, compras, …) |

### Craft visual (composable; produto ou promo)

| Skill | Uso |
| --- | --- |
| `anti-ai-ui` | Evitar clichês de “UI de IA” |
| `visual-direction` | Hierarquia, composição, um job por seção |
| `typography-color` | Tipo, contraste, accent |
| `spacing-rhythm` | Escala de espaço e ritmo |
| `layout-flex` | Flex/grid, overflow, min/max, colapso |

**Compose tip (casa-rotinas):** `svelte-ui-slice` + `mobile-first-pass` + `ui-states-pass` + `a11y-casa` + `ptbr-ui-copy`; no fim `verify-before-done`. Para visual: `anti-ai-ui` → `visual-direction` → `typography-color` → `spacing-rhythm` → `layout-flex`.

## Uso com Cursor / Agent Skills

1. Clone em path estável (ex.: `~/Projects/skills-rafael`).
2. Symlinks em `~/.cursor/skills/<nome>` (ou só as skills do projeto em `.cursor/skills/`).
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

Docs do Project: `docs/meu-repositorio-skills.md`, `docs/skills-ui-ux.md`.

## Adicionar uma skill

```bash
mkdir nova-skill
# escreva nova-skill/SKILL.md (frontmatter name + description)
git add nova-skill && git commit -m "skill: adiciona nova-skill"
# recrie symlink nos harnesses
```

## Privacidade

Prefira repo **privado**. `.gitignore` bloqueia secrets, binários e caches.

## Licença de uso

Conteúdo pessoal. Adapte paths e ferramentas ao seu ambiente.

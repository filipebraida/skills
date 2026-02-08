# AI Skills

A collection of skills for AI coding assistants (Openocode, Claude Code, Cursor, etc.).

## Available Skills

| Skill | Description |
|-------|-------------|
| `adonisjs` | Build AdonisJS 6 features from scratch through production. Full lifecycle - build, debug, test, optimize, refactor. |
| `inertia-adonisjs` | Build AdonisJS 6 + Inertia.js (React) applications. Full lifecycle - setup, pages, forms, shared data, debugging. |
| `shadcn-ui` | Build production-ready React UIs with shadcn/ui components. Covers forms, tables, theming, and animations. |

## Installation

Install skills using the [skills CLI](https://github.com/vercel-labs/skills):

```bash
# Install the CLI
npx skills

# List available skills in this repo
npx skills add filipebraida/skills --list

# Install all skills globally
npx skills add filipebraida/skills --global --all

# Install a specific skill
npx skills add filipebraida/skills --skill adonisjs

# Install to a specific agent
npx skills add filipebraida/skills --agent claude-code
```

### Installation Options

| Flag | Description |
|------|-------------|
| `-g, --global` | Install to user directory (`~/[agent]/skills/`) instead of project |
| `-a, --agent` | Target specific agent (e.g., `claude-code`, `cursor`) |
| `-s, --skill` | Install specific skill by name (use `*` for all) |
| `-l, --list` | List available skills without installing |
| `-y, --yes` | Skip confirmation prompts |
| `--all` | Install all skills to all agents |

### Installation Scope

- **Project** (default): Installs to `./[agent]/skills/` - shared with your team via version control
- **Global** (`-g` flag): Installs to `~/[agent]/skills/` - available across all your projects

### References

Original repository: https://github.com/faqndo97/ai-skills

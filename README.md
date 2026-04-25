# Matouš Toolkit — Claude Code Plugin

Opinionated Claude Code customizations pro Next.js + Supabase + Vercel stack a PPC marketing workflow. Bundle of generic-enough-to-share commands, subagents, output styles, a rules.

**NOT included** (intentionally personal): JARVIS workflow, project-specific commands (Volnio/Olivio copywriters), PPC client onboarding, memory.

## Co je v plugin

### 4 subagents
- **`vercel-debugger`** — diagnose padajících Vercel Preview/Production deployů, expert na Next.js + Supabase env var scope problémy
- **`brand-enforcer`** — review content proti brand docs, detekuje off-brand barvy / typografie / zakázaná slova
- **`ppc-analyst`** — analyzuje Google Ads / Meta / Sklik kampaně proti benchmark, generuje testable hypotheses
- **`content-reviewer`** — voice checklist na drafty, detekuje AI-like output

### 7 slash commands
- **`/plan-feature [popis]`** — strukturovaný plán před kódováním
- **`/deploy-check`** — pre-deploy checklist pro Next.js/Vercel
- **`/review-diff`** — detailní review staged changes / last commit
- **`/cleanup`** — najdi dead code, unused imports, stale TODOs
- **`/env-check`** — diff Vercel Preview vs Production env vars
- **`/update-memory`** — review session a zapiš learnings do paměti
- **`/research [topic]`** — firecrawl + context7 + WebSearch combined

### 2 output styles
- **`concise`** — terse responses, no preamble, no trailing summary
- **`tdd-strict`** — RED → GREEN → REFACTOR povinně

### 3 path-specific rules
- **`vercel-nextjs.md`** — Vercel Preview gotchas, build-sensitive change detection
- **`supabase.md`** — Supabase SSR patterns, RLS, migrations conventions
- **`typescript-tests.md`** — Vitest + Playwright konvence, no DB mocking

## Install

### Option A: Marketplace (recommended)

```bash
# In Claude Code session:
/plugin marketplace add marketingmatous-ai/matous-toolkit-plugin
/plugin install matous-toolkit
```

### Option B: Manual

Klonuj a nasym linkuj do `~/.claude/`:

```bash
git clone https://github.com/marketingmatous-ai/matous-toolkit-plugin.git ~/matous-toolkit-plugin
cd ~/matous-toolkit-plugin

# Přidej obsah do ~/.claude/ (nepřepiš existing):
for dir in commands agents output-styles rules; do
  for file in $dir/*.md; do
    target="$HOME/.claude/$dir/$(basename $file)"
    [ -e "$target" ] || cp "$file" "$target"
  done
done
```

## Usage examples

### Vercel Preview crash diagnosis

V Claude Code session když ti padá deploy:

> *"Use vercel-debugger to diagnose latest preview deploy on https://volnio-app-abc123.vercel.app"*

Subagent (read-only) sebere build logs, porovná Preview vs Production env vars, najde root cause + suggested fix.

### Pre-deploy

```
/deploy-check
```

Spustí: tsc clean check, build simulation s prázdnými env vars, vercel env diff, scan recently changed files na anti-patterns.

### Concise mode pro quick tasky

```
/output-style
# vyber concise
```

Claude přepne na terse responses (~40 slov max), bez preambl/summary. `/output-style default` vrátí.

### TDD lock pro bugfix

```
/output-style
# vyber tdd-strict
```

Claude refuse to write production code without failing test first.

### Research

```
/research Next.js 16 App Router caching changes
```

Combined firecrawl + context7 (docs) + WebSearch s structured output.

## Co plugin **nezahrnuje**

- **JARVIS workflow** — personal knowledge vault setup, viz `~/JARVIS/` (private)
- **Project-specific copywriters** (volnio-copywriter, olivio-copywriter) — brand-tied
- **PPC klient onboarding** — agency-specific
- **Memory / learning logs** — personal context

Tyto věci stay v `~/.claude/` per user.

## Compatibility

- Claude Code (terminal CLI)
- Tested s Sonnet 4.6 + Opus 4.7

## Development

Plugin žije v separátním repu pro version control + sharing. Lokální `~/.claude/` files zůstávají autoritativní pro user — plugin se manuálně synchronizuje.

Hot reload skript pro vývoj:
```bash
~/Documents/matous-toolkit-plugin/scripts/sync-from-claude-config.sh
```
(TODO: vytvořit, pokud bude často iterováno)

## License

MIT — fork, adapt, share.

## Contact

Matouš Nový · marketing.matous@gmail.com

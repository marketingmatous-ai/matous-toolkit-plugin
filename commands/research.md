---
description: Research a topic via firecrawl (web) + context7 (library docs) + web search. Returns structured report.
argument-hint: [topic / question]
---

Research téma: **$ARGUMENTS**

## Process

### Krok 1: Klasifikuj research type

Z dotazu odvod, jaký typ research user chce:

- **Library / SDK / framework docs** (např. "Next.js App Router caching", "Stripe webhooks v3", "Supabase RLS policies") → **context7**
- **Current events / news / market analysis** (např. "AI coding trends 2026", "Czech B2B SaaS pricing") → **firecrawl + WebSearch**
- **Specific URL deep dive** (např. "co je v https://...") → **firecrawl_scrape**
- **Competitor analysis / company info** (např. "Volnio competitors v ČR", "Olivio market positioning") → **firecrawl + WebSearch**
- **Mixed** (např. "Best practices pro Next.js App Router + co se píše na Twitter") → použij oba

### Krok 2: Plan queries

**Pro library docs (context7):**
1. `mcp__plugin_context7_context7__resolve-library-id` — najdi knihovnu
2. `mcp__plugin_context7_context7__query-docs` — query specifický topic

**Pro web research (firecrawl):**
- `firecrawl_search` — keyword search across web
- `firecrawl_scrape` — single URL
- `firecrawl_extract` — structured data z multiple URLs
- `firecrawl_news` — recent news only
- `firecrawl_research` — deep research mode (multi-source synthesis)

**Pro general WebSearch:**
- Použij když firecrawl není ideál (rychlé fact check)

### Krok 3: Execute

Spusť 2-4 queries paralelně (kde to dává smysl). Žádný over-engineering — quality > volume.

**Příklady:**

User: *"Research Next.js 16 App Router caching changes"*
→ context7 resolve-library-id "Next.js" → query-docs "App Router caching changes v16"
→ Skipping firecrawl (nepotřebuju news, jen docs)

User: *"Co dělají CZE PPC agentury jinak než globální"*
→ firecrawl_search "Czech PPC agency 2026"
→ WebSearch "PPC agentura Česká republika novinky"
→ firecrawl_scrape top 3 results

User: *"Volnio competitor — analyzuj fakturoid.cz"*
→ firecrawl_scrape "https://fakturoid.cz/"
→ firecrawl_extract — features, pricing, positioning
→ WebSearch "fakturoid recenze 2026"

### Krok 4: Synthesize

Output formát:

```markdown
## Research: $ARGUMENTS

### TL;DR (3 věty max)

[Klíčový insight + akční implication.]

### Findings

#### [Sub-topic 1]
[Synthesized info, citing source.]
**Source:** [link / library-id]

#### [Sub-topic 2]
[...]

### Implications pro Matouše

[1-3 konkrétní akce / rozhodnutí podle nálezů. Specific to user's projekty (Volnio / Olivio / PPC).]

### Open questions

[Co research neodpověděl, kde potřeba další dig.]

### Sources

- [Source 1 — title + URL]
- [Source 2 — library/version]
- [...]
```

### Krok 5: JARVIS integration (volitelně)

Pokud research odhalí pattern / insight worth keeping → navrhuj capture do JARVIS:

> *"Tohle by stálo za capture v `~/JARVIS/01-CAPTURES/...`. Zapsat?"*

Pokud user souhlasí: vytvoř capture s frontmatter (tags, source: research session date, link na sources).

## Pravidla

- **Quality > volume.** 3 dobré sources > 15 mediocre.
- **Cite vždy.** Žádný claim bez source link nebo doc ref.
- **Recency matters.** Pro news: filter last 6-12 měsíců. Pro docs: latest version.
- **Czech context first** pokud user-relevant (PPC, marketing, B2B SaaS) — globální kontext jen pokud add value.
- **Říkej "nevím"** pokud research nedosáhne konkluze. Lepší než halucinovat.
- **Time-box.** Pokud >5 minutes research, dej průběžný update: *"Hledám zatím v X, Y, Z. Mám partial — chceš pokračovat hlouběji nebo vrátit teď?"*

## Edge cases

- **Topic vague** ("research o marketingu"). → ptej se: *"Konkrétně co? Trend, nástroj, channel, kompetitor, knowledge gap?"*
- **Topic má sensitive aspects** (legal, medical, financial advice). → research, ale add disclaimer: *"Pro [topic] doporučuju verifyovat s [lawyer / financial advisor / etc.] před akcí."*
- **Library má víc verzí v context7** → ptej se user na konkrétní version, nebo defaultuj na latest stable.
- **Firecrawl returns paywalled content** → fall back na WebSearch + summary z public excerpts.

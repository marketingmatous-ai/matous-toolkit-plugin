---
description: Pre-deploy checklist pro Next.js/Vercel projekty
---

Spusť pre-deploy kontrolu. Výstup jako tabulka ✅/❌/⚠️ + konkrétní akce.

## 1. TypeScript clean
```bash
npx tsc --noEmit
```

## 2. Build simulation (Preview env — prázdné Supabase/DB env vars)
```bash
NEXT_PUBLIC_SUPABASE_URL= NEXT_PUBLIC_SUPABASE_ANON_KEY= npm run build
```
Pokud padá s prázdnými env → **Preview deploy padne taky.**

## 3. Env vars diff (Preview vs Production)
```bash
vercel env ls preview
vercel env ls production
```
Vypiš rozdíl — co je jen v Production.

## 4. Static scan recently changed files
Spusť `git diff --name-only HEAD~5` a v těch souborech najdi:
- `process.env.X!` (non-null assertions) — FAIL
- `createClient()` / `new Database()` na module top-level nebo v component body — FAIL
- Chybějící type guards na optional env vars — WARN

## 5. Build-sensitive changes check
Byly změněny tyto soubory?
- `next.config.*`
- `package.json` (new deps)
- `middleware.ts`
- Route groups `(...)`
- Nová `export const dynamic / revalidate`
- Nová `"use client"` / `"use server"` boundary

Pokud ano → full `npm run build` před pushem.

---

Report findings. NEMĚŇ kód bez explicit approval.

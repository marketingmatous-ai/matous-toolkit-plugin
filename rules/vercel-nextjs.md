---
paths: ["**/*.{ts,tsx,js,jsx}", "**/next.config.*", "**/middleware.ts", "**/vercel.json"]
description: Vercel Preview deploy gotchas pro Next.js projekty
---

# Vercel Preview deploys — diagnóza a prevence

## Lesson learned (2026-04-19)

Pokud první push z feature branch vyhodí chybu o chybějících env varech
(Supabase, databáze, API klíče), problém téměř jistě NENÍ v kódu — Vercel
Preview má jiné (chudší) env vars než Production.

## Diagnóza padajícího Vercel deploy

1. **Ověř, co opravdu padá.** `vercel inspect --logs <url>` → hledej první
   `level: error` (typicky na konci). Ignoruj sourcemap upload + warnings.
2. **Porovnej state Preview vs Production.** Pokud main jede a feature branch
   padá → env/konfigurace, ne kód.
3. **Vypiš Preview env vars:** `vercel env ls preview`. Porovnej s Production.
   Scoping problém je zjevný — secret typicky má jen Production.
4. **Uživatel musí doplnit env vars** do Preview v Vercel dashboardu
   (Settings → Environment Variables → scope = Preview).

## Pre-flight kontrola PŘED pushem

```bash
NEXT_PUBLIC_SUPABASE_URL= NEXT_PUBLIC_SUPABASE_ANON_KEY= npm run build
```

Pokud padá s prázdnými env vars → Preview padne taky.

## Pravidla pro odolný kód

- **NIKDY** `process.env.FOO!` (non-null assertion) na místě, kde může být
  `FOO` missing v některém environmentu. Checkuj `if (!foo) …` a fallni
  s placeholder/gracefully.
- **NIKDY** nevolej `createClient()` / `new Database()` / DB connection
  na module top-level nebo v component body. Volat jen uvnitř handleru,
  `useEffect`, route handleru nebo server action — kde prerender neběží.
- **Supabase client-side pattern:**

  ```typescript
  // ✅ good — fallback placeholder, build prošel
  export function createClient() {
    const url = process.env.NEXT_PUBLIC_SUPABASE_URL ??
      "https://build-placeholder.supabase.co";
    const key = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY ??
      "build-placeholder-key";
    return createBrowserClient(url, key);
  }

  // ❌ bad — assertion padne při prerender na Preview bez env
  export function createClient() {
    return createBrowserClient(
      process.env.NEXT_PUBLIC_SUPABASE_URL!,
      process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    );
  }
  ```

## Build-sensitive změny (kdy `npm run build`, ne jen `tsc`)

- `next.config.*`
- Nová dependency v `package.json`
- `src/middleware.ts` změny
- Přesun stránek mezi route groupy `(...)`
- Nová `export const dynamic / revalidate` direktiva
- Nová environmental variable v client code
- Nová `"use client"` / `"use server"` boundary

## Common env vars v Preview (Next.js + Supabase)

BOTH Production AND Preview scope:

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY` (cron / admin)
- `SUPABASE_JWT_SECRET` (mintování user JWT)
- `CRON_SECRET` (cron endpoint auth)

Plus projektově specifické tokeny (FIO, Stripe, GoPay, Resend atd.).

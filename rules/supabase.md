---
paths: ["**/supabase/**", "**/lib/supabase*", "**/lib/supabase/**", "**/supabase.ts", "**/db.ts"]
description: Supabase patterns a gotchy pro SSR + RLS workflow
---

# Supabase — pravidla práce

## Klient

- Preferuj `@supabase/ssr` (NE starší `@supabase/auth-helpers`)
- Klient vytvářej **uvnitř handlerů / useEffect / server actions**, ne na module top-level (prerender tě zabije)
- Viz `~/.claude/rules/vercel-nextjs.md` pro env var pattern

## Queries

- `.maybeSingle()` místo `.single()` kde může být null (jinak throw)
- Vždy check `user_id` v queries (pokud není scoped přes RLS)
- `list_tables()` (MCP tool) je **neúplné** — ověř přes `count_rows()` nebo SQL

## RLS (Row Level Security)

- **VŽDY zapnout** na každé tabulce s user daty
- Policy psát pro každou operaci (SELECT, INSERT, UPDATE, DELETE)
- Service role obchází RLS → používat jen v cron / admin edge functions

## Migrace

- Číselné pořadí: `001_init.sql`, `002_add_users.sql`, …
- Nezměnitelné po pushnutí (vytvoř novou migraci, ne edit)
- Před `npx supabase db push` review diff lokálně
- Typy po migraci regeneruj: `npx supabase gen types typescript --local > src/types/supabase.ts`

## Edge Functions

- Deploy: `npx supabase functions deploy <name>`
- Secrets: `npx supabase secrets set KEY=value` (ne v kódu)
- CORS headers ručně (nemají default)

## Auth flow (SSR App Router)

- Middleware: `updateSession()` z `@supabase/ssr`
- Server Component: `createServerClient()` s cookies
- Client Component: `createBrowserClient()`
- Nikdy nemíchej SSR klient v client components

## Common gotchy

- Service role v client kódu = leak (check .env.local scope)
- `auth.uid()` v RLS funguje jen pokud user je authenticated (pro anon check `auth.role()`)
- Triggery a funkce neviditelné přes `list_tables()` — hledej přes `pg_proc`

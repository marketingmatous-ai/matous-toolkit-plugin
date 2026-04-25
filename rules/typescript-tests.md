---
paths: ["**/*.test.ts", "**/*.test.tsx", "**/*.spec.ts", "**/*.spec.tsx", "**/__tests__/**/*.{ts,tsx}"]
description: Testing konvence pro TypeScript projekty (Vitest, Playwright)
---

# TypeScript testing — pravidla

## Struktura

- **Arrange-Act-Assert** pattern vždy (v kódu i v comments jasně oddělené)
- `describe` popisuje funkci / komponentu / modul
- `it` popisuje behavior ("should X when Y")
- Jeden `expect` per koncept. NE 15 assertů v jednom `it`.

## Co mockovat a co ne

- **NE mockovat DB** — používej in-memory instanci nebo test DB (Supabase local)
- **NE mockovat celé moduly** pokud se to dá obejít (brittle, rozbíjí se při refaktoru)
- **Mockuj jen externí API** (Stripe, Resend, OpenAI, …) přes `vi.mock()` / `msw`
- **Time a randomness:** `vi.useFakeTimers()` pro čas, `vi.spyOn(Math, 'random')` pro random

## Vitest specifika

- Setup v `vitest.config.ts`
- Globals `describe/it/expect` přes `globals: true` v config
- Coverage `npm test -- --coverage` (v8 nebo istanbul)
- Snapshot tests jen pro stable markup (ne pro neustále se měnící UI)

## Playwright (E2E)

- `e2e/` nebo `tests/e2e/` složka
- Credentials z `.env.test` nebo env vars `E2E_USER_EMAIL` / `E2E_USER_PASSWORD`
- `test.beforeEach` pro shared setup
- `test.describe.serial()` kdy test order matters
- Screenshots při failu: `use: { screenshot: 'only-on-failure' }`

## Co NE testovat

- Implementační detaily (private functions) — test public API
- Framework code (Supabase, Next router, React) — už je testované
- Code generated from schema (typy z `supabase gen types`)

## Co testovat vždy

- Pure business logic (calculations, validations, transformations)
- Error paths (happy path testuje kdekdo)
- Edge cases (empty, null, huge, negative, duplicate)
- Auth boundaries (může se uživatel dostat k datům jiného usera?)

---
description: Diagnose chybějící env vars na Vercel Preview
---

Spusť diagnózu env vars scope pro aktuální Vercel projekt.

## 1. Lokální `.env.local`
Vypiš všechny klíče z `.env.local` (jen klíče, ne hodnoty!).

## 2. Production scope
```bash
vercel env ls production
```

## 3. Preview scope
```bash
vercel env ls preview
```

## 4. Development scope
```bash
vercel env ls development
```

## 5. Diff jako tabulka
| Var | Local | Prod | Preview | Dev |
|-----|-------|------|---------|-----|
| FOO | ✅ | ✅ | ❌ | ✅ |

## 6. Action items
Pro každý var co chybí v Preview:
- **Je potřeba v Preview?** (některé prod-only, např. monitoring)
- **Hodnota:** [Production copy / specific Preview value / placeholder]
- **Command k přidání:**
  ```bash
  vercel env add VAR_NAME preview
  ```

---

**NEMĚŇ nic bez explicit approval.** Jen diagnóza a návrhy.

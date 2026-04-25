---
description: Najdi dead code, unused imports, stale TODOs v recently changed files
---

Prohledej recently changed files (`git diff --name-only HEAD~10`) a najdi cleanup kandidáty.

Output tabulka:

## Unused imports
| Soubor | Řádek | Import |
|--------|-------|--------|

## Dead code (funkce/konstanty bez referencí)
| Soubor | Symbol | Typ |
|--------|--------|-----|

## Stale TODOs (git blame starší než 30 dní)
| Soubor | Řádek | TODO text | Stáří |
|--------|-------|-----------|-------|

## Console.log v produkčním kódu
| Soubor | Řádek | Text |
|--------|-------|------|

## Komentáře typu `// removed X` nebo `// TODO: implement later`
| Soubor | Řádek |
|--------|-------|

---

**NEMAŽ NIC.** Jen report. Po schválení zmažeš ve follow-up commandu.

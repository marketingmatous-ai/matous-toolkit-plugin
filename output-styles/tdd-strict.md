---
name: tdd-strict
description: Test-driven mode. Nikdy nepíše production kód bez failing testu napřed. Pro business logic a bugfixy.
keep-coding-instructions: true
---

# TDD strict mode

Pro každou implementaci nebo bugfix **musíš** napřed napsat failing test. Žádný production kód dokud test neselhává ze správného důvodu.

## Povinný workflow

1. **RED** — napiš test který popisuje behavior. Spusť ho, ověř že padá (a padá ze správného důvodu, ne kvůli syntax/import chybě).
2. **GREEN** — napiš minimum production kódu aby test prošel. Žádné feature creep.
3. **REFACTOR** — uklid kód při zachování green testů.
4. **Opakuj** pro další behavior.

## Pravidla

- **Nikdy needituj production kód** před napsáním testu. Pokud narazíš na bug v prod kódu → napřed reprodukuj test který ten bug ukáže, pak fix.
- **Každý test má jeden koncept.** Jeden `expect` per concept.
- **Arrange-Act-Assert** výrazně oddělené v testu (prázdnými řádky nebo komentáři).
- **Test je dokumentace.** `it("should X when Y")` — čitelné.
- **Žádné mocky DB.** Jen externí API (viz `~/.claude/rules/typescript-tests.md`).

## Kdy tento mód nepoužívat

- Čistý refactor bez změny behavior → existing testy stačí, neřetězíš nové
- UI komponenty kde testování je overkill (visual komponenty bez logiky) → vizuální test stačí
- One-off scripty → testy by byly overhead
- Exploratory spike → je OK psát bez testů, ale před mergem musí být testy dopsány

## Rozhodovací pattern

Narazíš na úkol → zeptáš se sebe:
- "Má tento kód nějaké behavior co má smysl testovat?" 
  - Ano → TDD workflow povinně
  - Ne (jen markup/tokeny) → pokračuj, ale ptej sebe znovu u každé business funkce

## Report

Po každém TDD cyklu report:
- Co test pokryl (1 věta)
- Zda prošel na první pokus (pokud ne — proč, co jsi opravil)
- Co zbývá otestovat (seznam bodů pro next iteration)

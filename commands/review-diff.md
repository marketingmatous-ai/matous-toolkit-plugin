---
description: Detailní review staged changes / last commit
argument-hint: [optional: git range, default HEAD~1..HEAD]
---

Review změn: **${ARGUMENTS:-HEAD~1..HEAD}**

Spusť `git diff $ARGUMENTS` (nebo `git diff --cached` pokud argument je "staged").

Pro každou změnu:

## Soubor: [path]

**Řádek [N]**
- **Co:** [1 věta co se změnilo]
- **Proč správně / špatně:** [odůvodnění]
- **Flagy:** [pokud relevantní: `🔒 security`, `⚡ performance`, `🐛 correctness`, `🎨 style`, `📚 docs`]

---

Na konci shrň:

- ✅ **Safe to commit:** [yes/no]
- ⚠️ **Needs attention:** [seznam co opravit před commit]
- 💡 **Out of scope suggestions:** [věci worth doing later, NE teď]

**Nezasahuj do kódu.** Jen reviewuj.

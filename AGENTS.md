# AGENTS.md – db-design-tokens

Instrukce pro AI asistenty a lidi. Odpovídej a piš česky.

Sdílené barvy, rádiusy, písmo (`src/tokens.css`, `fonts/`) a loga
(`assets/brand/`) všech D&B appek. Appky si repo připínají na konkrétní
commit, takže změna se projeví až po posunu pinu v každé appce.

## Zóna
**Celé repo je 🔴.** Změna tady mění vzhled všech appek najednou. Smíš ji
udělat, ale před úpravou zvaž: které appky token nebo logo používají a projde build
každé? Mění se API nebo hodnota, na které appky stojí? Posun pinu v appce
přinese i všechny ostatní změny od minulého pinu. Co nemáš jisté, řekni
uživateli; v PR změnu označ (sekce Zóna) a vysvětli dopad. Nikdy nic
nenasazuj (push na `main`), výstupem práce je PR. Výjimka: správce
platformy (e-maily v `db-platform/.claude/hooks/guard.mjs`), tam se nic
neoznačuje.

Z tohohle repa se **čte**: hodnoty tokenů (`--db-color-brand` `#1F3BFF`,
`--db-color-highlight` `#FF0080`, `--db-radius*`, `--db-font-*`) a loga.
Loga se nikdy nekreslí ani nevymýšlí, jen soubory z `assets/brand/`
(tabulka v README).

Zásady celé platformy: repo `db-platform`, `docs/PRINCIPLES.md`
(https://github.com/Dudes-Barbies/db-platform/tree/main/docs).

## Postup změny (správce)
Commit na `main` tady, pak posun pinu v `db-platform` (`packages`/appky),
`db-internal-platform-oz`, `db-plan-aktivit`, `tvdisplay` a build každé.

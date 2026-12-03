# CLAUDE.md — kiro-qtile

**This is kiro-qtile-nemesis, the testing twin of `~/KIRO/kiro-qtile`** (cloned with full history from production `fdd0a34`,
2026-12-03). Package `kiro-qtile-nemesis` (recipe `~/KIRO-PKG-BUILD-APPS/kiro-qtile-nemesis`, flow `flow-kiro-qtile-nemesis`,
nemesis_repo) provides/conflicts `kiro-qtile`: an opt-in swap, never on an ISO list. Every change to this edition is
tested here first (Erik, 2026-12-03: a `-nemesis` twin for every tiling WM). **Hold:** nothing goes to production
until Erik promotes all KiroTux ISOs at once, after considerable testing.

**Sync production → twin before every flow:** `git fetch production && git merge production/main` (remote
`production` = `~/KIRO/kiro-qtile`). **Differs from production:** its own session entry "Kiro Qtile" (`usr/share/xsessions/kiro-qtile.desktop` → `usr/bin/kiro-qtile-session`)
  seeds `.config/qtile` with `kiro-seed-config`, exports `DESKTOP_SESSION=qtile` and runs `qtile start -b x11`; the upstream
  entry is hidden (`kiro-qtile-hide-upstream-session` + pacman hook; the recipe's `.install` hides on install, un-hides
  on removal). The recipe depends on what the session needs to start, instead of leaving it to ATT's install list. Study: Kiro-HQ
`STUDIES/TWM-CONFIG-FOLDER-STUDY.md`; test plan `Kirotux/TWM-TWINS-TESTPLAN.md`. **Break test** every round:
`~/.bin/kirotux-break-test.sh --host <box-ip> kiro-qtile-nemesis`.

## Project overview

See [README.md](./README.md) for the user-facing description of this repo.

## Current state

Standard EDU scaffold (`setup.sh`, `up.sh`, optional `cleanup.sh`) plus the five required markdown files. Content lives where the repo actually ships files (typically `etc/skel/` or `usr/share/`).

## Patterns & decisions

- Bash scripts follow the canonical template from Kiro-HQ — see [Kiro-HQ/CLAUDE.md](/home/erik/Insync/Kiro/Kiro-HQ/CLAUDE.md) and the canonical [up.sh](/home/erik/Insync/Kiro/Kiro-HQ/up.sh) / [setup.sh](/home/erik/Insync/Kiro/Kiro-HQ/setup.sh) / [cleanup.sh](/home/erik/Insync/Kiro/Kiro-HQ/cleanup.sh).
- README + CHANGELOG + IDEAS + TODO are the four other required scaffold files per the ecosystem MD-scaffold rule.

## Translations

- `scripts/theme-switcher.sh` speaks 13 languages via gettext (domain `kiro-qtile`, `_t`/`_tf`, same pattern as ohmychadwm). The `.mo`
  files live in skel `.config/qtile/scripts/locale/` next to the script, so they ship with the skel.
- After changing its text run `bash po/make-mo.sh` (extract, merge 13 `po/<lang>.po`, compile). Rules, registers
  and the review step: `~/Insync/Kiro/Kiro-HQ/TRANSLATIONS/README.md`.

## Next steps

See [TODO.md](./TODO.md) for active work.

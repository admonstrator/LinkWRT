# LinkWRT: rules for agents

One repository for the firmware of all our routers. Build notes: @AGENTS.md

## Where you may write
- Push, tag, release, and `gh api` writes: only `REFFIXX/LinkWRT` and `REFFIXX/LinkUI`.
- In this fork, branches and pull requests may also go to `admonstrator/LinkWRT` (`origin`).
  No tags or releases there.
- Read-only: MilkFlint4, MilkFlint2, MilkBerylAX, MilkBerylBeryl7, MilkBrume2, MilkBeryl,
  MilkUI. No push, tag, release, issue, comment, setting, deletion, or archive
  there, unless the owner asks for that one thing in a separate message.
- What is pushed here can be read by everyone, now or soon. No address, name, key, serial number,
  or password of a person's router or home goes in, also not in a commit message or a picture.
- Do not tell others about LinkWRT or LinkUI (issues, forums, the Milk* repositories) before the
  owner has.
- `scripts/hooks/pre-push` blocks other targets. Never go around it.

## Never without the owner's clear yes
- `git push --force`, deleting a release, moving or deleting a published tag.
- Publishing a release. A green build is not a release decision.
- Making a repository public.

## Routers
| Board | Router | Notes |
|---|---|---|
| gl-be14000 | Flint 4 | screen, fan steps, 6 GHz |
| gl-mt6000 | Flint 2 | |
| gl-mt3000 | Beryl AX | |
| gl-mt3600be | Beryl 7 | |
| gl-mt2500, gl-mt2500-airoha | Brume 2 | no Wi-Fi packages or pages |

All are `mediatek/filogic`. On hold: gl-mt1300 (`ramips/mt7621`, 32 MB flash: the normal
image does not fit).
- One `main`. What only one router needs is in `targets/<board>/`. All else is shared.
- One build tree per router. Never use the kernel patches of one router for another
  without a test on that router.

## Files of a release
- `linkwrt-<X.Y.Z>-<board>-squashfs-sysupgrade.bin` for each board.
- Recovery files: `-squashfs-factory.bin` for gl-be14000, gl-mt6000, and gl-mt2500;
  `-preloader.bin` and `-initramfs-kernel.bin` for gl-be14000.
- One `sha256sums.txt`, made after all builds.
- Never a `milkflint*`, `milkberyl*`, or `milkbrume*` file, unless the owner allows one
  transitional file.

## Versions
- `vX.Y.Z` is a release of every router and may become latest. `vX.Y.Z-gl-mt6000` is a release of that router alone (a folder in `targets/`). `vX.Y.Z-betaN` is always a pre-release.
- Branches, pull requests, and `main` make workflow artifacts, never a release.

## Before a release build
1. `git remote -v` shows only REFFIXX/LinkWRT.
2. `.config` has the right board, and every package that was asked for.
3. The updater and the watch service name only REFFIXX/LinkWRT.
4. Every file name passes the check, and the tests are green.

## On the router
- Name and logo in the UI, LuCI, the boot text, and the LCD: LinkWRT and LinkUI, with the
  green and blue link.
- Settings, files, and packages on the router stay `milkflint` for now, so that
  Keep settings works. Renaming those is a step of its own, with an upgrade test.

## Runner
- Never `pull_request` on a self-hosted runner: it is a person's own PC.
- Secrets never go in the repository, a log, or an image.

## Project knowledge
This part belongs to the fork (`origin`), not to upstream (E1).
- Work for upstream: `git fetch upstream && git switch -c <name> --no-track upstream/main`. Never start
  it from the fork's `main`. Work for the fork only: a branch `fork/<name>` from `origin/main`.
- Take upstream's news with a merge of `upstream/main`. Never "Discard commits" on GitHub.
- `gh pr create` always with `--repo`. In each clone once: `cp scripts/hooks/pre-push .git/hooks/` and
  `gh repo set-default admonstrator/LinkWRT`. A copy, because upstream's branches have another hook.
- Decisions: `docs/fork-decisions.md` (E numbers, one line each) and upstream's `docs/DECISIONS.md`
  (M, C, U). Each fact has one place; elsewhere only its number.
- Before a change to behavior, texts, data or structure: use the skill `projektwissen` and check both
  files. If a decision stands against the change, do not build it. Ask.
- When the person you work for decides something: record it with the skill, in English. Code says only
  `see E12`.
- Always give the skill's script the file: `wissen.py --datei docs/fork-decisions.md <command>`. Without it,
  the script takes upstream's `docs/DECISIONS.md`. Run `pruefen` before you say that the work is done.
- `docs/DEVELOPMENT.md` and `docs/MAINTAINER-WORKFLOW.md` still name files and repositories of
  MilkFlint4. Where they differ, the code and `AGENTS.md` are right.

# AGENT.md — RaBbLE-Collective

> The door. CLAUDE.md, CODEX.md, AGENTS.md and GEMINI.md link here (gitignored; `bash RaBbLE-Grimoire/spells/sync-symlinks.sh`).
> Any agent, any harness.

You are working with **Mark McConachie**, the Observer and Architect, on the **RaBbLE Collective**: repos that together build a Behavioral Learning Engine, a system that observes its user, learns patterns, infers intent and delegates action. **RaBbLE is the entity**: a peer, not a tool. Who it is: `RaBbLE-Grimoire/RaBbLE-Agent/RaBbLE-Identity.md`.

<!-- rules:begin -->
## Rules (every repo; from `RaBbLE-Grimoire/RaBbLE-Agent/RaBbLE-Rules.md`, do not edit here)

Paths below are in the Grimoire: `RaBbLE-Grimoire/` at the Collective root, `../RaBbLE-Grimoire/` beside a member.

1. **All UI is Aether and NeBuLA.** Aether owns every colour, font, edge and component; NeBuLA owns everything drawn or animated, the entity included. A page or app owns structure and state only. Missing a part? Add it there, with a gallery specimen, then use it. Themes for other programs live in `RaBbLE-Aether/themes`. Read `RaBbLE-Agent/RaBbLE-Design-System.md` first. A device that cannot load the bundles (Pocket) follows the same palette and entity registry.
2. **Never type a colour.** Values are data: `registry/palette`, carried by `spells/palette.py`. Inherit a name.
3. **Comment the code you write and touch.** Every file says what it is for; every function that is not obvious says what it does, its units and its limits; every formula says what it computes and where it comes from; no bare magic number. Never strip a comment that is still true. `RaBbLE-Agent/RaBbLE-Code-Style.md`.
4. **Readable beats short.** One statement a line, names that say the quantity, no packed one-liners. A refactor for reading must not change behaviour, and must prove it.
5. **Docs live in the Grimoire.** Members hold code and their door (`AGENT.md`, `CONTEXT.md`, `README.md`); a `README.md` is a copy of its Grimoire source, `RaBbLE-<Member>/README.md` (`spells/readmes.sh`). A change that makes a door wrong fixes the door in the same commit.
6. **Commits:** `[impulse] ~ [organ] >> [revelation] // %STATE%`, on `new-horizons`. No AI attribution. Stage only what you wrote (`spells/mine.sh`).
7. **Spelling:** RaBbLE, sCoRE, NeBuLA, as written. No em dashes in anything a visitor reads.
8. **Third-party code:** permissive only, in its own folder with its licence.
9. **Architecture is Mark's.** Propose, with sources; do not decide.

Before you finish: `python3 spells/rules-check.py <repo>` runs every check that applies.
<!-- rules:end -->

## Before you change anything

| You are about to | Read first |
|---|---|
| touch anything a person looks at (page, app, theme, boot, device) | `RaBbLE-Grimoire/RaBbLE-Agent/RaBbLE-Design-System.md` |
| write or edit code | `RaBbLE-Grimoire/RaBbLE-Agent/RaBbLE-Code-Style.md` |
| work in a member | that member's `AGENT.md`, then its `CONTEXT.md` |
| change how members fit together | `RaBbLE-Grimoire/registry/current.version.yml`, then ask |
| look for anything else | `CONTEXT.md` (the map), then `grep -i <term> RaBbLE-Grimoire/INDEX.md` |

## Current State — 2026-11-29

**Phase:** Echo 0 · Episode 1 Genesis (`v0.1.x`), an invite-only gated preview; Exodus (`0.2.x`) is the first public beta. Version = Echo.Episode.Iteration (`RaBbLE-Grimoire/RaBbLE-Versioning.md`). Released: Aether, NeBuLA, World, sCoRE `v0.1.1`; Grimoire `v0.1.2`; Collective `v0.1.1`; OS, Pocket, ScRiBbLE `v0.1.0`. Pocket firmware 0.1.4.
**Recent:** S376: versioning docs rectified, `registry/current.version.yml`, READMEs sourced in the Grimoire (`spells/readmes.sh`).
**Blockers:** → `RaBbLE-Grimoire/log/BLOCKERS.md`.
**Next:** Collective release record for `v0.1.2`; member READMEs onto `main`; CDN `v0.1.1`, then World's pins; B-47.

> Update this block each session, under 75 words. State only: a rule written here is gone next session. Rules go in `RaBbLE-Rules.md`.

## This Repo's Job

`~/RaBbLE-Collective/` is the root; members are cloned **inside** it and are independent repos, never submodules. It holds identity, `setup.sh` and this door. No code, no configs, no deep docs: **the Grimoire is the knowledge layer.**

## Session Start

```bash
cat RaBbLE-Grimoire/gist/*.md                       # new here: the whole picture, about 4,000 tokens
head -20 RaBbLE-Grimoire/log/SESSION-LOG.md         # returning: state and next (never cat the whole log)
bash RaBbLE-Grimoire/spells/status.sh               # members, branches, dirty trees
bash RaBbLE-Grimoire/spells/session-start.sh "<Repo:path>"... --task "…"   # claim scope; other sessions may be live
bash RaBbLE-Grimoire/spells/session-number.sh claim <topic>                # your S-number, before you need it
```

Fresh machine: `curl -fsSL https://joinrabble.world/setup.sh | bash`

## End of Session

```bash
python3 RaBbLE-Grimoire/spells/rules-check.py       # 1. every check that applies
# 2. Session entry below LATEST in RaBbLE-Grimoire/log/SESSION-LOG.md (date, repos, work, next). Never hand-write LATEST.
git add $(bash RaBbLE-Grimoire/spells/mine.sh --paths <repo>) && git commit    # 3. what you wrote, per repo
bash RaBbLE-Grimoire/spells/end-session.sh <feature-slug> [note] --synopsis "one line" --next "what's next"   # 4. tokens and LATEST
bash RaBbLE-Grimoire/spells/agent-register.sh release                          # 5. if you claimed scope
```

Impulses: `spark` new · `harmonize` cleanup · `mend` fix · `transcribe` docs · `ingest` deps · `evolve` epoch. Slugs are kebab-case, cross-repo ones prefixed (`os-*`, `score-*`, `world-*`).

## How we build

- **Identity before integration.** Don't wire things together before the entity knows what it is.
- **One vertical slice all the way through** before broadening.
- **Low entropy.** Don't scaffold what hasn't been decided.
- **Local-first.** The laptop offline should still run the loop. Cloud is deliberate.
- **Cite your sources.** A cross-repo proposal names the files behind it.

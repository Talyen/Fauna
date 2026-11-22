# Fauna development

Fauna is a single-player creature-collecting card battler. Use plain language and player-facing names; include code details when useful.

## Worktrees and integration

- Use one isolated Git worktree and task branch per implementation chat (`npm run worktree -- <task-name>` from main); see [Contributing](CONTRIBUTING.md#worktrees-and-integration) for commits, integration, and retirement.
- Preserve unrelated work across checkouts. Never use destructive Git commands, delete player saves (use fresh browser contexts), or terminate another task's preview or verification processes.
- Work independently: only message other chats for a concrete unresolved dependency or conflict that repository inspection cannot answer.
- **Git authorization (canonical authority):** Task-scoped branch/worktree creation, commits, local integration, and hosted CI execution are authorized unless restricted. Pushes, PRs, releases, deployments, destructive cleanup, and changes outside this game require an explicit user request.

## Verification

- Keep routine local work lightweight on this Mac: do not run full tests, compilers, type-aware lint, builds, browser/desktop suites, simulations, or performance captures locally unless the user explicitly requests them. Use hosted CI for those checks; never bypass the launcher with direct tools or a locally set `CI=true`.
- A single exact unit/integration regression and task-owned focused visual preview/capture remain authorized under [Contributing](CONTRIBUTING.md#verification). Visual changes follow the [rendered review procedure](Docs/UI.md#required-review).
- Do not claim unrun CI checks or unverified platforms passed.

## Development saves

Development saves are disposable; there are no released player saves to preserve. Do not add migrations, backward compatibility, or legacy reward flows unless explicitly requested. Change save schemas, validation, and development fixtures together, rejecting obsolete saves when the format changes. Preserve current-format resume paths, backup recovery, serialized writes, and shutdown safety (disposal revokes new commands while draining admitted saves).

## High-risk invariants

- **Pure gameplay:** `src/game/` is platform-independent (no I/O, clocks, or ambient randomness). Seeded RNG and committed immutable data determine outcomes; rejected commands retain state and RNG.
- **Command & save ownership:** `src/application/` owns commands and save ordering. Presentation consumes committed events and never settles gameplay, grants rewards, or saves previews; animations cannot block command acceptance.
- **Ability costs:** Every authored ability costs 1 Mana; only explicit gameplay modifiers make plays free ([Content](Docs/CONTENT.md#ability-costs)).
- **Passive tiers:** Every creature defines all six passive tiers with distinct gameplay effects at each tier (wording or order changes alone do not count); each tier replaces the previous passive.
- **Public-facing & card copy:** Never use em dashes in public-facing text. Effect descriptions never contain periods; use concise clauses. Displayed card descriptions place separate clauses on separate lines without semicolons or slash separators (abilities, passives, talents, Boons, and glossary rules).
- **Player-facing surfaces:** Handle technical failures silently through [shared recovery owners](Docs/UI.md#recovery-owners); keep errors, save/sync status, and troubleshooting controls out of player surfaces and accessible announcements. Avoid taglines, helper text, and secondary labels ([UI copy rule](Docs/UI.md#copy-and-layout)); use [shared layout recipes](Docs/UI.md#shared-layout-recipes), tokens, `ArtCard`, and registered shadcn controls.
- **Localization:** Keep every enabled language current when player-facing text changes: settle English wording, then translate and semantically review the affected [localization packet](Docs/LOCALIZATION.md#text-change-workflow) before integration.

## Find the owner

- [Architecture, commands, saves and platform boundaries](Docs/ARCHITECTURE.md) (`src/game/`, `src/application/session.ts`, `src/platform/`)
- [Content and artwork](Docs/CONTENT.md) (`src/game/content.ts`, `public/art/`)
- [Creature design](Docs/CREATURE_DESIGN.md) and [gameplay vocabulary](Docs/KEYWORDS.md#glossary-and-terminology) (`src/game/glossary.ts`)
- [UI contract and review](Docs/UI.md), [menus and inspection](Docs/ui/screens.md#navigation-and-menus), and [visual references](design/visual-quality/README.md)
- [Expedition and progression](Docs/EXPEDITION_DESIGN.md)
- [Verification and documentation](CONTRIBUTING.md#verification), [failure-first triage](Docs/DEVELOPMENT_TOOLS.md#failure-first-triage), [test value policy](tests/README.md#test-value-and-coverage), and [release boundaries](Docs/RELEASE.md)

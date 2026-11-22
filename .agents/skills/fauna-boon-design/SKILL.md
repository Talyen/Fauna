---
name: fauna-boon-design
description: Design or revise artwork-led Fauna Boons with automatic passive rules that change strategy and team-building without new battle controls, downsides or power creep
---

# Fauna Boon design

Use this for Boon proposals, selection, and mechanic redesigns.

## Ground the design

- Check the current [Boon catalog](../../../src/game/content/boons.ts), [Boon rules](../../../src/game/rules/boons.ts), [execution contracts](../../../Docs/content/boons.md), and [keywords](../../../Docs/KEYWORDS.md) (plus [expedition design](../../../Docs/EXPEDITION_DESIGN.md) if recruitment, rewards, or preparation are involved) so proposals build on real mechanics and nearby passives/talents.
- Inspect the supplied artwork before designing the effect (use the Google Drive skill for Drive assets and note selected filenames/links).
- Work with existing rules rather than patching around them—for example, Block already preserves hit mechanics (Thorns, Leech, buildup), and hits are distinct from Health loss.

## Design principles

- **Artwork-led identity:** Tie what the object visibly is or symbolizes to its trigger and effect (a vessel stores, a sieve separates, a yo-yo returns). Aim for a connection specific enough that it wouldn't fit an unrelated object just as well.
- **Distinct strategic shift:** Focus on how the Boon changes drafting, targeting, sequencing, or team-building. Prefer bridges between complementary roles over narrow species requirements, and check nearby Boons, talents, and passives so it adds a genuinely new decision rather than a reskinned number tweak.
- **Automatic passive play:** Boons should work automatically through existing card plays and feedback—no extra activations, modes, "you may" prompts, manual storage, or new meters unless active items are explicitly requested.
- **Simple, natural rules:** Follow the [elegant abilities and passives](../../../Docs/CREATURE_DESIGN.md#elegant-abilities-and-passives) guide. Prefer natural limits from resources or recipients over routine turn/battle quotas, arbitrary counters, or random procs; simplify the mechanic itself before trying to shorten its wording.
- **No hidden downsides or power creep:** Trace what gets lost, displaced, or overridden so mandatory conversions/redirects don't accidentally hurt a strategy. Broaden viable teams without making a composition mandatory, replacing a creature's defining passive, or rewarding stalling/farming.

## Edge cases to trace

Think through multi-hit/area attacks, repeats, free plays, draws/copies, Healing/Leech, reflection, Minions, swaps, immunity, and other Boon reactions. Distinguish actual healing/loss from attempted values and overkill, and check for feedback loops—prefer smaller values or natural limits over chains of exceptions.

## Writing the player rule

- Write one concise effect using [game terminology](../../../Docs/KEYWORDS.md#glossary-and-terminology) and the [effect-copy rule](../../../AGENTS.md#high-risk-invariants) (no periods in effect text; separate clauses on separate lines without semicolons or slashes).
- Keep wording short, direct, and natural—examples of the target brevity: `"Mana can overflow"`, `"Cards Dodged by enemies return to hand"`, `"Light hits Blind Burning enemies"`.
- Avoid `"target"` in player-facing text (name the affected ally or enemy naturally), omit `"your"` when ownership is clear, and refer to Food cards as `"Food"` rather than `"feeding"` or `"fed"` (e.g., `"Food grants 2 Thorns to the ally receiving it"`).
- Keep decision-relevant restrictions visible while leaving engine tie-breaks and tuning details in implementation notes.
- Natural inflections (`Burning`, `Dodged`, `Purged`) are welcome; when implementing, register any new forms in [keyword aliases](../../../src/game/keywords.ts) for [KeywordText](../../../src/ui/shared/keyword-text.tsx).

## Sharing and implementing

When proposing Boons, include the artwork connection, exact effect text, strategic role, and any notable overlaps or balance uncertainties.

When implementing, follow the [modifier and asset owners](../../../Docs/CONTENT.md#adding-gameplay-modifiers) and [verification policy](../../../CONTRIBUTING.md#verification), tracing the rule end-to-end through bindings, queries, resolution, and focused regression tests (including a meaningful no-trigger case and save/resume if stateful). Use [fauna-ui-design](../fauna-ui-design/SKILL.md) for changed card interactions and [fauna-art-direction](../fauna-art-direction/SKILL.md) for artwork changes.

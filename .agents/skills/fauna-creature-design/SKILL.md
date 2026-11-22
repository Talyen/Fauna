---
name: fauna-creature-design
description: Design or revise Fauna abilities, passives and complete creature kits with elegant artwork-led mechanics, six passive tiers and coherent balance
---

# Fauna creature design

Use this for individual abilities or passives, new creatures, and kit redesigns. [Creature design](../../../Docs/CREATURE_DESIGN.md) owns the detailed design criteria, budgets, and Boss/Legendary guidance—consult the sections relevant to your scope rather than expanding a single-ability task into a full-kit redesign.

## Core principles

- **Artwork-led identity:** Inspect the portrait and relevant ability artwork (noting source links/IDs or local paths) so the kit's actions and strategic role feel grounded in what's depicted.
- **Elegant at a glance:** Follow [elegant abilities and passives](../../../Docs/CREATURE_DESIGN.md#elegant-abilities-and-passives). Aim for a clear, thematic relationship rather than card-taxonomy conditions, phase bookkeeping, or routine trigger caps (e.g. "non-attack ability", "first time each turn", "until your next turn"). Balance through values and natural interactions before adding conditions.
- **Distinct passive & decision:** Read the current [creature catalog](../../../src/game/content/creatures.ts) (and check execution when wording is ambiguous) so passives are mechanically unique among current creatures—not just a different name, number, or damage type. Look for mechanics that change how the player uses resources, targets, sequences cards, or builds a team, while keeping the rule clear.
- **Hard invariants:**
  - Every authored ability costs exactly **1 Mana**.
  - Every proposed passive includes **six total tiers** (0★ base through 5★). Each tier replaces the previous one and provides a real gameplay improvement (not just rewording); check caps and rounding so every upgrade matters. A shared rule with six explicit scaling values works well when only the numbers change.

## Implementation

When implementing, work through the [ability mechanic](../../../Docs/CONTENT.md#adding-ability-mechanics), [modifier](../../../Docs/CONTENT.md#adding-gameplay-modifiers), and [passive tier](../../../Docs/CONTENT.md#creature-passive-tiers) owners—including execution, preview, descriptions, deterministic behavior, save consumers, focused regressions, and creature-reference provenance. Use [UI review](../../../Docs/UI.md#required-review) for rendered in-game review and [fauna-art-direction](../fauna-art-direction/SKILL.md) when producing assets.

---
name: fauna-image-generation
description: Generate or edit imagery for Fauna, including creature, ability, Boon and environment artwork. Use whenever creating Fauna images to retrieve and apply the current locked art style prompt from Google Drive before generation.
---

# Fauna image generation

Before generating Fauna artwork, read the current [Fauna locked art style prompt](https://drive.google.com/file/d/1VODYgwwZO9leeR5xLgc5OoVdbefRiYRv/view) via the connected Google Drive tool rather than working from memory. If the link isn't accessible, look for `Fauna — Locked Art Style Prompt.txt` in the Fauna `Art Style` folder; if you still can't access it, let the user know and ask for the prompt instead of guessing the style.

- **Apply the style faithfully:** Follow the locked prompt's style and generation instructions (including fresh generation without image references unless the user asks otherwise). Explicit user instructions always take precedence over the style prompt and this skill.
- **Match the asset:** Keep the subject faithful to what the user asked for. Respect the card aspect ratios in `Docs/CONTENT.md`, adapting the locked prompt's creature-card format when generating non-creature assets and noting any adaptation.
- **Generate and review:** Use the built-in image generation workflow and include the prompt's requested model name when supported. Use [fauna-art-direction](../fauna-art-direction/SKILL.md) for provenance and actual-size inspection, and [fauna-ui-critique](../fauna-ui-critique/SKILL.md) with [UI review](../../../Docs/UI.md#required-review) when reviewing assets in-game. Note the Drive source, prompt used, and generated files.

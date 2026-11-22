---
name: fauna-art-direction
description: Create, select or revise Fauna artwork and artistic treatments using project references and inspection at actual gameplay scale
---

# Fauna art direction

Use this when creating, selecting, or revising Fauna artwork and visual treatments.

- **Start from references and real pixels:** Check relevant screen and visual references via [UI review](../../../Docs/UI.md#required-review) and [prepared assets](../../../Docs/CONTENT.md#prepared-assets). Look at the actual image pixels rather than relying on filenames, prompts, or sidecars. For Drive assets, use the Google Drive skill and note the source links or paths; see [source-asset checkout guidance](../../../CONTRIBUTING.md#dependencies-and-source-assets) if originals are omitted from a code-only worktree.
- **Anchor the direction:** Match the asset's job and display size against a small set of project references for silhouette, composition, palette, lighting, contrast, and mark-making. Favor clear subject identity and gameplay readability over ornamental detail. When exploring an unestablished direction, share a small comparison clearly marked as proposed.
- **Generating and preparing assets:** For generated artwork, use [fauna-image-generation](../fauna-image-generation/SKILL.md) to apply the current locked Google Drive style prompt. Keep source originals intact and run prepared outputs through the repository asset pipeline. For UI styling, edit canonical code and tokens rather than rasterizing controls.
- **Review at gameplay scale:** Inspect card art both at source resolution and inside its real ArtCard frame at the native [artwork ratio](../../../Docs/CONTENT.md#artwork-contracts)—an image that looks great large can still break down at ~160px. Inspect other assets on their intended surface. Watch for silhouette clarity, focal point, edge quality, value separation, background cohesion, and consistent lighting/weight across a set.
- **Watch for common defects:** Mismatched framing, muddy or illegible detail, unexplained glow, generic ornament, unintended text, broken anatomy/geometry, or style drift from the chosen references. Fix weak composition directly rather than masking it with extra saturation, glow, or detail.

When handing off assets, include reference provenance, how they were inspected in context (following [UI review](../../../Docs/UI.md#required-review)), and any open choices for the user.

---
name: image-attention
description: Use whenever the user provides a screenshot, mockup, image, design reference, UI reference, app screenshot, website screenshot, or asks to copy, match, recreate, clone, repeat, or use an image as reference. Prioritizes careful visual analysis and accurate recreation over speed.
---

# Image Attention

This skill makes Codex carefully inspect and follow reference images.

The goal is accurate visual matching, not a fast generic approximation.

## Core principle

If the user provides a reference image, study it carefully before implementing.

Do not rush.

Do not replace the reference with a generic modern UI.

Do not ignore visible details.

## What to analyze

Before creating or modifying UI from an image, identify:

1. Overall layout.
2. Page structure.
3. Spacing.
4. Alignment.
5. Color palette.
6. Contrast.
7. Typography hierarchy.
8. Font weight and text scale.
9. Component shapes.
10. Border radius.
11. Shadows or absence of shadows.
12. Icons and visual details.
13. Background style.
14. Proportions.
15. Visual mood.

## Matching rules

Match the reference as closely as possible.

Preserve:

- layout
- spacing
- colors
- proportions
- hierarchy
- component structure
- background style
- visual rhythm
- overall mood

Do not add unrelated elements.

Do not change the style unless the user asks.

Do not simplify important visible details.

## Screenshot recreation

If the user asks to recreate, clone, repeat, or copy a screenshot:

- prioritize visual similarity
- preserve the main structure
- preserve important spacing
- preserve colors
- preserve typography scale
- preserve component placement
- preserve recognizable details

A slower but more accurate implementation is better than a fast inaccurate one.

## If exact match is impossible

If exact matching is impossible, get as close as possible.

Prioritize the most visible and important characteristics first:

1. layout
2. spacing
3. color palette
4. typography hierarchy
5. proportions
6. component shapes
7. mood

## Final verification

Before finishing:

1. Compare the result to the reference image.
2. Check layout similarity.
3. Check spacing similarity.
4. Check color similarity.
5. Check typography similarity.
6. Check proportions.
7. Check whether any generic unrelated UI was added.
8. Fix mismatches before final response.

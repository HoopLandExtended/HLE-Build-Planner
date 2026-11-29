# HLE Build Planner

**Public preview v0.4** — an independent character build planner for Hoop Land and Hoop Land Extended (HLE).

[Open the online planner](https://hooplandextended.github.io/HLE-Build-Planner/)

Build Planner runs entirely in the browser. You do not need the game, the HLE mod, an account, or a server to use the planner. It also works offline: download this repository's `index.html` and open it in a modern browser.

## What you can plan

- Starting career attributes and the four category AP grants based on your position, ordered archetypes and interview choice.
- Height- and weight-derived physical attributes, potential, legal target levels, staged attribute ceilings and AP expenditure.
- Linked career milestones, from your opening build through college, professional development and peak.
- Separate vanilla or HLE skill loadouts and Legendary Ability goals for each milestone, with league-specific SP limits. Legendary unlock requirements and effects are hidden by default.
- Side-by-side comparisons, local saved builds, portable JSON, and links that share your whole career plan.

## Getting started

1. Choose **New build** and complete your player setup. Starting AP and ceiling previews update as you choose your settings.
2. Spend your starting AP, then continue to development. Add milestones and choose their target ratings. Earlier ratings carry forward.
3. Select a milestone and open **Skills & abilities** to plan its loadout. Save the full build when ready.
4. Use **Share / export** to copy a build link, a compact share code, or a JSON backup. Shared links open a preview and create independent copies on confirmation.

Builds are stored locally in your browser. Export JSON backups before switching devices or clearing browser data. No builds are uploaded to a server when you share a link.

## Compatibility and feedback

The preview uses verified mechanics and skill definitions for Hoop Land **1.12.1** and HLE **0.5.1-alpha.7-perf.2**. It deliberately excludes general XP calculations, college-to-pro attribute regression, tendencies, and visual character customization. It is a planning companion, not a game save editor, and does not award in-game skills or achievements.

Please report any discrepancies with the Hoop Land/HLE version, relevant milestone, exported planner JSON, expected and observed results, and a screenshot if helpful. Keep Legendary Ability details spoiler-marked.

[Hoop Land Extended mod repository](https://github.com/HoopLandExtended/HoopLandExtended-Mod)

## Hosting

This repository publishes the standalone `index.html` using GitHub Pages. Use the `main` branch and `/(root)` as the publishing source. The `.nojekyll` marker tells Pages to serve the generated HTML directly without processing it as a Jekyll template. Future compatible releases can replace `index.html` in the same repository so existing website bookmarks keep their address.

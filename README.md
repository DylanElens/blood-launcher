# Blood Launcher

An experimental Linux frontend for launching Minecraft instances managed by [Prism Launcher](https://github.com/PrismLauncher/PrismLauncher).

**Status** · Research and design. There is no runnable launcher yet.

The first prototype will list existing instances in Blood’s native UI and let you launch one through Prism. Prism will handle Microsoft sign-in, downloads, Java selection and game startup. The launcher may still open Prism dialogs when it needs input.

## Research

- [Prism service map](PRISM-SERVICES.md) traces a launch from instance selection to the Java process and identifies where a frontend can connect.
- [Blood and Rune investigation](BLOOD-RUNE.md) covers the two UI frameworks, Linux dependencies and a headless rendering test.

## Working with agents

Start with [AGENTS.md](AGENTS.md). The repository includes [Anomaly’s Blood skill](.agents/skills/blood/SKILL.md), its examples and language references. The skill is copied from [anomalyco/blood at 0b96acc](https://github.com/anomalyco/blood/tree/0b96acc233c41168fe9c81167ac85a6a164d8a07/skills/blood) under its [MIT license](.agents/skills/blood/LICENSE).

This is an independent project with no affiliation with Prism Launcher, Anomaly, Mojang or Microsoft.

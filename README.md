# Blood Launcher

A standalone Minecraft Java Edition launcher for Linux, designed from scratch using Blood’s native UI.

**Status** · Research and design. There is no runnable launcher yet.

The proposed first milestone is launching one vanilla Minecraft version on a machine without Prism installed. Blood Launcher will manage its own instances, authentication, downloads, Java selection and game processes. Prism is a reference for behavior only.

## Research

- [Subsystem diagram and interactive launch simulator](launch-flow.html) — download and open in a browser to explore the state machine and step through vanilla and modded launches, retries and cleanup.
- [How Prism works](PRISM-SERVICES.md) maps its subsystems and explains how to build an independent launch pipeline.
- [Blood and Rune investigation](BLOOD-RUNE.md) covers the two UI frameworks, Linux dependencies and a headless rendering test.

## Working with agents

Start with [AGENTS.md](AGENTS.md). The repository includes [Anomaly’s Blood skill](.agents/skills/blood/SKILL.md), its examples and language references. The skill is copied from [anomalyco/blood at 0b96acc](https://github.com/anomalyco/blood/tree/0b96acc233c41168fe9c81167ac85a6a164d8a07/skills/blood) under its [MIT license](.agents/skills/blood/LICENSE).

This is an independent project with no affiliation with Prism Launcher, Anomaly, Mojang or Microsoft.

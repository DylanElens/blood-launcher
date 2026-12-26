# Working on Blood Launcher

Read [the subsystem map](PRISM-SERVICES.md) for architectural context and [the Linux UI notes](BLOOD-RUNE.md) before working on rendering.

## Blood references

For Blood work, load [the official Blood skill](.agents/skills/blood/SKILL.md). Its [language guide](.agents/skills/blood/references/language.md), [diagnostics](.agents/skills/blood/references/errors.md), [common pitfalls](.agents/skills/blood/references/traps.md) and [examples](.agents/skills/blood/examples/) are available offline. Compiler repository paths in the skill refer to [upstream Blood](https://github.com/anomalyco/blood/tree/0b96acc233c41168fe9c81167ac85a6a164d8a07).

Check `blood --version` and `blood guide list` first. Use `blood guide ui`, `blood guide ownership` and `blood guide effects` for the installed version. For Linux rendering, consult the [native UI setup](https://github.com/anomalyco/blood/blob/0b96acc233c41168fe9c81167ac85a6a164d8a07/pkg/ui/README.md).

## Project boundaries

- Use Blood’s native UI for the proposed prototype. Rune is a separate Rust framework.
- Build a standalone launcher from scratch. Never invoke Prism, link its code, rely on its metadata service or use its account files. Test on a clean data directory without Prism installed. Use supported provider APIs, established TLS libraries and OS secret storage.
- The optional local PrismLauncher checkout is a separate upstream repository. Keep it out of commits.
- Once an application package exists, iterate with `blood test`, then run `blood check`, `blood lint` and `blood build`. Test UI rendering separately from compilation. Report which checks actually ran.

# SJW Skills

A combat-skills / martial-arts addon for **Sengoku Jidai** on **Minecraft 1.21.1 / NeoForge
21.1.x**. The project is in development.

Russian version: [README.ru.md](README.ru.md).

## Current state (0.5.0)

- Client-side musket aiming / zoom handling and keybinds.
- Stealth policy scaffolding (`StealthDetection` / `StealthPolicy`); these helpers are not yet
  wired into combat — backstab and awareness currently live in `sengoku-jidai-neoforge`
  (`mamoru`).
- Planned: a skill/martial-arts system on top of Sengoku Jidai combat (weapon skills, stances,
  techniques, cooldowns and progression).

## Branches

| Branch | Purpose |
|---|---|
| `main` | Baseline/release snapshot. |
| `dev` | Active development. |

There is no `mamoru` branch in this repository.

## Requirements

- Minecraft 1.21.1, NeoForge 21.1+
- Java 21
- Optional: **Sengoku Jidai** 2.1.5 (combat integration)

## Notes

- No code changes were made in Round 8/9: the stealth helpers are not referenced by any active
  path; backstab/awareness fixes were applied to `sengoku-jidai-neoforge` (`mamoru`).
- Made by Mamoru.

# PF2e Afflictioner

**PF2e Afflictioner** is a FoundryVTT module that fully automates affliction management for the Pathfinder 2e system. It handles poisons, diseases, and curses according to official PF2e rules — including automatic save prompts, stage progression, condition stacking, treatment, and counteraction.

> **Current Version:** 1.4.0 | **Requires:** FoundryVTT v13+, PF2e System v7.0.0+

---

## What It Does

Without this module, tracking afflictions in PF2e requires the GM to manually remember when each token needs a save, what stage they're on, which conditions to apply, and when the affliction expires. PF2e Afflictioner automates all of this:

- **Detects** poison/disease/curse items when they're rolled in chat
- **Tracks** each affliction per token, including onset timers and stage
- **Prompts** saves at the right time (on the token's turn in combat, or via world time)
- **Applies** stage effects (conditions, damage, weakness) automatically
- **Handles** treatment via Medicine checks and counteraction via spells
- **Coats** weapons with injury poisons, with duration tracking and auto-expiration
- **Automates** PF2e feats (Fast Recovery, Pernicious Poison, Toxicologist, Vishkanya venoms, and more)
- **Visualizes** afflicted tokens with tint, monitor panel, and token tools integration

---

## Quick Navigation

| Topic | Description |
| --- | --- |
| [Installation](Installation) | How to install and configure the module |
| [Getting Started](Getting-Started) | Your first session with PF2e Afflictioner |
| [Settings](Settings) | All available settings explained |
| [Affliction Manager](Affliction-Manager) | The main UI for managing afflictions |
| [Auto-Detection](Auto-Detection) | How afflictions are detected from chat |
| [Stages & Progression](Affliction-Stages-and-Progression) | How stages work and advance/regress |
| [Saving Throws](Saving-Throws) | Save prompts, results, and save confirmation |
| [Conditions & Effects](Conditions-and-Effects) | How conditions, damage, and weakness are applied |
| [Treatment](Treatment-and-Medicine) | Medicine checks for treating afflictions |
| [Counteract](Counteract) | Counteracting afflictions with spells |
| [Weapon Coating](Weapon-Coating) | Applying poisons to weapons with duration tracking |
| [Feat Support](Feat-Support) | Automated PF2e feat integration |
| [Affliction Editor](Affliction-Editor) | Creating and editing custom affliction definitions |
| [Community Afflictions](Community-Afflictions) | Auto-imported bundled affliction data |
| [API Reference](API-Reference) | Public API for macro and module authors |
| [Multiplayer & Sync](Multiplayer-and-Sync) | How multiplayer synchronization works |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |

---

## Key Features at a Glance

- **Auto-detection** of poison, disease, and curse afflictions from item chat cards
- **Stage tracking** with onset, max duration, and per-stage effects
- **Condition stacking** following official PF2e rules (multiple sources, highest value wins)
- **Virulent trait** support (requires two consecutive successes to reduce a stage)
- **Multiple exposure** handling with poison/disease/curse-specific rules
- **Save Confirmation** — optional GM review before applying save consequences (useful for Hero Points)
- **Treatment bonuses** from Medicine checks (+4/+2/0/−2 by degree)
- **Counteract** support following official counteract rules (rank comparison, degree comparison)
- **Weapon Coating** — apply injury poisons to piercing/slashing weapons with configurable duration and auto-expiration
- **Feat Automation** — Blowgun Poisoner, Fast Recovery, Pernicious Poison, Toxicologist, and Vishkanya venoms
- **Community Afflictions** — bundled definitions that auto-import and can be customized
- **Anonymization** — hide affliction name and stage from players
- **Mysterious saves** — GM secretly rolls initial saves for unknown afflictions
- **Cross-client sync** via socketlib for full multiplayer support
- **Public API** for use in macros and other modules

---

## License & Credits

- **Author:** RoiLeaf
- **Dependencies:** [lib-wrapper](https://foundryvtt.com/packages/lib-wrapper), [socketlib](https://foundryvtt.com/packages/socketlib)
- **Repository:** [GitHub](https://github.com/RoiLeaf/pf2e-afflictioner)

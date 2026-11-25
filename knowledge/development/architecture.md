---
type: Architecture
title: Architecture and Command Coverage
description: Addon module layout and 150-preset command coverage.
tags: [architecture, modules, commands]
status: stable
generated: { by: "antigravity/gemini", at: "2026-11-25T14:50:00Z" }
sources:
  - id: toc
    resource: https://github.com/TortoiseBots/TortoiseGMManager/blob/main/TortoiseGMManager.toc
    title: Addon manifest
  - id: data-lua
    resource: https://github.com/TortoiseBots/TortoiseGMManager/blob/main/Data.lua
    title: Command catalogue and danger policy
---

# Project Structure

All addon files live at the repository root (manifest targets Vanilla interface `11200`):[^toc]

- `TortoiseGMManager.toc` — addon manifest
- `Data.lua` — command catalogue and danger policy[^data-lua]
- `Theme.lua` — shared visual system (colours, buttons, tabs, inputs, badges)
- `Core.lua` — execution, history, `.help`, and confirmation logic
- `Lookup.lua` — lookup lifecycle and `CHAT_MSG_SYSTEM` parser
- `UI.lua` — compact main palette and minimap launcher
- `ResultsUI.lua` — separate lookup-results browser
- `tests/` — `core_spec.lua`, `lookup_spec.lua`, `verify_server_catalog.py`

# Command Coverage

Coverage is **150 presets** with **21 SEARCH mappings**, validated against the Shyalya `playerbots-integration-gh` registry (commands absent from the registry are intentionally omitted):[^data-lua]

- GM mode, visibility, god mode, GPS, revive, replenish, repair, bank, mailbox, and combat utilities.
- Saved teleports, player teleport/summon, coordinate movement, hover, waterwalk, and taxi utilities.
- Items, item sets, spells, auras, cooldowns, skills, morph/demorph, and level changes.
- NPC and gameobject lookup, spawn, movement types, targeting, and deletion workflows.
- Quest and event management; item, spell, quest, creature, object, faction, skill, item-set, event, and player/account lookups.
- Save/reload/server info, moderation commands, and Shyalya commands (`.learn all_myspells`, `.learn all_recipes`, `.learn all_trainer`, `.learn all_items`).

Related: [Server Alignment and Checks](checks.md).

[^toc]: Addon manifest
[^data-lua]: Command catalogue and danger policy

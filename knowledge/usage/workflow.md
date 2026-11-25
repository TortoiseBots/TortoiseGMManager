---
type: Playbook
title: Features and Workflow
description: UI layout, categories, minimap controls, favourites, and step-by-step usage.
tags: [usage, ui, workflow, minimap]
status: stable
generated: { by: "antigravity/gemini", at: "2026-11-25T14:50:00Z" }
sources:
  - id: ui-lua
    resource: https://github.com/TortoiseBots/TortoiseGMManager/blob/main/UI.lua
    title: Main palette and minimap launcher
  - id: theme-lua
    resource: https://github.com/TortoiseBots/TortoiseGMManager/blob/main/Theme.lua
    title: Shared visual system
---

# Key Features

- **Compact palette:** Sized for 1024x768 Vanilla layouts using stock client textures (zero Ace/LibDBIcon dependencies).[^ui-lua]
- **Launcher and controls:** `/tgmm` or minimap icon (`Click` to toggle, `Shift-drag` to move). Window/minimap positions and starred favourites persist in `TortoiseGMManagerDB`. `Esc` closes via `UISpecialFrames`.
- **Categories and search:** `Fav`, `All`, `Travel`, `Player`, `World`, `Lookup`, `Admin`, and `Danger`. `Fav` opens by default when populated, otherwise `All`. **Filter actions** ranks by label without altering the executable command.
- **Visual system (`Theme.lua`):** Gold accent, semantic colours for lookup (blue), danger (red), and success (green), live target indicator, hover tooltips for detailed syntax/access levels, and `?` to request `.help <command>`.[^theme-lua]
- **Action modes:** Safe argument-free actions expose **RUN NOW**, state toggles expose **ON/OFF**, and parameterized actions open typed number/text/lookup controls with a read-only command preview.

# Basic Workflow

1. Target a player, NPC, or gameobject when the command is target-oriented.
2. Pick a category (or **All**) and filter by name.
3. Click **RUN NOW** / **ON/OFF**, or **CONFIGURE** to fill typed inputs.
4. For lookup-capable commands, enter a name or ID and press `Enter` or **SEARCH** (see [Lookup Browser](lookup-browser.md)).
5. Press **EXECUTE** (or `Enter`). Destructive commands require two clicks within 5 s (see [Safety Model](safety-model.md)).

[^ui-lua]: Main palette and minimap launcher
[^theme-lua]: Shared visual system

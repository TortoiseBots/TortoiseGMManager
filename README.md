<p align="center"><img src="docs/icon.png" alt="TortoiseGMManager icon" width="64"></p>

# TortoiseGMManager

A compact, Vanilla-native GM command manager for **Tortoise WoW 1.18.1** (client build `7272`). It turns dot-prefixed
server GM commands into a searchable in-game palette with server-backed lookups and two-click confirmation for
destructive actions.

> [!NOTE]
> **Client-side only.** The addon never connects directly to MariaDB and never bypasses server permissions — every
> command runs through the normal GM chat-command path.

<p align="center">
  <img src="docs/design-preview/search-configure.webp" alt="Command search and configure" width="440"><br>
  <sub><b>Search &amp; configure</b> — filter 150 presets as you type and preview the exact GM command before execution.</sub>
</p>

## Installation

1. Download the repository ZIP (or clone it) and place the folder into `<WoW>/Interface/AddOns/` so
   `TortoiseGMManager.toc` sits at `<WoW>/Interface/AddOns/TortoiseGMManager/TortoiseGMManager.toc`.
2. Restart the client, enable **TortoiseGMManager** in **AddOns** (enable **Load out of date AddOns** if prompted;
   targets interface `11200`).
3. Log into a GM character and click the minimap hammer icon (**Shift-drag** to move) or run `/tgmm`.

## Documentation

| Area | Topics |
|---|---|
| [Usage](knowledge/usage/index.md) | [Features & Workflow](knowledge/usage/workflow.md), [Lookup Browser](knowledge/usage/lookup-browser.md), [Safety Model](knowledge/usage/safety-model.md) |
| [Development](knowledge/development/index.md) | [Architecture & Command Coverage](knowledge/development/architecture.md), [Server Alignment & Checks](knowledge/development/checks.md) |

## Licence

Released under the [MIT License](LICENSE).

This is an unofficial community project made for educational purposes. It does not distribute game-client binaries or
extracted game data, and is not affiliated with Blizzard Entertainment or Turtle WoW.

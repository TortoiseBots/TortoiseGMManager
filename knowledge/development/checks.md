---
type: Playbook
title: Server Alignment and Checks
description: Shyalya server alignment, catalogue verification, and static/unit checks.
tags: [testing, verification, server-alignment]
status: stable
generated: { by: "antigravity/gemini", at: "2026-11-25T14:50:00Z" }
sources:
  - id: verify-script
    resource: https://github.com/TortoiseBots/TortoiseGMManager/blob/main/tests/verify_server_catalog.py
    title: Server command catalogue verifier
---

# Server Alignment

The command catalogue is aligned against `Shyalya/tortoise-wow` (`playerbots-integration-gh`, commit `a6510bc4d8ecc48eac2a1d9a3a8b0610924d12fc`), `tortoise-wow-stack/TortoiseWoWServer`, the `Penqle/tortoise-wow` lineage, and `TortoiseWoWKnowledgeBase`. Relevant server command tables live in `src/game/Chat/Chat.cpp`, `src/game/Commands/Commands.cpp`, and `src/game/ObjectMgr.cpp`.

`tests/verify_server_catalog.py` reconstructs the nested server command table and verifies all presets, `SEARCH` routes, and displayed access levels.[^verify-script]

# Development Checks

```bash
npx --yes --package fengari-node-cli fengari tests/core_spec.lua
npx --yes --package fengari-node-cli fengari tests/lookup_spec.lua
python3 tests/verify_server_catalog.py

npx --yes luaparse -q Data.lua
npx --yes luaparse -q Theme.lua
npx --yes luaparse -q Core.lua
npx --yes luaparse -q Lookup.lua
npx --yes luaparse -q UI.lua
npx --yes luaparse -q ResultsUI.lua
```

Related: [Architecture and Command Coverage](architecture.md).

[^verify-script]: Server command catalogue verifier

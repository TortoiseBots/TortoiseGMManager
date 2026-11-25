---
type: Reference
title: Database-Aware Lookup Browser
description: Server-backed CHAT_MSG_SYSTEM lookup workflow and result actions.
tags: [lookup, search, chat-parser]
status: stable
generated: { by: "antigravity/gemini", at: "2026-11-25T14:50:00Z" }
sources:
  - id: lookup-lua
    resource: https://github.com/TortoiseBots/TortoiseGMManager/blob/main/Lookup.lua
    title: Lookup lifecycle and CHAT_MSG_SYSTEM parser
  - id: results-ui
    resource: https://github.com/TortoiseBots/TortoiseGMManager/blob/main/ResultsUI.lua
    title: Lookup results browser window
---

# How Lookup Works

Lookup-capable actions expose a dedicated **ITEM/NAME OR ID** field and **SEARCH** button separate from the command bar:[^lookup-lua]

1. Numeric IDs compose the originating command immediately.
2. Names send a server-side lookup (e.g. `.lookup item thunderfury`).
3. `Lookup.lua` listens to `CHAT_MSG_SYSTEM` without monkey-patching `AddMessage` or suppressing server output, and populates the **Lookup Results** window (`ResultsUI.lua`) with name, type, and ID.[^results-ui]
4. Selecting a result displays the originating action, up to three editable modifiers (with keyboard input plus optional `-`/`+` buttons), validation, and an exact read-only command preview.

# Default Lookup Mappings

```text
item       -> .additem <id>
spell      -> .cast <id>
quest      -> .quest status <id>
creature   -> .go creature id <id>
gameobject -> .go object id <id>
event      -> .event info <id>
itemset    -> .additemset <id>
```

When **SEARCH** starts from a specific action (**Quest add**, **NPC add**, **Delete item**, **Add item set**, **Cast**, **Set skill**), the selected result loads back into that originating action. Standalone lookups stay informational; **LOAD COMMAND** is reserved for actions that cannot safely execute in place. Dangerous actions keep the two-click confirmation guard (see [Safety Model](safety-model.md)).

[^lookup-lua]: Lookup lifecycle and CHAT_MSG_SYSTEM parser
[^results-ui]: Lookup results browser window

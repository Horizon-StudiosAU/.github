# ARRAG

Grounded Arma Reforger / Enfusion EnScript for AI coding assistants.

ARRAG is a hosted [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server. It retrieves
real classes, members, RPCs, enums and replication patterns from Bohemia Interactive's official published
script corpus, and generates EnScript from that same grounding — so your assistant works from the actual
engine API surface instead of guessing at it.

- **Endpoint:** `https://mcp.horizonstudios.io/mcp`
- **Site / dashboard:** https://mcp.horizonstudios.io
- **Clients:** Claude Code, Cursor, Windsurf, or any MCP-capable assistant
- **Transport:** Streamable HTTP

> This repository is documentation for the hosted service. The server source is not included here.

## Contents

- [Setup](#setup)
- [Tools](#tools)
  - [Knowledge & retrieval](#knowledge--retrieval)
  - [Classes, members & enums](#classes-members--enums)
  - [Replication](#replication)
  - [Codegen](#codegen)
  - [Authoring references & validation](#authoring-references--validation)
  - [Operational](#operational)
- [Tiers](#tiers)
- [Corpus & freshness](#corpus--freshness)
- [Notes](#notes)

## Setup

**1 — Get an API key.** Sign in (Discord, GitHub or Google) at
[mcp.horizonstudios.io](https://mcp.horizonstudios.io), open your dashboard, and generate a key. Keys are
shown once and last up to 90 days.

**2 — Endpoint.** `https://mcp.horizonstudios.io/mcp` — Streamable HTTP. Authenticate with either an
`Authorization: Bearer <key>` or an `x-api-key: <key>` header.

**3 — Add it to your client.**

Claude Code:

```sh
claude mcp add --transport http arrag https://mcp.horizonstudios.io/mcp --header "x-api-key: YOUR_API_KEY"
```

Cursor / Windsurf / any `mcp.json`:

```json
{
  "mcpServers": {
    "arrag": {
      "url": "https://mcp.horizonstudios.io/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

When a key expires you'll start getting `401 Unauthorized` — generate a new key and update the header.

## Tools

23 tools. Every tool is a deterministic lookup or generator over the indexed corpus **except**
`ask_reforger`, which is the one generative (RAG) tool and the only one that draws down the monthly AI
limit. You don't invoke these directly — your assistant selects them from a natural-language request; the
reference below documents what each does and its parameters.

Common parameters: `module` accepts `Core`, `Game`, `GameCode`, `GameLib`, `Workbench*`, `Autotest`, or
`docs`. `source` accepts `bi` (official source code), `biki` (BI Community Wiki), `re-docs`
(reverse-engineering notes), or `config` (official `.conf` game configs).

### Knowledge & retrieval

#### `search_scripts`
Hybrid semantic + keyword search over the corpus. Returns ranked source chunks with file path and metadata.
`query` *(required)* · `module` · `kind` · `source` · `rplOnly` · `maxResults` *(1–50, default 12)*

#### `ask_reforger` *(metered)*
Natural-language question answered as a grounded, citation-backed response generated from retrieved corpus
chunks (RAG).
`question` *(required)* · `module` · `rplOnly`

#### `get_script`
Fetch the raw, verbatim source of a corpus file by key.
`path` *(required — e.g. `scripts/Game/GameMode/SCR_BaseGameMode.c`, `wiki/...`, `config/...`)* ·
`maxBytes` *(256–200000, default 60000)*

#### `find_symbol`
Fuzzy class lookup by partial name. Returns matches with base class, kind, module and defining file.
`query` *(required)* · `kind` · `module` · `limit` *(1–100, default 30)*

### Classes, members & enums

#### `describe_class`
Full detail for one class from the symbol index: base, kind, defining file, members (with attribute /
replicated flags), methods, RPCs, and its `...Class` companion. Exact, not fuzzy.
`name` *(required — exact class name)*

#### `describe_member`
Exact signature, flags and defining file for one member or method on a class.
`className` *(required)* · `member` *(required)*

#### `find_member`
Fuzzy: which classes expose a member or method named like X.
`name` *(required — name fragment)* · `kind` *(`member` | `method` | `any`, default `any`)* · `module` ·
`limit` *(1–100, default 30)*

#### `class_hierarchy`
A class's ancestor chain and its transitive descendant subclasses.
`name` *(required)* · `descendants` *(default true)*

#### `lookup_enum`
Look up an enum by exact name (returns its values) or search enums by fragment.
`name` *(exact name for full values)* · `query` *(fragment to search)* · `module` · `limit` *(1–100, default 40)*

### Replication

#### `find_rpcs`
List `[RplRpc]` methods across the corpus.
`className` · `rcver` · `channel` *(Reliable | Unreliable)* · `module` · `limit` *(1–200, default 60)*

#### `find_replicated_props`
List `[RplProp]` members across the corpus, including their `onRplName` callbacks.
`className` · `module` · `limit` *(1–200, default 60)*

#### `plan_replication`
Returns an ordered plan, generated EnScript (`[RplProp]` / `[RplRpc]`), and the warnings that apply to the
stated intent.
`intent` *(required)* · `mode` *(`property` | `rpc` | `both`, required)* · `rcver` · `reliable` ·
`serverOwnedEntity` · `className` · `props[]` · `rpcs[]`

#### `explain_replication`
Returns the encoded replication reference: authority model, RPC suffix grammar, primitives, authority API,
and `RplComponent` placement rules. *(no parameters)*

### Codegen

Scaffolders take the class name verbatim — pass your mod's own prefix, not `SCR_` (reserved for base-game
scripts). Output carries `// TODO` markers rather than invented APIs; run `validate_enscript` on anything
you hand-edit.

#### `scaffold_component`
A `ScriptComponent` plus its `...Class` companion, with `[Attribute]` editor properties, `[RplProp]` state
and `[RplRpc]` RPCs.
`className` *(required)* · `base` · `editorCategory` · `editorDescription` · `attributes[]` · `rplProps[]` ·
`rpcs[]` · `events[]` *(OnPostInit, EOnInit, EOnFrame, OnDelete)* · `emitConstructor` · `doc`

#### `scaffold_gamemode`
A `SCR_BaseGameMode` subclass plus companion, with lifecycle overrides (each calling `super`), replicated
state and editor attributes.
`className` *(required)* · `base` · `attributes[]` · `rplProps[]` · `overrides[]` · `doc` ·
`listOverrides` *(return the override catalog instead of generating)*

#### `scaffold_useraction`
A `ScriptedUserAction` subclass with the standard overrides and optional server→client action-data
replication.
`className` *(required)* · `base` · `attributes[]` · `overrides[]` · `actionName` · `withActionData` ·
`doc` · `listOverrides`

#### `scaffold_ui`
A `ChimeraMenuBase` handler **and** a matching `.layout` file, emitted in the engine's native brace
serialization (not XML), plus wiring notes.
`className` *(required)* · `base` · `title` · `subLayout` · `widgets[]` *(widget tree; containers may carry
`children`)* · `rowWidgets[]` *(optional repeated-row layout)* · `doc`

#### `scaffold_menu_binding`
The three-part wiring that links a menu handler to its layout: a `modded enum ChimeraMenuPreset` value, a
`chimeraMenus.conf` snippet, and an opener helper.
`className` *(required)* · `preset` · `layoutResource` · `openerClassName` · `openerMethod` · `doc`

### Authoring references & validation

#### `validate_enscript`
Lint an EnScript snippet for known silent-failure traps. `mode: "fix"` also returns a
deterministically-corrected snippet and lists what still needs manual attention.
`code` *(required, ≤200000 chars)* · `mode` *(`lint` | `fix`, default `lint`)*

#### `gui_reference`
The `.layout` authoring reference: widget class catalog (containers / leaf / list), `WidgetFlags`, and the
validation rules. *(no parameters)*

#### `attribute_reference`
The `[Attribute()]` / editor-property reference: params, validator rules and UIWidget kinds. *(no parameters)*

### Operational

#### `corpus_status`
The indexed commit SHA and date, latest known version tag, file / class / RPC / replicated-prop counts,
per-module breakdown, and the last sync result. *(no parameters)*

#### `sync_now`
Trigger an immediate incremental update from the BI repo (normally runs every 6 hours).
`force` *(default false — re-diff even when HEAD is unchanged)*

## Tiers

|                                                    | Free        | Pro           |
| -------------------------------------------------- | ----------- | ------------- |
| Deterministic tools (everything except `ask_reforger`) | Unlimited   | Unlimited     |
| `ask_reforger` (RAG)                               | 100 / month | 2,000 / month |
| API keys                                           | up to 5     | up to 5       |
| Price                                              | $0          | $15 / month   |

Bohemia's script corpus is never paywalled. See [pricing](https://mcp.horizonstudios.io/pricing) for
current details and to upgrade.

## Corpus & freshness

The corpus is built from Bohemia Interactive's official
[Arma Reforger Script-Diff](https://github.com/BohemiaInteractive/Arma-Reforger-Script-Diff) repository and
auto-syncs roughly every six hours. It also includes the official BI Community Wiki (workflow / tooling
pages) and the published `.conf` game configs. Call `corpus_status` to see exactly which commit and version
is indexed.

## Notes

- Independent project by Horizon Studios. Not affiliated with, endorsed by, or sponsored by Bohemia
  Interactive. It indexes Bohemia's publicly published material.
- This repository is documentation for the hosted service; the server source is not included here.

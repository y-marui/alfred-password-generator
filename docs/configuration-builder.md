---
description: "Reference for Alfred's Configuration Builder (userconfigurationconfig): entry keys, how variables reach the binary and native nodes, pointers to the per-widget reference, and this project's history and max_attempts variables."
---
# Alfred Configuration Builder

Alfred's Configuration Builder (`userconfigurationconfig` in `info.plist`) lets users
configure workflow settings through Alfred Preferences without editing plist files directly.

## Structure

Each entry in `userconfigurationconfig` is a dict with these top-level keys:

| Key | Required | Description |
|---|---|---|
| `type` | yes | Widget type (see below) |
| `label` | yes | Display name shown in Alfred Preferences |
| `variable` | yes | Environment variable name passed to scripts |
| `description` | no | Help text shown below the widget |
| `config` | yes | Type-specific settings (see per-type tables) |

Variable names in this project use **lowercase with underscores** (e.g. `history`).

## How variables reach scripts

Alfred sets each `variable` as an environment variable before running the script.
This workflow's Go binary doesn't read any of them directly — `history` is consumed
entirely by the native Conditional/Clipboard nodes in `workflow/info.plist` (see
`docs/architecture.md`). A future Config Builder variable the binary itself needs
would be read via `os.Getenv("variable_name")`, with an explicit fallback since the
variable may be unset before the user first opens Alfred Preferences:

```go
value := os.Getenv("my_variable")
if value == "" {
	value = "fallback"
}
```

Checkbox values are `"1"` (checked) or `""` empty string (unchecked) — not `"true"`/`"false"`.

```go
enabled := os.Getenv("history") == "1"
```

---

## Types

The per-type reference (XML examples and `config` keys) is maintained in the shared notes, not duplicated here:

- [`alfred-workflow-notes/configuration-builder.md`](alfred-workflow-notes/configuration-builder.md): `textfield`, `textarea`, `checkbox`
- [`alfred-workflow-notes/configuration-builder-selection-widgets.md`](alfred-workflow-notes/configuration-builder-selection-widgets.md): `popupbutton`, `filepicker`, `slider`

## This project's configuration

| Variable | Type | Default | Description |
|---|---|---|---|
| `history` | checkbox | `false` | Save generated passwords to Alfred's clipboard history |
| `max_attempts` | textfield | `100` | Max retries for the character-class diversity guarantee (`docs/specification.md`) |

## References

- [Alfred docs — Workflow Configuration](https://www.alfredapp.com/help/workflows/advanced/variables/#user-configuration)

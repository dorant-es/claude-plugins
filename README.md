# Claude Code Plugins

A curated Claude Code plugin marketplace for team use.

## Install

Add this marketplace to Claude Code once:

```
/plugin marketplace add dorant-es/claude-plugins
```

Then install any plugin:

```
/plugin install memory@fdorantesm-plugins
```

---

## Plugins

### memory

Continuous memory for Claude Code. Hooks into the session lifecycle to extract, summarize, and compress conversations into tiered daily logs. Claude starts every session knowing what happened yesterday.

**Based on:** [Digital-Process-Tools/claude-remember](https://github.com/Digital-Process-Tools/claude-remember) v0.7.2

#### How it works

```
tool use → save-session → extract → summarize (Haiku) → now.md
                                                           ↓ hourly
                                                       today-*.md
                                                           ↓ daily
                                                  recent.md + archive.md
```

Each layer compresses the one above. On session start, the context is injected automatically.

#### Requirements

- Python 3.9+
- Claude CLI with Haiku access
- Bash 4+
- `jq`

#### External storage (recommended)

By default memory files live inside the project (`.remember/`). To keep them out of the repo, create `~/.remember/config.json`:

```json
{ "data_dir": "~/.remember/{slug}" }
```

#### Commands

- `/remember` — write a handoff note before ending a session so the next one picks up where you left off

---

## Adding more plugins

Add the plugin code under `plugins/<name>/` with a `.claude-plugin/plugin.json`, then add an entry to `.claude-plugin/marketplace.json` with `"source": "./plugins/<name>"`.

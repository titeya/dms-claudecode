# Claude Code Usage

A [DMS (Dank Material Shell)](https://github.com/AvengeMedia/DankMaterialShell) plugin that monitors your Claude Code subscription usage directly from the taskbar.

![Screenshot](screenshot.png)

## Features

- **Taskbar pill** with circular progress ring showing 5-hour rate limit utilization
- **Detailed popout** with:
  - 5-hour and 7-day rate window utilization with countdown timers
  - Pacing indicator showing whether you're over or under a linear burn rate for each window (e.g. "6% over pace", "25% under pace")
  - Token consumption breakdown (today, calendar week, calendar month)
  - Estimated API cost per period (today, calendar week, calendar month) with automatic pricing from [LiteLLM](https://github.com/BerriAI/litellm)
  - Weekly activity bar chart (Monday–Sunday) with interactive hover tooltips (token count + cost)
  - Per-model token usage for the current calendar week with dynamic model family detection
  - All-time session and message statistics
- **Profile breakdown** — per-profile token/cost stats with a hybrid profile selector (tabs for up to 4 profiles, dropdown for more). Profiles are discovered automatically from:
  - `~/.claude` (the `default` profile)
  - [CCS](https://github.com/kaitranntt/ccs) instances in `~/.ccs/instances/`
  - [claude-code-profiles](https://github.com/felipeadeildo/claude-code-profiles) profiles in `~/.ccp/profiles/*.env` (the `CLAUDE_CONFIG_DIR` declared in each `.env` is used)
  - Any directory you add manually under **Custom Profiles** in the plugin settings
  - Profile overlay on the daily activity chart: grey bars show total usage, colored bars show the selected profile's share
  - Tooltip shows both total and per-profile token counts when a profile is selected
- **Automatic subscription detection** via the Anthropic OAuth API
- **Dynamic model pricing** — new Anthropic model families are detected automatically, no code changes needed
- **Currency support** — costs displayed in EUR for French locale, USD otherwise (exchange rate from ECB via [Frankfurter](https://www.frankfurter.app/))
- **Configurable refresh interval** (2 to 15 minutes)
- **Localization support** (English and French)

## Requirements

- [DMS Shell](https://github.com/AvengeMedia/DankMaterialShell)
- [jq](https://jqlang.github.io/jq/) (JSON processor)
- An active [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installation with OAuth credentials

## Installation

### From the DMS Plugin Registry

```
dms plugins install claudeCodeUsage
```

Or browse the plugin list in DMS Settings (`Mod + ,` > Plugins).

### Manual

Clone this repository into your DMS plugins directory:

```bash
git clone https://github.com/titeya/dms-claudecode \
  ~/.config/DankMaterialShell/plugins/claudeCodeUsage
```

Then restart DMS.

## Configuration

Open DMS Settings (`Mod + ,` > Plugins > Claude Code Usage) to adjust the refresh interval,
toggle pacing indicators, and register custom profiles.

### Custom Profiles

If you use a profile manager the plugin doesn't detect automatically, add it under
**Custom Profiles** with a name and a config directory path:

| Name | Config directory |
|------|------------------|
| `work` | `~/.ccp/data/work` |

The path is a `CLAUDE_CONFIG_DIR` — the folder that contains `projects/`, i.e. whatever
`~/.claude` is for the default profile. The plugin reads usage from `<path>/projects/`
and, when present, `<path>/.credentials.json` so rate limits are tracked per profile too.

Entries whose `projects/` folder doesn't exist are ignored, and a name already claimed by
an auto-detected profile is skipped.

## How It Works

The plugin runs a lightweight bash script at the configured interval that:

1. Reads your OAuth token from `~/.claude/.credentials.json`
2. Queries the Anthropic usage API for current rate limit status
3. Scans `<config dir>/projects/` for every discovered profile (see above) for token consumption statistics — each profile is processed in parallel
4. Fetches model pricing from LiteLLM and USD/EUR exchange rate from ECB (cached daily in `~/.claude/pricing-cache.json`)

Transcripts are read incrementally: the rows already extracted from each file are kept in `~/.cache/dms-claude-usage/`, so after the first scan a refresh only parses what was appended since. The folder can be deleted at any time; the next refresh rebuilds it.

API usage responses are cached for 2 minutes (`~/.claude/usage-cache.json`) to avoid rate limiting, with stale fallback on errors.

### Sign-in status

Rate limits (the 5-hour and 7-day windows) come from the Anthropic API using the OAuth token in `<config dir>/.credentials.json`, which is the Claude Code **CLI** login. The plugin only reads that file. It never writes or refreshes it, so the token is renewed whenever the CLI runs.

When that data can't be trusted, the popout shows a notice above the rate windows, dims the rings and the taskbar pill, and hides the pacing and countdown. The last known values are still shown, marked as old:

| Notice | Meaning |
|--------|---------|
| No Claude Code CLI login found | The profile has no `.credentials.json`. Run `claude /login`. |
| Claude Code login expired | The API rejected the token, or it is past its expiry. Run `claude` once to refresh it. |
| The usage API is rate limiting requests | The API answered HTTP 429. It recovers on its own. |
| Could not reach the usage API | Network error or an unexpected response. |

Token, cost and model statistics are read from the local session logs and keep working in every case. If you only use the Claude desktop app and never the CLI, there is no CLI login, so the rate-limit windows show the "No Claude Code CLI login found" notice until you sign in once with `claude /login`.

All data stays local. Network requests are limited to the official Anthropic API (usage), GitHub (LiteLLM pricing, once/day), and Frankfurter (exchange rate, once/day).

## License

[MIT](LICENSE)

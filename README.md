# Claude Code Usage Statistics

A self-hosted analytics dashboard for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Parses your local session transcripts, calculates hypothetical API costs, and generates an interactive HTML dashboard.

**_Disclaimer:_** _Unofficial, community-built tool. Not affiliated with or endorsed by Anthropic._

> **Upgrading from 0.8.x?** Your existing `config.json` keeps working and no migration step is required. See [MIGRATION.md](MIGRATION.md) for what changed, including how to restore the previous color scheme.

## What you get

<table>
  <tr>
    <td><a href="docs/images/claude-code-stats-01.jpeg"><img src="docs/images/claude-code-stats-01.jpeg" width="380" alt="Token & API Value"></a></td>
    <td><a href="docs/images/claude-code-stats-02.jpeg"><img src="docs/images/claude-code-stats-02.jpeg" width="380" alt="Plan & Billing"></a></td>
  </tr>
  <tr>
    <td><a href="docs/images/claude-code-stats-06.jpeg"><img src="docs/images/claude-code-stats-06.jpeg" width="380" alt="Sessions"></a></td>
    <td><a href="docs/images/claude-code-stats-07.jpeg"><img src="docs/images/claude-code-stats-07.jpeg" width="380" alt="Insights & System"></a></td>
  </tr>
  <tr>
    <td><a href="docs/images/claude-code-stats-04.jpeg"><img src="docs/images/claude-code-stats-04.jpeg" width="380" alt="Token & API Value (dark mode)"></a></td>
    <td><a href="docs/images/claude-code-stats-05.jpeg"><img src="docs/images/claude-code-stats-05.jpeg" width="380" alt="Insights & System (dark mode)"></a></td>
  </tr>
</table>

Highlights:

- **Five focused tabs** - Token & API Value, Plan & Billing, Activity & Projects, Sessions, Insights & System; card-based interface with light / dark themes
- **Cost & token analytics** - API-equivalent cost, full token breakdown (input / output / cache-read / cache-write), cache efficiency, plan vs. actual usage
- **Metric toggle** - Switch the daily and cumulative charts between USD, your billing currency, and consumed tokens (input + output); the money KPI follows along
- **Cache health & anomaly detection** - Idle-gap (TTL) overhead tracking plus detection of no-gap cache invalidations like the 2026 Claude Code cache bugs, with a per-day flush chart as an early-warning signal
- **Session replay & table** - Interactive node-graph with timeline playback, plus a searchable, sortable session table with CSV / XLSX / Markdown / ZIP export
- **Multi-attribute filtering** - Range sliders for tokens, cost, duration, tool calls, agent dispatches, errors; one-click presets and persistent state across reloads
- **Limits & plan recommendation (beta)** - Detects rate-limit and server-overload events from transcripts, 5-hour window and weekly tracking, empirically calibrated plan suggestion (Pro / Max / Ultra; Ultra has no 5-hour limit since 2026-10-30)
- **Experiment IDs** - Shows which server-side experiment Anthropic assigned you and whether Claude worked measurably differently under it, compared with your own interactive replies at the same effort level, with session-based confidence intervals and p-values, see [Experiment IDs](#experiment-ids)
- **Per-tool token attribution** - Output tokens and cost broken out by tool per session, plus a separate reasoning bucket; live-recomputed donut on the dashboard
- **Privacy** - F2 anonymization mode for screenshots, `--no-memories` flag to exclude project memory content
- **Accessibility** - A colorblind chart palette (`"palette": "colorblind"`), validated for red-green color vision deficiency; every chart color is a CSS token, see [Palettes](#palettes)
- **Theming** - Light / dark / system theme, optional `custom.css` recolors the UI and charts live without touching source; a legacy preset restores the pre-1.1.0 chart colors
- **Multi-user / migration** - Merge multiple `~/.claude` directories or import data from old machines; automatic session deduplication

### Experiment IDs

Anthropic runs server-side experiments on part of its users. Claude Code writes the ID you were assigned into your session logs. The dashboard groups your replies by that ID and compares them with your interactive replies (CLI, desktop app, VS Code; SDK runs excluded) of the same model without a recorded experiment ID around the same time, reweighted to the same effort mix. You find it under **Insights & System > Experiments**, and the session table has an "Experiment" column that shows which ID a session ran under.

For each ID and model you get a card, and the card gives a verdict:

- **What is compared.** Only interactive use counts on both sides: a person working in a terminal, a desktop app or an editor. SDK-driven runs are left out, because they behave very differently from interactive use and would mask the effect. The baseline is the same model without a recorded experiment ID, within 14 days around the experiment's dates. The card names the days the baseline actually has replies on, and says so when they all lie before the ID started (a before/after comparison, not the same days). The card shows how many SDK replies it left out.
- **Same effort level.** Claude Code records the effort level of a reply (low, medium, high, xhigh, max) in newer versions, and the effort level changes behaviour a lot. So each row reweights the baseline to the ID side's mix of that row's own base (for example tool replies or Bash commands) over the effort levels both sides have. Replies at an effort level the baseline lacks are not compared; the card says how many. The per-session rows are not reweighted.
- **Four behaviour measures decide the verdict:** replies with 2+ tool calls, median Bash command length, the text-first share (of the replies that use tools, how many start with text) and median output tokens per reply. "Behaviour changed" means at least two of the four moved by 40% or more with p < 0.05, with at least 200 replies and at least 5 sessions on each side; otherwise you see "No clear effect" or "Too little data". A measure only counts when at least 30 events back it (for example 30 Bash commands on each side); with fewer, its change reads "too few events", and when fewer than 2 behaviour measures can be compared the verdict is "Too little data" as well.
- **Confidence intervals and p-values count sessions, not replies.** Replies of one session are not independent of each other, so each row shows a 95% interval and a p-value that treat the session as the unit. Medians of single replies are histogram-based (within about 2%); per-session medians are exact.
- **Replies late in a session are dropped.** A session carries the ID it started with, and experiments can change on the server while a session runs. Replies more than 7 days after the session start are therefore left out, and the card shows how many.
- **More rows for context, not for the verdict.** Cost per reply, a "per session" group (median cost, replies, prompts, tool calls and active minutes, plus cost per prompt) and a "quality proxies" group (tool calls ending in an error, repeated identical tool calls, tool calls you rejected, prompts that interrupted a reply, prompts that look like corrections, edits of a file already edited). Corrections are short prompts that contain a word from `experiments.correction_words` (see [Configuration](#configuration)). These are hints, not a quality verdict. Cost per reply, cost per prompt and the quality proxies show a change only with at least 30 events in their base on each side (for example 30 tool calls) and, for a rate, at least 30 counted events on one side (for example 30 tool errors); otherwise the change reads "too few events".
- **Thinking tokens per effort level.** A table below the cards shows the mean thinking tokens per reply for each ID and effort level, among replies that report thinking tokens (hover a cell for the median and the share of replies with any thinking). Cells with fewer than 20 such replies are left out.

The section always covers your full history and ignores the date and project filters. To share a clean view, tick "Hide cards with too little data" above the cards; the dashboard remembers the setting in your browser. In the F2 screenshot mode the section shows only shortened IDs and no tooltips with the full ID.

Read it with these caveats in mind:

- The work you did differed between the periods, so a difference is a hint, not proof.
- It measures how the model worked, not whether the results were better.
- Effort and thinking tokens are only recorded by newer Claude Code versions. Replies without an effort level form their own "unknown" group, and the thinking table only covers replies that report thinking tokens.
- Per-session and per-prompt rows only count the card's model: replies of other models in the same session are left out, and each prompt counts toward the model that gave the first reply to it. A session that switched models is split between cards, so a model that rarely answered a prompt first can show few or no prompts per session.
- Baseline sessions only count their replies inside the baseline window: a session that runs across the edge of the window enters the per-session rows with the part inside it.
- Repeated identical tool calls leave out the task list of the Claude app (`update_plan`, `wrap_up`), which repeats its input by design.
- "Current assignment" comes from this machine's `~/.claude.json` only.
- Older Claude Code versions and API-key setups may not write experiment IDs; the section then shows an empty state.

<details>
<summary><b>Full feature list</b></summary>

#### Filtering & navigation

- Global time-range filter (All / 7D / 30D / 90D / 1Y) and project search across the whole dashboard
- Plan-cost reference rescales proportionally to the selected range
- Hash-based deep links for tabs (e.g. `index.html#sessions`) survive a full page reload
- Mobile-responsive layout; data tables become stacked, labeled cards on small screens
- Universal column sorting on every data table; resizable columns (drag to size, double-click to auto-fit) on the project and plans tables

#### Token & API Value

- KPI band at the top of the tab: API equivalent (with savings delta), sessions, messages, output tokens, cache hit rate
- Metric toggle **USD / billing currency / Tokens** for the daily by-model chart and the cumulative chart: the token view counts input + output (cache excluded), the currency view converts with your per-billing-cycle exchange rate, and the API-equivalent KPI follows the selected currency
- Daily API value by model (stacked), cumulative curve, API value by token type, model detail table
- Daily and cumulative series are bucketed by the day work actually happened: a session spanning midnight has its tokens, cost, and messages split across the real calendar days
- Estimated-pricing notice when a model in your data is missing from the price table

#### Plan & Billing

- Cost savings analysis vs. your subscription plan: savings, ROI, and cost-per-day per billing cycle
- Per-billing-cycle slicing (monthly cycles even for annual plans)
- In-progress billing period framed with its real end date, spend so far, and a projected end-of-cycle API value / ROI
- USD / local-currency toggle
- Limits timeline integrated into the tab, so rate-limit events appear in billing context

#### Activity & Projects

- GitHub-style activity heatmap
- Message patterns: hourly, weekday, daily messages and sessions in one dual-axis chart; hour-of-day and weekday are attributed to each message's actual local timestamp, so off-hours and multi-day sessions land in the right bucket
- Top projects table with per-project detail pages including memories and workflow timeline

#### Sessions

- Expandable filter panel with range sliders + number inputs for tokens, cost, duration, message count, cache efficiency, tool calls, agent dispatches, errors
- One-click presets ("long sessions", "high-cost sessions", etc.)
- Free-text search across project / session id
- Active-filter chip row with per-chip clear; state persists across reloads
- Sortable, resizable session table with a column chooser (gear menu), a totals row over all filtered sessions and an Experiment column; sessions that span more than one calendar day are badged in the date column
- Per-session detail pages with chat replay and Markdown / CSV / XLSX / ZIP export
- Per-session cache-efficiency badge and flush counter
- Chat replay marks errors, compactions, slash commands, interrupts, and rejected tool calls; multi-select event filters, a thinking indicator, and output tokens attributed to each slash command
- Chat replay inserts day-divider rows for multi-day sessions, and the date carries into the copy-to-clipboard and Markdown exports

#### Session flow visualization

- Interactive canvas-based replay with node graph and particle animations
- User node + bidirectional message flow, Chat node with wait-time indicator
- Play/pause timeline (starts paused), fullscreen mode, live message and tool-call counters
- Theme-aware canvas (grid, nodes, icons switch with the theme)

#### Token attribution

- Per-tool output tokens and cost split per session, plus a separate reasoning bucket
- Dashboard donut for tool-share that recomputes live when filters change
- Largest-remainder allocation prevents fractional drift across many small turns

#### Limits (beta)

- Rate-limit and server-overload events detected from transcripts; legend distinguishes explicit API markers from heuristic signals
- 5-hour rolling-window tracker (matches Anthropic's enforcement for Pro and Max; Ultra has no 5-hour limit since 2026-10-30)
- Weekly hit-count summary
- Idle-gap correlation with short / medium / long buckets
- Plan recommendation (Pro / Max / Ultra) with caps calibrated from the windows that actually hit a limit

#### Insights & System

- Numbered sub-navigation: Cache & Tokens, Agents, Errors & Reliability, Tools & Plugins, Storage & Files, Workflows, Experiments
- Cache & Tokens: cache-efficiency KPIs and per-day box plot, output-token share by tool, output tokens by activity, plus the cache anomaly card (idle-gap overhead and no-gap flush events) and a "Cache Flushes per Day" chart
- Cache anomaly detection separates TTL/idle-gap flushes from no-gap invalidations (the cache was rebuilt although it cannot have expired - the pattern behind the 2026 Claude Code cache bugs); compaction rebuilds are excluded to avoid false alarms
- Agents: subagent type and dispatch distribution, task overview
- Errors & Reliability: error breakdown by source (backend / tool / user / hook), category, and tool
- Tools & Plugins: tool usage, installed plugins
- Storage & Files: storage breakdown, file snapshots, todos
- Workflows: plan-mode plans table, skills and hooks, git operations
- Experiments: server-side experiment IDs from the session logs, timeline, current assignment, per-ID comparison against interactive replies of the same model without a recorded ID at the same effort mix (behaviour, per-session and quality-proxy rows with 95% intervals and p-values), and a thinking-tokens-per-effort table

#### Theming

- Light / dark / system theme toggle
- Optional `public/custom.css` overrides colors and fonts; the example file ships every build, and accent changes recolor the UI and charts live without a rebuild

#### Privacy

- F2 anonymization mode (extends to source labels, plan titles, skills, hooks, project memories)
- `--no-memories` flag excludes project memory content from the build
- Configurable display name, empty-session filter, optional Session Flow hide-switch

</details>

## Quick Start

1. **Clone the repository**

   ```bash
   git clone https://github.com/AeternaLabsHQ/claude-code-stats.git
   cd claude-code-stats
   ```

2. **Create your configuration**

   ```bash
   cp config.example.json config.json
   ```

   Edit `config.json` to match your subscription plan and preferences.

3. **Run the extractor**

   ```bash
   python3 extract_stats.py
   ```

4. **Open the dashboard**
   ```bash
   open public/index.html      # macOS
   xdg-open public/index.html  # Linux
   start public/index.html     # Windows
   ```

## Configuration

See [`config.example.json`](config.example.json) for all options:

| Key                  | Type     | Default     | Description                                                                  |
| -------------------- | -------- | ----------- | ---------------------------------------------------------------------------- |
| `language`           | `string` | `"en"`      | UI language (`"en"` or `"de"`)                                               |
| `display_name`       | `string` | `""`        | Account name shown in the dashboard header (overrides the auto-detected one) |
| `source_label`       | `string` | `"current"` | Label for the local `~/.claude` source in session metadata                   |
| `week_anchor`        | `string` | `"mon"`     | Weekday (`"mon"`..`"sun"`) your weekly rate limit resets on; sets the weekly bucketing for the limits tracker and the week markers on the charts |
| `hide_session_flow`  | `bool`   | `false`     | Hide the Session Flow visualization (for screenshots/recordings)             |
| `palette`            | `string` | `"default"` | Chart color palette (`"default"` or `"colorblind"`); the colorblind palette is validated for red-green color vision deficiency, see [Palettes](#palettes) |
| `favicon`            | `string` | `"terracotta"` | Favicon color (`"terracotta"` or `"indigo"`)                              |
| `plan_history`       | `array`  | `[]`        | Your subscription plan history                                               |
| `plan_capacity_override_pro_usd` | `number` | `null` | Manual per-window USD capacity of the Pro tier for the plan recommendation; overrides the empirical calibration (Max / Ultra scale ×5 / ×20) |
| `ultra_no_5h_limit_from` | `string\|null` | `"2026-10-30"` | From this date the Ultra plan (formerly Max 20x) has no 5-hour limit in the plan recommendation; set `null` if your Ultra account is not verified yet and still has a 5-hour limit |
| `experiments.correction_words` | `array` | 12 English and German words | Words that mark a short prompt (up to 160 characters) as a correction in the Experiments quality proxies, matched case-insensitively on word boundaries (curly apostrophes count as straight ones). An empty list `[]` disables correction counting; changing the list rescans your logs once |
| `migration.enabled`  | `bool`   | `false`     | Enable data from a migration backup                                          |
| `migration.label`    | `string` | `""`        | Label for migrated sessions (e.g. `"archive:laptop"`)                        |
| `migration.dir`      | `string` | `null`      | Path to migration backup directory                                           |
| `additional_sources` | `array`  | `[]`        | Extra `~/.claude` directories to merge (multi-user)                          |

### Palettes

All chart colors are CSS tokens, and the dashboard ships two validated palettes:

- `default` - more distinguishable than before, one hue per model family, with lightness steps per version
- `colorblind` - validated for protanopia and deuteranopia, with wide lightness steps between versions, activated with `"palette": "colorblind"`
- the legacy preset - the previous colors, restored by uncommenting the "LEGACY PALETTE" block in `public/custom.css.example` into `public/custom.css` (no rebuild needed)

![Chart palettes: default and colorblind, light and dark, with a red-green deficiency simulation](docs/images/palettes.png)

If you want your own palette, see `custom.css.example` for every token name. `"favicon": "indigo"` restores the previous favicon look.

### Plan History

Each entry in `plan_history` represents a subscription period:

```json
{
  "plan": "Ultra",
  "start": "2026-04-27",
  "end": null,
  "cost_local": 214.2,
  "currency_symbol": "€",
  "cost_usd": 200.0,
  "billing_day": 27,
  "billing_cycle": "monthly"
}
```

- `plan` accepts `"Pro"`, `"Max"` (formerly Max 5x) and `"Ultra"` (formerly Max 20x); the old names `"Max 5x"` and `"Max 20x"` keep working. Since 2026-10-30 Ultra has no 5-hour limit for verified accounts (see `ultra_no_5h_limit_from`). Independent of that key, Ultra's weekly allowance counts as 10x Pro from 2026-10-30 on
- `end: null` means the plan is currently active
- `cost_local` + `currency_symbol` are display values (what you actually pay, in any currency). The legacy field `cost_eur` is still accepted as a fallback
- `cost_usd` drives the savings / ROI math against API-equivalent value
- `billing_day` determines billing cycle boundaries for cost analysis
- `billing_cycle` is `"monthly"` (default) or `"annual"`. Annual plans are sliced into 12 monthly cycles so a yearly upfront payment doesn't dominate a single chart bar

### Migration Support

If you migrated Claude Code data from another machine, you can include that historical data:

```json
{
  "migration": {
    "enabled": true,
    "dir": "~/backups/old-machine",
    "claude_dir_name": ".claude-windows",
    "dot_claude_json_name": ".claude-windows.json"
  }
}
```

The script deduplicates sessions across both sources automatically.

### Multi-User / Additional Sources

To include Claude Code data from other users on the same machine (or any additional `~/.claude` directory), add them to `additional_sources`:

```json
{
  "additional_sources": [
    {
      "label": "alice",
      "claude_dir": "/home/alice/.claude",
      "dot_claude_json": "/home/alice/.claude.json",
      "sudo_user": "alice"
    }
  ]
}
```

- `label` - Identifies the source in session metadata
- `claude_dir` - Path to the user's `.claude` directory
- `dot_claude_json` - _(optional)_ Path to their `.claude.json` file
- `sudo_user` - _(optional)_ Run reads from this source as the given user via passwordless `sudo` (useful when the running user has no direct read access; requires a sudoers rule)

When `sudo_user` is omitted the running user needs direct read access to the referenced directories. Sessions are deduplicated and all data (sessions, plans, todos, telemetry, etc.) is merged into the dashboard.

#### Data from another machine (e.g. Windows)

Sources only need to be local directories, so data from other machines has to be mirrored first. On Windows 10/11 the built-in OpenSSH server and `tar.exe` (bsdtar) are enough to pull the relevant files incrementally from Linux, without installing anything on the Windows side:

```bash
# since = unix timestamp of the last successful pull (0 for the first run)
ssh winbox "tar -cf - -C C:/Users/<user> --newer-mtime @$since .claude/projects .claude/history.jsonl .claude.json" \
  | tar -xf - -C ~/winbox-claude
```

Then add `~/winbox-claude/.claude` (and `~/winbox-claude/.claude.json`) as an additional source. Each machine gets its own `label`, so it shows up separately in the session table's source filter. Never copy `.claude/.credentials.json`.

## Library Usage (`claudestats_core`)

The calibrated domain logic (costs, cache anomalies, limits, attribution) is available as a stdlib-only package `claudestats_core`. `extract_stats.py` is the CLI driver on top of it; other consumers can install the package directly:

```bash
pip install "claudestats-core @ git+https://github.com/AeternaLabsHQ/claude-code-stats@v1.4.1"
```

Settings (week anchor, plan history, locale) are configured via `claudestats_core.settings.configure(...)`; without a call, sensible defaults apply.

## Custom Styling

You can recolor the dashboard without editing the source. Every build ships `public/custom.css.example` with the full list of overridable design tokens (the new design plus the legacy chart variables) for light, dark, and `prefers-color-scheme`.

```bash
cp public/custom.css.example public/custom.css
# then edit public/custom.css
```

The generated pages load `public/custom.css` _after_ the inlined stylesheet, so any rule you put there wins the cascade. The builder only creates `public/custom.css` when it does not already exist, so your edits survive every rebuild.

The example file also ships ready-made accent presets. `Classic Indigo` restores the color scheme used up to 0.8.x; uncomment the block and reload, no rebuild needed.

> [!IMPORTANT]
> Theme variables are scoped to `html.theme-light .vc`, `html.theme-dark .vc`, and `body.vc-page`. Target those selectors (not bare `.vc`) or your overrides will lose specificity to the built-in theme rules. The example file shows the right shape.

## Output

The script generates files in the `public/` directory:

- `index.html` - Interactive dashboard (open in any browser)
- `dashboard_data.json` - Raw aggregated data (for custom analysis)
- `custom.css` / `custom.css.example` - Your styling overrides and the reference token list (see [Custom Styling](#custom-styling))
- `projects/` - Per-project detail pages
- `sessions/` - Per-session detail pages with chat replay

Deploying only `index.html` produces a dashboard with broken detail-page links and no theming. Copy the whole `public/` directory.

## Incremental Scans

Transcripts are append-only: between two runs a handful of them grow and the rest are byte-for-byte identical. The scan cache in `.cache/` keeps the merged session state from the last run, so a repeat run only re-reads the transcripts that actually moved and only re-renders the session and project pages whose content changed. On a large history that turns a two-minute run into well under half a minute.

Untouched pages keep their timestamp as well as their contents, so an `rsync`-based deploy skips them too - the upload shrinks along with the run.

Cached numbers are only reused while the code that produced them is unchanged. The cache key is a hash over `extract_stats.py`, `claudestats_core/`, `templates/`, `locales/` and your `config.json`, so editing the parser, adding a model to the pricing table or changing your plan history discards the whole cache automatically. There is no list of inputs to keep in sync and nothing to remember to bump.

```bash
python3 extract_stats.py --no-cache      # ignore and do not write the cache
python3 extract_stats.py --verify-cache  # prove a cached run matches a cold one
```

`--verify-cache` parses the corpus warm and cold and compares every session, reporting any that disagree. Sessions that are still being written while it runs are detected and excluded, so it can be used on a machine that is in use. Deleting `.cache/` is always safe; the next run rebuilds it.

## Automation

To auto-refresh the dashboard periodically:

```bash
*/10 * * * * cd /path/to/claude-stats && python3 extract_stats.py >> update.log 2>&1
```

## Security & Privacy

> [!WARNING]
> The generated dashboard may contain **sensitive data**: source code snippets, file paths, API keys, project memories, conversation history, and internal notes. **Do not publish the output to the public internet or any unsecured location.** Use authentication or keep it local. Use `--no-memories` to exclude project memory content. Press `F2` in the dashboard to toggle anonymization mode for screenshots.

## Preventing Claude Code from Deleting Session Data

Claude Code **automatically deletes session transcript files older than 30 days** on every startup ([docs](https://docs.anthropic.com/en/docs/claude-code/overview#application-data)). Your `history.jsonl` (prompt recall) is kept, but the detailed JSONL transcripts in `~/.claude/projects/` - which this dashboard depends on for cost calculation, token breakdowns, and session replay - are permanently removed.

To preserve your data, add `cleanupPeriodDays` to your `~/.claude/settings.json` ([settings reference](https://docs.anthropic.com/en/docs/claude-code/settings#available-settings)):

```json
{
  "cleanupPeriodDays": 99999
}
```

> [!CAUTION]
> Without this setting, you will silently lose historical session data every time Claude Code starts. There is no recovery mechanism - once the files are deleted, the cost and token data they contained is gone. If you use `additional_sources` or `migration`, apply this setting on every machine.

> [!NOTE]
> Do not set the value to `0` - this disables transcript persistence entirely ([#23710](https://github.com/anthropics/claude-code/issues/23710)). The minimum allowed value is `1`.

## Requirements

- Python 3.10+
- No external dependencies (stdlib only)
- Claude Code installed with session data in `~/.claude/`

## Localization

The dashboard supports English and German. Set `"language": "en"` or `"language": "de"` in your `config.json`.

To add a new language, create a file in `locales/` following the structure of [`locales/en.json`](locales/en.json).

## Changelog

See [`CHANGELOG.md`](CHANGELOG.md) for the full release history.

## License

[MIT](LICENSE). Copyright (c) 2026 Aeterna Labs.

The bundled fonts (Manrope, JetBrains Mono) are licensed separately under the [SIL Open Font License 1.1](assets/fonts/OFL-Manrope.txt); see [`assets/fonts/README.md`](assets/fonts/README.md).

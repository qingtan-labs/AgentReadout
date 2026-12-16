# Privacy

This notice covers AgentTick 2.1.1. The previous release, AgentTick 2.1.0, has a [separate privacy notice](https://github.com/qingtan-labs/AgentTick/blob/v2.1.0/PRIVACY.md).

## Data the app reads

The app locates a Codex executable already installed on the Mac and requests the account rate-limit summary through the local `app-server` stdio interface. The response is normalized to usage percentages, reset timestamps, window durations, and an explicit plan label when available.

AgentTick reads five-hour and seven-day quota samples from Claude Desktop’s local `plan-usage-history.json`. Optionally, Claude Code can send the `rate_limits` fields of its documented status line to the bundled AgentTickStatusLine helper. The app selects the newest valid observation from either source. Each window and its available reset time come from that observation. The sample time remains visible when the data ages.

Pausing Claude quota sync stops new reads and prevents the status-line helper from writing new samples. A previous observation can remain visible as old data for the selected retention period. To disconnect the optional helper, restore your previous `statusLine` command or remove the added setting in Claude Code.

## Data the app stores

AgentTick automatically detects the separately installed Google Antigravity CLI, which supplies quota with `agy usage --json` and manages its own Google sign-in. You can pause sync under Settings → Services → Antigravity → Manage. AgentTick retains only model-group labels, reported percentages, reset times, and the latest successful refresh. It also extracts the documented `plan_tier` field with a session-only CLI configuration and keeps the verified label in memory. The session sends no prompt and the app does not keep its terminal output or the other status fields. The last normalized snapshot remains in local preferences when sync is paused.

Codex membership labels come from the quota response. For Claude Desktop, the app compares the sample’s organization with the local profile in `~/.claude.json` and shows an available plan only when the organizations match and the profile is less than seven days old. The status-line input carries no plan. Account identifiers are compared in memory only.

The following values are stored in the app's macOS UserDefaults domain:

- normalized usage-window percentages;
- recognized membership labels (not account identifiers or emails);
- reset timestamps and window durations;
- the last successful refresh time;
- the selected menu-bar and desktop-widget display modes;
- the selected provider and any explicit pause or resume choice for Codex, Claude, and Antigravity quota sync;
- the shared quota display retention setting. AgentTick keeps one normalized quota snapshot per service. The setting hides old automatic values after the selected period, three calendar months by default.
- whether automatic update checks are enabled and the time of the last check.
- up to 24 hours of normalized quota samples (provider, observed time, period, remaining percentage, reset time), in five-minute buckets. Antigravity samples include the model group with the lowest remaining quota for each period. This recording can be disabled or cleared independently;
- low-quota notification preferences and per-window threshold deduplication state, including the model group for Antigravity. Notifications are off by default and require system authorization. No sound is requested.

## Daily Token activity

While AgentTick is running, it requests `account/usage/read` through the locally installed Codex app-server at launch, about every 30 minutes, and on manual refresh, so the Daily Token desktop widget can update without opening the statistics window. Only official daily token buckets and five numeric summary fields are retained: lifetime tokens, peak daily tokens, longest single turn duration, current streak and longest streak. Thread-level details are discarded. This request can contact OpenAI using the existing Codex sign-in.

When the statistics window is open, the page reads only an existing Claude Code `stats-cache.json` under `CLAUDE_CONFIG_DIR` or `~/.claude`, limited to 8 MB and the `dailyModelTokens` aggregate. Background widget updates do not read this Claude cache. AgentTick does not create or rebuild it. Its coverage follows the source's local records and may include previous accounts on this Mac; it is not an account-wide Claude total. No session logs are scanned. Missing, malformed or unavailable source data stays unavailable, rather than becoming a fabricated zero. Dates and update coverage are shown as supplied by the source. AgentTick does not save a separate daily usage history; the WidgetKit extension may cache one latest normalized snapshot for offline display. No prices are shown and no cache-hit ratio is inferred from daily totals. The separate, optional 24-hour quota trend still uses AgentTick's own samples and is off by default for new installs.

Login startup is controlled by a per-user LaunchAgent property list. Fresh installs default to off; upgrades preserve the existing RunAtLoad choice. Changing it affects the next login and does not terminate the currently running app.

## Data the app does not collect

AgentTick does not collect prompts or conversation history, look up subscription credentials, or read browser cookies, passwords or API keys. The optional status-line helper extracts only numeric quota fields. An existing status-line command can still receive its usual input. AgentTick has no analytics, advertising, crash-reporting service or developer-operated backend.

## Network behavior

Scheduled update checks contact the public GitHub Releases API for `qingtan-labs/AgentTick` at most once a day. You can also check on demand. When the release includes `update.json`, the check reads it to compare the build number as well as the version. Choosing Install downloads the release archive and `SHA256SUMS`. AgentTick verifies the published SHA-256, bundle identity, version and code-signing integrity before replacement. You can turn scheduled checks off in Settings.

On macOS 14+, native widgets ask the running menu-bar app for normalized data over `127.0.0.1:38429`. The server listens only on the local loopback interface and serves quota percentages, window durations, reset timestamps, last-update time, recognized membership labels, the latest seven Codex daily Token aggregates and the five numeric official summary metrics. It does not serve credentials, account identifiers, email addresses, prompts, conversation content, or raw Codex responses. Other programs running under the same Mac may reach this local endpoint, so these quota and Token aggregates should not be treated as secret data.

The locally installed Codex component may communicate with OpenAI using the account already configured on the Mac in order to return current usage data. That communication is governed by the user's OpenAI agreement and settings.

The locally installed Antigravity CLI may communicate with Google when querying quota. AgentTick shares only normalized model quota data with its local widget extension.

AgentTick reads Claude quota entirely on the Mac. Claude Desktop records usage at its own cadence and omits reset times. Eligible Claude Code sessions may include percentages and reset times after their first API response. The helper writes only the observation time and available quota fields to `~/Library/Application Support/AgentTick/claude-statusline.json` with owner-only permissions. Users can remove the file after disconnecting the helper. Details of the upstream fields are in [Claude Code’s status-line documentation](https://code.claude.com/docs/en/statusline).

## Manual values and removal

Manual quota values stay in the same local UserDefaults domain. Uninstalling the application does not automatically erase preferences. Remove them separately with:

```bash
defaults delete com.qingtanlabs.gaugeforcodex
defaults delete group.com.qingtanlabs.gaugeforcodex
```

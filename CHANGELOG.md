# Release notes

## [AgentReadout 2.0.2](https://github.com/qingtan-labs/AgentReadout/releases/tag/v2.0.2)

Daily Token widgets now use their own refresh schedule and advance the seven-day chart at midnight. Quota updates no longer consume the Daily Token refresh budget. This release also recognizes the Codex CLI bundled inside newer ChatGPT installations.

The upgrade preserves settings, widget identifiers and usage data.

The app, native widget, and optional launcher use build 38. AgentReadout is an independent third-party utility, not affiliated with or endorsed by OpenAI or Anthropic.

## [AgentReadout 2.0.1](https://github.com/qingtan-labs/AgentReadout/releases/tag/v2.0.1)

This update restores the relative reset countdown in the menu for both Codex and Claude. Progress-bar cards show the time remaining alongside the reset date; ring cards prioritize the countdown within their smaller layout. Unknown or elapsed reset times are not guessed, and the full timestamp remains available on hover.

The app, widget, and optional launcher use build 36. Existing settings and widget identifiers remain unchanged. Claude can show a countdown only when its data source supplies a valid future reset time.

AgentReadout is an independent third-party utility, not affiliated with or endorsed by OpenAI or Anthropic.

## [AgentReadout 2.0.0](https://github.com/qingtan-labs/AgentReadout/releases/tag/v2.0.0)

Gauge for Codex is now **AgentReadout**: one native macOS view for Codex and Claude quota, daily Token activity, and desktop widgets.

### Highlights

- Redesigned menu bar, settings, quota cards, and small/medium/large quota widgets; optional ring style alongside the default bars.
- Codex and Claude plan labels, clear disconnected/stale states, low-quota alerts, and manual fallback for either service.
- Daily Token activity from Codex's existing daily aggregates, with its five cumulative metrics and small/medium/large Token widgets. Claude daily activity is shown only when an existing client statistics cache is available.
- Optional 24-hour quota trends, system-following appearance and language with overrides, and a login-startup switch.
- New bilingual AgentReadout website with a lighter design, draggable signal detail, responsive previews of small/medium/large and Daily Token widgets, and reduced-motion support.
- The application, launcher, website logo, and favicon use the approved 01 deep-blue refined icon. GitHub project and website paths are now named AgentReadout.
- Menu quota cards again show the time remaining until reset alongside the date. Codex and Claude use the same display rule; an unknown or expired reset time is never guessed.

### Upgrade notes

The bundle identifier, widget identifier, URL scheme, and preferences domain stay the same, so existing settings and widgets can migrate. Existing automatic updates keep the application's current filesystem location. New downloads contain `AgentReadout.app`. If a much older build cannot auto-update, install this release manually.

The release is ad-hoc signed and **not Apple notarized**. Verify the SHA-256 checksums from this release before installation. macOS 12+ is supported; native WidgetKit desktop widgets require macOS 14+.

AgentReadout is an independent third-party utility, not affiliated with or endorsed by OpenAI or Anthropic.

## [Gauge for Codex 1.0.1](https://github.com/qingtan-labs/AgentReadout/releases/tag/v1.0.1)

This release adds a native macOS desktop quota widget and in-app update checks.

### Desktop widget

- On macOS 14 or later, launch Gauge once, then right-click the desktop, choose **Edit Widgets**, search for **Gauge for Codex**, and add the small or medium native widget.
- The native WidgetKit widget uses the system's desktop background and wallpaper-aware tint. Keep Gauge running to update the quota; the last successful snapshot remains visible if the app is temporarily unavailable.
- On macOS 12–13, choose **Desktop Widget → Show on Desktop** for the draggable floating widget. On newer systems this is available under **Floating Widget (Legacy)**; hide it after adding the native widget if you do not want both.
- Small layout shows the most constrained quota window, progress, reset countdown, and exact local reset time.
- Medium layout shows both the 5-hour and 7-day windows, each with its own reset time, when both are available.
- The compact title mark matches the Windows edition; small and medium sizes align with macOS widget proportions.
- The legacy floating widget uses a neutral translucent background; unlike the native widget, its wallpaper tint cannot perfectly match macOS widgets.
- Respects the macOS Reduce Transparency accessibility setting with an opaque system background.
- The legacy floating widget can be dragged; its visibility, size, and position persist across launches.
- For the floating fallback, Finder/desktop focus uses the system window background; other foreground apps use a translucent material treatment.
- The floating fallback works across Spaces and recovers to the main display if a saved monitor is disconnected.
- The menu-bar app and floating fallback support macOS 12 or later. Native WidgetKit requires macOS 14 or later.

### Updates

- Manual update checks are available from the menu.
- Automatic checks run once a day by default and can be disabled.
- Automatic installation verifies SHA-256, bundle identity, version, and code-signing integrity before replacement and relaunch.

### Installation note

This consolidated package is version 1.0.1 (build 8). If you installed any earlier 1.0.1 build or the withdrawn 1.0.2/1.0.3 builds, download and install this package again. The app cannot automatically move from those builds to the consolidated 1.0.1 release.

Public builds are ad-hoc signed and are not Apple-notarized. After dragging the app to Applications, Control-click it and choose **Open** on first launch. Do not disable Gatekeeper.

## [Gauge for Codex 1.0.0](https://github.com/qingtan-labs/AgentReadout/releases/tag/v1.0.0)

The first public release of Gauge for Codex.

### What is included

- Native macOS menu-bar percentage and progress display.
- Multiple usage windows with most-constrained-window selection.
- Localized reset countdowns and exact local reset times.
- Automatic refresh, wake refresh, cached values, and stale-data warnings.
- Compact display and manual fallback.
- Universal 2 support for Apple silicon and Intel Macs.
- English, Simplified Chinese, Japanese, and Spanish.

### Installation note

This build is ad-hoc signed and is not Apple-notarized. After dragging the app to Applications, Control-click it and choose **Open** on first launch. Do not disable Gatekeeper.

### Independence

Gauge for Codex is an unofficial third-party utility. It is not affiliated with or endorsed by OpenAI.

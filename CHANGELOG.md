# Changelog

## [AgentTick 2.1.1](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.1)

[下载通用版 DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.1/AgentTick-2.1.1-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.1/AgentTick-2.1.1-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.1/SHA256SUMS)

**从 2.1.0 或更早版本升级，请手动下载一次。** 退出菜单栏中的应用，打开 DMG，用 AgentTick 替换原来的应用。若旧应用仍叫 AgentReadout，请只保留一份应用。原有设置会保留。

本版修复 GitHub 仓库更名后应用内检查更新失败的问题。安装 2.1.1 后，可以继续在「设置 → 更新与关于」中检查更新。下载前会核对仓库、版本标签和文件名，安装前会校验 SHA-256、应用标识、版本和签名完整性。

构建 74 支持 macOS 12 及以上的 Apple 芯片和 Intel Mac。原生桌面组件需要 macOS 14 或更高版本。应用采用临时签名，未经 Apple 公证，首次打开前请核对下载来源和校验值。

### English

**Upgrading from 2.1.0 or earlier requires one manual download.** Quit the menu bar app, open the DMG and replace the existing app. If your old copy is named AgentReadout, keep just one installation. Your preferences carry over.

This release fixes in-app update checks after the GitHub repository rename. Once you install 2.1.1, you can check for updates in Settings again. The updater verifies the repository, tag and filename before downloading, then checks SHA-256, the bundle identifier, version and code-signing integrity before installation.

Build 74 runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. The build is ad-hoc signed and has not been notarized by Apple. Verify the source and checksum before opening.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.1/PRIVACY.md) · [Notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.1/NOTICE.md) · [All releases](https://github.com/qingtan-labs/AgentTick/releases)

## [AgentTick 2.1.0](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.1.0)

[Download for Mac · DMG](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.0/AgentTick-2.1.0-Universal.dmg) · [ZIP](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.0/AgentTick-2.1.0-Universal.zip) · [SHA-256](https://github.com/qingtan-labs/AgentTick/releases/download/v2.1.0/SHA256SUMS)

AgentReadout 现已更名为 **AgentTick**。本版支持 macOS 12 及以上的 Apple 芯片和 Intel Mac，原生桌面组件需要 macOS 14 及以上。主程序与组件的构建号均为 73。

- 在菜单栏勾选 Codex、Claude 和 Antigravity，任选一到三个服务并排显示。剩余额度组件可以跟随同一选择。
- 支持通过已登录的 Antigravity CLI 查看各模型组的剩余额度、重置时间、24 小时趋势和低额度提醒。
- 下拉菜单和组件优先使用本机客户端图标。新增环形与进度条切换，改善小尺寸文字、每日 Token 日期与组件刷新。
- Claude 读取本机桌面缓存，也可在「设置 → 服务 → Claude → 管理」接入 Claude Code 状态栏。旧额度默认展示三个月，可自定义期限。

首次安装请打开 DMG，将 AgentTick 拖入「应用程序」。从旧版升级时，请先退出应用，再用下载包替换原有安装，保留设置。安装包采用临时签名，尚未经过 Apple 公证。请核对下载来源和 SHA-256，首次打开时 macOS 可能提示安全确认。

### English

AgentReadout is now **AgentTick**. This Universal release runs on Apple silicon and Intel Macs with macOS 12 or later. Native widgets require macOS 14 or later. The app and widget both use build 73.

- Show any combination of Codex, Claude and Antigravity in the menu bar. The quota widget can follow your selection.
- Get Antigravity quota and reset times by model group through the signed-in CLI, with optional 24-hour trends and low-quota alerts.
- Use local client icons, choose rings or bars, and see clearer reset times and dates on compact widgets. Quota and Daily Tokens refresh independently.
- Read Claude quota from local Desktop data or connect the optional Claude Code status line in Settings → Services → Claude → Manage. Cached quotas remain visible for three months by default, with adjustable retention.

For a new installation, open the DMG and drag AgentTick into Applications. To upgrade from an older version, quit it and replace your existing installation. Settings are preserved. The downloads use ad-hoc signing and have not been notarized by Apple. Verify the source and checksum before opening. macOS may prompt for confirmation.

[Privacy](https://github.com/qingtan-labs/AgentTick/blob/v2.1.0/PRIVACY.md) · [Changelog](https://github.com/qingtan-labs/AgentTick/blob/v2.1.0/CHANGELOG.md) · [Third-party notices](https://github.com/qingtan-labs/AgentTick/blob/v2.1.0/NOTICE.md)

## [AgentReadout 2.0.2](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.0.2)

Daily Token widgets now use their own refresh schedule and advance the seven-day chart at midnight. Quota updates no longer consume the Daily Token refresh budget. This release also recognizes the Codex CLI bundled inside newer ChatGPT installations.

The upgrade preserves settings, widget identifiers and usage data.

The app, native widget, and optional launcher use build 38. AgentReadout is an independent third-party utility, not affiliated with or endorsed by OpenAI or Anthropic.

## [AgentReadout 2.0.1](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.0.1)

This update restores the relative reset countdown in the menu for both Codex and Claude. Progress-bar cards show the time remaining alongside the reset date; ring cards prioritize the countdown within their smaller layout. Unknown or elapsed reset times are not guessed, and the full timestamp remains available on hover.

The app, widget, and optional launcher use build 36. Existing settings and widget identifiers remain unchanged. Claude can show a countdown only when its data source supplies a valid future reset time.

AgentReadout is an independent third-party utility, not affiliated with or endorsed by OpenAI or Anthropic.

## [AgentReadout 2.0.0](https://github.com/qingtan-labs/AgentTick/releases/tag/v2.0.0)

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

## [Gauge for Codex 1.0.1](https://github.com/qingtan-labs/AgentTick/releases/tag/v1.0.1)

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

## [Gauge for Codex 1.0.0](https://github.com/qingtan-labs/AgentTick/releases/tag/v1.0.0)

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

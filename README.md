<!-- markdownlint-disable-next-line first-line-heading no-inline-html -->
[<img align="left" alt="App Auto Patch" src="Images/AAPLogo.png" width="128" />](https://appautopatch.app)

# App Auto-Patch 4

[![Static Badge](https://img.shields.io/badge/AAP4%20Release%20-4.0.0%20(135)-blue)](https://appautopatch.app/download/) [![Website](https://img.shields.io/badge/Website-appautopatch.app-blue)](https://appautopatch.app)

**App Auto-Patch 4.0.0 is a native macOS app, rebuilt in Swift and SwiftUI.** It keeps third-party apps up to date by running [Installomator](https://github.com/Installomator/Installomator) from a root helper, with a menu bar item, a dashboard and native update prompts. It uses the same `xyz.techitout.appAutoPatch` preference domain as 3.x, so existing configuration profiles carry over.

**Download it, and find the documentation and release notes, at [appautopatch.app](https://appautopatch.app).**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="Images/AAP4-Slideshow-Dark.png">
  <img alt="App Auto-Patch 4: the dashboard, the menu bar while installers download, an update prompt with deferral options, the menu bar badge while updates wait, an app in the menu bar offering Update, the confirmation before that one app updates, the Needs Update list with Update buttons and the deferral history, and the menu bar once every app is up to date" src="Images/AAP4-Slideshow-Light.png" width="720">
</picture>

### Highlights
- **Keeps apps current automatically.** A background pass silently patches apps that have an update and aren't running. Installers are downloaded before anything installs.
- **Deferrals and deadlines**, with native prompts and notifications, and a badge on the menu bar icon when updates are waiting.
- **MDM-friendly.** Every setting is in the `xyz.techitout.appAutoPatch` domain, with profile manifests for every key. The [Configuration Helper](https://appautopatch.app/configuration-helper/) builds profiles and can upload them to Jamf Pro.
- **Keeps itself up to date** with the `appautopatch4` Installomator label.
- **Audit trail and diagnostics.** Per-app patch history, a log of every deferral, and a one-click diagnostic bundle.
- **Translated into 15 languages**, from German to Korean.

### Get started
- **[Download](https://appautopatch.app/download/)** the latest package.
- **[Getting started](https://appautopatch.app/getting-started/overview/)**: what App Auto-Patch 4 does and how it works.
- **[Quick start for admins](https://appautopatch.app/admin/quick-start/)**: deploy it with your MDM in five steps.
- **[Preferences reference](https://appautopatch.app/reference/preferences/)**: every setting, with its type and default.
- **[Release notes](https://appautopatch.app/reference/release-notes/)**: what changed in each build.

App Auto-Patch 4 needs macOS 14 Sonoma or later, on Apple silicon or Intel. Coming from 3.x? Your profiles deploy against 4.0, but check `PatchWeekStartDay`: 4.0 counts Sunday as 1, where 3.x counted Monday as 1.

Report a bug or suggest a feature for App Auto-Patch 4 or the Configuration Helper with this repository's [issue forms](https://github.com/App-Auto-Patch/App-Auto-Patch/issues/new/choose).

---

# App Auto-Patch 3.8.0

The shell script version of App Auto-Patch, `App-Auto-Patch-via-Dialog.zsh`, which uses [swiftDialog](https://swiftdialog.app) for its prompts. Everything below this point is about 3.8.0.

![GitHub release (latest by date)](https://img.shields.io/github/v/release/App-Auto-Patch/App-Auto-Patch?display_name=tag) ![GitHub pre-release (latest by date)](https://img.shields.io/github/v/release/App-Auto-Patch/App-Auto-Patch?display_name=tag&include_prereleases) ![GitHub issues](https://img.shields.io/github/issues-raw/App-Auto-Patch/App-Auto-Patch) ![GitHub closed issues](https://img.shields.io/github/issues-closed-raw/App-Auto-Patch/App-Auto-Patch) ![GitHub pull requests](https://img.shields.io/github/issues-pr-raw/App-Auto-Patch/App-Auto-Patch) ![GitHub closed pull requests](https://img.shields.io/github/issues-pr-closed-raw/App-Auto-Patch/App-Auto-Patch) [![swiftDialog](https://img.shields.io/badge/swiftDialog-Enabled-blue)](https://swiftdialog.app)

## Introduction
App Auto-Patch is a MDM-agnostic Third Party Patching tool that combines local application discovery, an Installomator integration, and user-friendly swiftDialog prompts to automate application patch management across Mac computers.

<img alt="Dialog Example" src="https://github.com/App-Auto-Patch/App-Auto-Patch/blob/176f0c284d7b2312375a3a11ae8a8e4f2159ecdf/Images/Combined%20Dialogs.png" />

## Why Build This

App Auto-Patch simplifies the process of inventorying installed applications and patching them, for any MDM. For those using Jamf Pro, this helps eliminate the need to create multiple Smart Groups, Policies, Patch Management Titles, etc., within Jamf Pro. It provides an easy way to keep end users' applications updated with minimal effort.

## New features/Specific Changes in 3.8.0
- **Homebrew Support**: App Auto-Patch can now discover and upgrade outdated Homebrew casks and formulae in the same run as Installomator labels. Packages appear in the same patching dialog, honour the same deferral timers and hard deadlines, and are written to the same report. Disabled by default.
	- `<key>HomebrewEnabled</key>` `<true/>` | `<false/>` - default `false`
	- `<key>HomebrewCaskEnabled</key>` / `<key>HomebrewFormulaEnabled</key>` - default `true` for both
	- `<key>HomebrewWorkbrewEnabled</key>` `<true/>` | `<false/>` - default `false`. Whether AAP manages Homebrew on a Mac where Workbrew runs it. When `false`, AAP updates Homebrew packages only on Macs without Workbrew, and leaves Workbrew Macs to Workbrew (Installomator keeps patching their apps). Has no effect unless `HomebrewEnabled` is `true`
	- `<key>HomebrewPriority</key>` `<string>INSTALLOMATOR</string>` (default) or `<string>HOMEBREW</string>` - which tool wins when the same software is available from both. A cask matches an Installomator label with the same name, a label that installs the same `.app` (so `google-chrome` matches `googlechrome`), or a label whose name is the same ignoring case, `-`, `_` and `.` (so `microsoft-word` matches `microsoftword`). Formulae match by exact name only
	- `<key>HomebrewPreferredPackages</key>` - a space-separated list that inverts `HomebrewPriority` per package. Under `INSTALLOMATOR` priority these packages come from Homebrew; under `HOMEBREW` priority they come from Installomator. List the cask or formula name, or the Installomator label it matches
	- `<key>HomebrewBinaryPath</key>` - optional; `/opt/homebrew/bin/brew` and `/usr/local/bin/brew` are probed automatically. Ignored when `/etc/homebrew/brew.env` forces a wrapper (Workbrew)
	- `<key>HomebrewIgnoredCasks</key>` / `<key>HomebrewIgnoredFormulae</key>` - space-separated exact package names. Use these rather than `IgnoredLabels`, which cannot represent versioned formula names such as `openssl@3`. `IgnoredLabels` applies only to Installomator labels, so `IgnoredLabels="*"` does not remove Homebrew packages
	- **Workbrew** (requires `HomebrewWorkbrewEnabled`): when `/etc/homebrew/brew.env` sets `HOMEBREW_FORCE_BREW_WRAPPER` (Workbrew sets it to `/opt/workbrew/bin/brew`), AAP runs that wrapper, which runs Homebrew as the `workbrew` account. The wrapper and its folder must be owned by root and writable only by root, or Homebrew is skipped. Casks, including `.pkg` casks, are managed through the wrapper. Workbrew's own upgrade policies keep running; AAP checks that a package is still outdated right before upgrading it, so the two do not upgrade the same package twice
	- Without a wrapper, Homebrew runs de-privileged as the owner of the Homebrew repository (`/opt/homebrew` on Apple silicon, `/usr/local/Homebrew` on Intel). If it is owned by root, Homebrew is skipped and the reason is logged. If it is owned by an account other than the logged-in user - including when no one is logged in - formulae are still managed as that owner and casks are held back. `.pkg` casks and casks whose uninstall removes package receipts need `sudo`, which brew cannot get from a LaunchDaemon, so they are left to Installomator
	- Open apps: background and silent runs never upgrade a cask while its app is open; it stays queued for the next run. When the user starts the install (Install Now, the patching dialog or a deadline), an open app is handled like Installomator handles it, using `BLOCKING_PROCESS_ACTION` from `InstallomatorOptions` (default `prompt_user`): AAP prompts or tells the user, quits or force-quits the app as that setting says, upgrades it, and reopens it. If the app stays open it is shown as "App is open" and retried on the next run. A cask whose app AAP cannot identify is treated as open and never quit
	- Not managed: casks that update themselves (`auto_updates true` or `version :latest`), pinned packages, and casks Homebrew will not upgrade. When a cask is not managed, Installomator keeps patching that app. A package that fails to upgrade three times in a row at the same version is skipped until a newer version is available
	- Ownership: priority applies whenever an app is installed and managed by both tools, not only when both report it outdated
	- `HomebrewIgnoredCasks` / `HomebrewIgnoredFormulae` accept the full tap name (`hashicorp/tap/terraform`) or the short name (`terraform`). `ExcludedBackgroundLabels` wildcards (for example `brewcask__*`) apply to Homebrew packages

## New features/Specific Changes in 3.7.7
- The Zoom call active check no longer reports a meeting because of an `aomhost` process that Zoom keeps running while the app is open. A meeting is detected when Zoom's `CptHost` process is running, or when Zoom has meeting media connections on UDP port 8801. (#343)
- `ConvertAppsInHomeFolder`, `IgnoreAppsInHomeFolder`, `DialogOnTop`, `UseOverlayIcon`, and `RemoveInstallomatorPath` now accept a boolean (`<true/>` / `<false/>`) as well as the string `TRUE` / `FALSE`, in any case. (#345)
- The profile manifests (version 7) now offer these five settings, plus `InstallomatorUpdateDisable`, `UnattendedExit`, `GitHubAPIAuthEnabled`, `WorkflowDisableAppDiscovery`, and `WorkflowDisableRelaunch`, as on/off booleans instead of a `TRUE` / `FALSE` text choice. `VerboseMode` is now in the manifests. (#345)
- A setting removed from the managed configuration profile is now also cleared from the local plist, so its default applies again instead of the value AAP saved earlier. Settings that were only set locally are not touched. If the whole profile is missing, the settings saved from it are cleared only once it has been missing on two runs in a row. (#346)

## New features/Specific Changes in 3.7.6
- A fragment whose filename is not an Installomator label is queued as the case name. `missiveapp.sh` is installed as `missive`. A filename that is one of the case names, such as `bracketsio` or `chatgpt`, is still used. (#312)
- A staged installer is kept when the available version is unknown, instead of being downloaded again. (#311)

## New features/Specific Changes in 3.7.5
- A failed Installomator version lookup is treated as unknown instead of using its timestamped warning as the publicly available version. The warning is no longer compared, queued, stored, or displayed as a version. (#308)
- Silent background patching and the normal install log the installed version and the version being installed in `aap.log`. A version discovery could not determine is logged as `unknown`. (#308)
- With `VerboseMode` on, `aap_verbose.log` holds only the current run. The previous run is copied to `logs-verbose-archive/aap_verbose_YYYY-MM-DD-HHMMSS.log` when the next verbose run starts. The archive keeps the 10 newest files. (#309)
- A background patch sends its own webhook listing only the apps that installed successfully in the background. The later user-facing webhook lists only the apps that installed successfully in that session. Both use the existing Slack, Teams, and Google Chat webhook URLs. (#307)

## New features/Specific Changes in 3.7.4
- The install dialog shows **Closing...** as soon as a blocking app is found, before Installomator tells it to quit. `tell app to quit` does not return while a save dialog is open, and the row was staying on **Downloading...** for that wait. After the app is told to quit, Installomator checks once a second and continues as soon as it has closed, still waiting up to 30 seconds. (#304)

## New features/Specific Changes in 3.7.3
- Discovery still checks a label whose app name includes a subfolder, such as `SketchUp 2026/SketchUp.app`. Those were skipped because the inventory only stores the bundle filename. (#291)
- Discovery reads each Installomator label in the shell instead of starting `echo` and `sed` for every line. That per-line process was most of the discovery time, including labels the inventory already skips. (#291)
- Discovery skips Installomator labels for plain apps that are not installed, using one inventory instead of a Spotlight search per label. Required labels, package receipts, custom install paths, and version checks that are not a local plist read are still checked individually. (#291)
- Fixed: console-user status lines are written to `aap.log` instead of the terminal. The check used a log-folder variable that is never set, so the verbose account details were skipped too. (#292)
- Fixed: label staging creates its temporary script with a randomized path. The old `mktemp` template included `.sh`, which left the name fixed, and a leftover file blocked later staging runs. (#293)
- Fixed: the Preparing updates window opens only when `WorkflowStageUpdates` or `WorkflowBackgroundPatchClosedApps` is enabled. With both off it stayed on screen over the pending-updates dialog. Pending-apps Install Now still skips the window. (#294)

## New features/Specific Changes in 3.7.2
- **Discovery-only background patching** — Set `WorkflowDiscoveryOnlyBackgroundPatchClosedApps` to `true` to install updates for closed apps during scheduled discovery or `--workflow-discovery-only`. Default is `false`. Open apps stay queued. This is separate from `WorkflowBackgroundPatchClosedApps`. (#283)
- Fixed: AAP enables `xyz.techitout.aap` and `xyz.techitout.aap.pendingAppsDialogTrigger` when launchd has them disabled, and removes `com.apple.quarantine` from those plists so macOS 27 will load them. A failed load is now logged.
- Fixed: `--uninstall` unloads and removes the pending-apps dialog LaunchDaemon.

## New features/Specific Changes in 3.7.1
- **Google Chat webhooks** — Post the same patch-result card used for Slack and Teams to a Google Chat incoming webhook when `WebhookFeature` is `ALL` or `FAILURES`. (#273)
	- Managed Preference Key: `<key>WebhookURLGoogleChat</key>` `<string>https://chat.googleapis.com/v1/spaces/...</string>`
	- CLI: `--webhook-url-google-chat=`
- Fixed: discovery reads Installomator labels with a same-line multi-name header, such as `chatgpt|codex)`. Those fragments were skipped with no log, so an optional `chatgpt` label was never queued. (#279)
- Fixed: Installomator aliases are stored as the fragment filename. `visualstudiocode` becomes `microsoftvisualstudiocode`, and `codex` becomes `chatgpt`, for required, optional, ignored, and excluded-background labels. (#279)
- Fixed: the `appautopatch` Installomator label is ignored during discovery and background patching. App Auto-Patch updates itself only through the self-update check.
- Fixed: the queued-apps banner **Install Now** button opens the Pending Apps window again. That click starts AAP from the pending-apps LaunchDaemon, and startup was unloading that same daemon and waiting for it to exit, so the run stalled after preference setup. `sudo appautopatch --pending-apps-dialog` was unaffected because Terminal is not inside that daemon. (#276)
- Fixed: `--uninstall` removes staged downloads in `/private/tmp/AAPStage`. (#277)
- Fixed: an Installomator label that calls `cleanupAndExit` (current `pique`) no longer exits App Auto-Patch during discovery or leaves extra Dock icons behind. The version check runs in a subshell and a label abort skips that label only. (#275)
- Fixed: discovery ignores Setapp copies under `/Applications/Setapp/` and `/Users/Shared/Apps/Setapp/`, so AAP does not install an unlicensed vendor build next to a Setapp app. A regular copy in `/Applications` is still patched. (#270)
- Fixed: Update Staging no longer writes a raw variable dump of the previous label to the policy log between apps. (#265)
- Fixed: log timestamps use `YYYY-MM-DD HH:MM:SS` on every run, including the pending-apps process started from a banner notification. (#272)
- Fixed: Mosyle webhook **View in Mosyle** links use the admin console (`mybusiness.mosyle.com` for Business, `my.mosyle.com` for Education) instead of the enrollment `ServerURL`. Optional `MosyleConsoleURL` override. (#267)
- Fixed: console user detection now resolves the `scutil` ConsoleUser UID to the account RecordName with `id -un`, instead of using the `Name` field (which can be a login alias) or `stat /dev/console`. (#264)

## New features/Specific Changes in 3.7.0
- **Business Hours** — Block interactive discovery/dialogs/patching during configured weekday time windows (`DAY:hh:mm-hh:mm`). Multiple windows per day supported (e.g. leave lunch clear). Outside those windows the workflow is allowed. During a window AAP reschedules to the next clear time unless Silent During is enabled. `--workflow-install-now` / `--workflow-install-now-silent` / `--preview-deferral-dialog` / `--pending-apps-dialog` and headless discovery-only workflows intentionally bypass. Overdue hard deadlines bypass by default. (#166)
	- Managed Preference Key: `<key>BusinessHours</key>` `<string>MON:09:00-17:00,...</string>`
	- Managed Preference Key: `<key>BusinessHoursRespectHardDeadline</key>` `<true/>` | `<false/>` (default `false`)
	- Managed Preference Key: `<key>BusinessHoursSilentDuring</key>` `<true/>` | `<false/>` (default `false`) — during Business Hours: discovery + closed-apps-only silent patch; no dialogs; open apps wait until clear
	- Managed Preference Key: `<key>BusinessHoursAllowDiscovery</key>` `<true/>` | `<false/>` (default `false`) — during Business Hours without SilentDuring: run discovery then defer (no interactive dialogs / silent patch). Default off = historical immediate defer with no discovery
	- CLI: `--business-hours=` / `--business-hours-respect-hard-deadline` / `-off` / `--business-hours-silent-during` / `-off` / `--business-hours-allow-discovery` / `-off`
- **Skip Pre-Update Verification** — Optionally skip the local Gatekeeper (`spctl`) / Team ID check during discovery when it intermittently fails for a valid installed app and would otherwise exclude that app from updates. Installomator still validates after download. Default off. (#256)
	- Managed Preference Key: `<key>SkipPreUpdateVerification</key>` `<true/>` | `<false/>` (default `false`)
	- CLI: `--skip-pre-update-verification` / `--skip-pre-update-verification-off`
- **Dock Icon** — Workflow dialogs show the App Auto-Patch logo in the macOS Dock when swiftDialog 3.0+ is installed (default on). Deferral dialogs badge the pending update count; the installation dialog counts the badge down as updates finish. Admins can disable via preference or CLI. Dock Quit / ⌘Q reopens deferral dialogs (instead of installing) and offers Show Progress or Continue in Background if the patching window is dismissed. Discovery/staging windows follow `DialogQuitHandlingDiscoveryStaging` (default **PROMPT**: Keep Running vs Stop App Auto-Patch).
	- Managed Preference Key: `<key>ShowDockIcon</key>` `<true/>` | `<false/>` (default `true`)
	- CLI: `--show-dock-icon` / `--show-dock-icon-off`
- **Discovery/Staging Dock Quit** — When the user quits the discovery or staging window, AAP can prompt, keep running, or stop until the next scheduled launch. Stopping preserves `NextAutoLaunch`. Stop is ignored when a hard deadline is already due or Install Now is running — the workflow continues instead. Localizable strings: `display_string_preparationdismissed_message`, `display_string_preparationdismissed_button1` (default `Keep Running`), `display_string_preparationdismissed_button2` (default `Stop App Auto-Patch`).
	- Managed Preference Key: `<key>DialogQuitHandlingDiscoveryStaging</key>` `PROMPT`|`CONTINUE`|`STOP` (default `PROMPT`)
- **Stale process recovery** — AAP writes a heartbeat and validates the PID file so a leftover hung process (or a recycled PID) cannot block the LaunchDaemon forever. After the timeout, recovery is graceful `TERM` then `KILL`. Staging downloads abort if curl transfers no data. Admins can stop a live run with `--stop` without discarding the existing schedule.
	- Managed Preference Key: `<key>StaleProcessTimeoutSeconds</key>` `<integer>3600</integer>` — default `3600`; `0` disables timeout-based stale-process killing (dead/reused PID cleanup still runs); any other value below `300` is raised to `300`
	- CLI: `--stop`
- **Banner Notifications** — Non-persistent swiftDialog banner notifications (default on) for silent closed-app updates and for pending updates when discovery runs during Business Hours (`BusinessHoursAllowDiscovery` or SilentDuring). Queued-app notifications include **Install Now** (opens the pending-apps dialog) and **Dismiss**.
	- Managed Preference Key: `<key>ShowNotificationsAll</key>` `<true/>` | `<false/>` (default `true`) — master switch; when true, every type is shown and individual keys are ignored
	- Managed Preference Key: `<key>ShowNotificationsSilentUpdated</key>` / `<key>ShowNotificationsAppsQueued</key>` / `<key>ShowNotificationsSilentAndQueued</key>` `<true/>` | `<false/>` (default `false`) — opt-in per type when All is false
	- CLI: `--show-notifications-all` / `-off` (aliases: `--show-notifications` / `-off`) plus `--show-notifications-silent-updated` / `--show-notifications-apps-queued` / `--show-notifications-silent-and-queued` (each with `-off`)
	- Language keys: `display_string_notification_silent_updated`, `display_string_notification_apps_queued`, `display_string_notification_silent_and_queued`, `display_string_notification_button_install`, `display_string_notification_button_dismiss` (placeholders `{count}` / `{remaining}`)
	- Requires notifications to be approved for swiftDialog. Deploy a `com.apple.notificationsettings` profile for `au.csiro.dialog.notifier.banner` (swiftDialog 3.1+ banner helper), `au.csiro.dialog.notifier.alert` (alert helper), and `au.csiro.dialog` (3.0 and earlier)
- **Pending Apps Dialog** — List pending updates from the report PLIST (no discovery) with Install Now / Later. Used by queued-app notification Install Now and available as a CLI/Support App trigger. Install Now installs in-process — it patches exactly the queue shown (report PLIST only; no fresh discovery scan) via the standard install-now workflow, without launching a second `appautopatch` process, and goes straight to the patching dialog (no pre-staging or background closed-app patch). Intent survives restart/network defer.
	- CLI Trigger: `--pending-apps-dialog`
	- Language key: `display_string_pendingapps_button_later` (default `Later`); Install Now reuses `display_string_deferral_button2`
- **Pre/Post Patch Scripts** — Run a managed, root-owned script once before and/or after Installomator installations (e.g. `jamf recon`). Scripts must live under `/Library/Management/AppAutoPatch/Hooks/`, cannot be symlinks, and must not be group/world-writable. Managed preferences only — never CLI or local prefs, never `eval`'d. (#156)
	- Managed Preference Key: `<key>PrePatchScript</key>` / `<key>PostPatchScript</key>`
	- Managed Preference Key: `<key>PrePatchScriptFailAction</key>` `ABORT`|`CONTINUE` (default `ABORT`)
	- Managed Preference Key: `<key>PostPatchScriptFailAction</key>` `ABORT`|`CONTINUE` (default `CONTINUE`)
	- Managed Preference Key: `<key>PatchScriptTimeoutSeconds</key>` (default `300`)
- **Mosyle MDM support** — Detect Mosyle from the enrollment ServerURL, include a “View in Mosyle” device deep-link in Slack/Teams webhooks (Business console `https://mybusiness.mosyle.com`, Education/Manager `https://my.mosyle.com`, optional `MosyleConsoleURL` override), and prefer the Mosyle Self Service overlay icon when present. (#240) (#267)
- **GitHub API Authentication** — Optionally authenticate `api.github.com` requests with a GitHub personal access token so AAP stays under GitHub's rate limits in large fleets (60 → 5,000 requests/hour). Managed preferences only; the token is never written to the local preference file and is never logged. If auth is enabled without a token, startup validation fails. (#249)
	- Managed Preference Key: `<key>GitHubAPIAuthEnabled</key>` `<string>TRUE,FALSE</string>` — default: `FALSE`
	- Managed Preference Key: `<key>GitHubAPIToken</key>` `<string>github_pat_...</string>` — required when auth is enabled
- **Excluded Background Labels** — Pin specific apps so AAP still discovers and reports them, but does not update them during fully-silent runs (`InteractiveMode 0` / `--workflow-install-now-silent`) or Background Patch Closed Apps. Interactive Install Now and hard-deadline installs still update them. Unlike `IgnoredLabels`, these apps stay visible in discovery, logs, and inventory. Supports wildcards. (#238)
	- Managed Preference Key: `<key>ExcludedBackgroundLabels</key>` `<string>label1 label2*</string>`
	- CLI Trigger: `--excluded-background-labels="label1 label2*"`
- **Preview Deferral Dialog** — Quickly preview how the deferral dialog looks with your current banner/icon/language settings, using sample apps (no discovery, no patching). Both buttons are no-ops for install, and `NextAutoLaunch` is left unchanged.
	- CLI Trigger: `--preview-deferral-dialog`
- Changed: if no user is logged in, AAP no longer exits after waiting for the Dock — it waits up to 20 seconds, then continues without an active user session and skips the swiftDialog install/update check. Fully-silent runs still skip the Dock wait entirely
- Fixed: Teams webhooks now resolve Workspace One device links the same way Slack webhooks already did
- Fixed: the `AAP-LatestPatches` Jamf Pro EA could stall `jamf recon`; it now avoids NUL-delimited reads/process substitution, always emits `<result>`, and lists receipts via a temp file
- Fixed: ignored labels were disregarded on any run where app discovery actually executed, so ignored apps were queued and patched anyway. Discovery left `IFS` set to a newline, which broke the ignored-label membership checks and the subtraction that removes them from the install queue. Runs that skipped discovery were unaffected, which made it look intermittent (#254)
- Fixed: `IgnoredLabels="*"` is no longer expanded into ~1,200 individual local preference entries per run. That write volume desynchronised the preferences cache from the file on disk and made unrelated keys read back blank — most visibly `AAPPatchingStartDate`, producing a "Days Since Patching Start Date" in the tens of thousands and resetting the patching cadence. **No configuration change is required**; `IgnoredLabels="*"` keeps its meaning of "ignore every label except those in `RequiredLabels` and `OptionalLabels`" (#254)
- Fixed: labels in `RequiredLabels` could be swept into the ignored list by a wildcard in `IgnoredLabels` and then dropped from the queue, so required apps were never patched (#254)

## New features/Specific Changes in 3.6.3
- Changed: if no user is logged in, AAP no longer exits after waiting for the Dock - it waits up to 20 seconds, then continues without an active user session and skips the swiftDialog install/update check. Fully-silent runs still skip the Dock wait entirely
- Fixed: the `AAP-LatestPatches` Jamf Pro EA could stall `jamf recon`; it now avoids NUL-delimited reads/process substitution, always emits `<result>`, and lists receipts via a temp file

## New features/Specific Changes in 3.6.2
- Fixed: the fully-silent Dock-wait skip (introduced in 3.6.1, below) didn't actually take effect - the check that determines whether a run is fully silent ran too late, after the Dock-wait loop it was meant to skip, so `InteractiveMode 0`/`--workflow-install-now-silent` runs still waited on the Dock (and could fail outright on a Mac with no user ever logged in). The Dock wait is now skipped correctly as well
- Fixed: the overlay icon could still appear blank on Jamf-managed Macs. If the Jamf plist kept a `self_service_app_path` pointing at a Self Service.app that is no longer installed (common after moving to Self Service+), AAP used that stale path anyway - shadowing the correctly-configured Self Service+ and pointing at an icon file that doesn't exist. Self Service and Self Service+ are now each checked for an icon that actually exists and is readable before being used, extracted custom icons are verified to be real `.icns` files, and dialogs render without an overlay rather than showing an empty overlay badge when no usable icon is found
- Added: verbose logging for the whole overlay icon selection process, so a blank overlay icon can be diagnosed from a verbose log
- Fixed: the installer `.pkg` attached to each release reported its version as `0`, so every release looked like the same version to an MDM - in Intune this blocked replacing an already-uploaded pkg with a newer one. The pkg now carries real version numbers (short version as the product version, full build string as the package version an MDM reads), with the package identifier unchanged so existing detection rules keep matching (#248)

## New features/Specific Changes in 3.6.1
- Fixed: when using `InstallomatorVersionCustomRepoPath`/`InstallomatorVersionCustomBranchName` to pull Installomator from a custom fork and branch, AAP could silently download from the wrong branch if another branch's name contained the configured branch name as a substring (e.g. `apple-ls` vs. `dev-apple-ls`)
- Fixed: `SelfUpdateEnabled`/`SelfUpdateFrequency` weren't resolved (from managed preferences or local config) until after AAP had already checked for and installed a self-update, so a managed `SelfUpdateEnabled=false` had no effect on a Mac's first-ever run (before any local preference existed). These are now resolved before the self-update check runs
- Fixed: on fully-silent, unattended runs (`InteractiveMode 0`, or the `--workflow-install-now-silent` trigger) - intended for lab/kiosk Macs with no user ever logged in - AAP still waited for the Dock/loginwindow to become active (up to 10 minutes) and still checked for/installed/updated swiftDialog, even though neither is ever needed for a fully-silent run. Both are now skipped for those runs
- Fixed: the Jamf Application & Custom Settings schema defined `VersionComparisonMethod` with incorrect lowercase casing (`versionComparisonMethod`), so a value set through the Jamf schema UI was silently never read by AAP and always fell back to the default (`IS_AT_LEAST`) (#237)
- Fixed: `appsUpToDate()` called a non-existent `notice` function (instead of `log_notice`) after a patch run, producing a `command not found: notice` error in the log even on an otherwise-successful run (#237)
- Fixed: `appsUpToDate()`'s "all apps up to date" detection and the Installomator error-log position tracker both referenced an undefined `scriptLog` variable (should have been `appAutoPatchLog`), causing a `tail: : No such file or directory` error on every patch run
- Changed: leaving `SupportTeamPhone`/`SupportTeamEmail`/`SupportTeamWebsite` unconfigured now hides that line from the info dialog, the same as explicitly setting it to `hide` - previously an unconfigured field fell back to a hardcoded placeholder (e.g. "Add IT Phone Number") that displayed literally as if it were a real value (#241)
- Fixed: with `MonthlyPatchingCadenceEnabled`, if AAP was re-triggered ahead of its scheduled relaunch (e.g. a manual run, or a reinstall/upgrade) after that cycle's patching had already completed, `NextAutoLaunch` was recalculated using the regular deferral timer (24 hours by default) instead of leaving the already-correct, further-out monthly cadence date in place - causing AAP to relaunch far more often than intended, especially with a shorter `DaysUntilReset` (#236)
- Fixed: the installer `.pkg` attached to GitHub releases prompted to install Rosetta 2 on Apple Silicon Macs before installing, even though the package has no compiled payload and only ever runs a zsh script - the package's distribution file was missing the `hostArchitectures` declaration, which macOS Installer treats as "Intel-only" by default

## New features/Specific Changes in 3.6.0
**⚠️ Before you upgrade:** Background Patch Closed Apps (below) is **enabled by default** and applies under both `InteractiveMode 1` and `InteractiveMode 2`. If you are not ready for AAP to silently patch closed apps, set `WorkflowBackgroundPatchClosedApps` to `false` in your managed configuration before deploying this version. There are no other breaking changes in this release.

**New Features**

- **Background Patch Closed Apps** — Under `InteractiveMode 1` or `2`, AAP now silently installs updates for any app that isn't currently open, immediately after discovery and before any dialog is shown to the user. Apps that are open are left in the queue and presented to the user as before, so they can choose when to close them. If every pending update is resolved silently, no dialog appears at all. (`InteractiveMode 0` is unaffected — it already installs everything silently regardless of whether an app is open.)
	- Managed Preference Key: `<key>WorkflowBackgroundPatchClosedApps</key>` `<true/>` | `<false/>` — **default: `true`**

- **Update Staging** — Pending updates can now be pre-downloaded to a local staging folder before the user is ever prompted, making the actual install nearly instantaneous once approved. Staging always runs first (ahead of Background Patch Closed Apps and the user dialog), and later steps reuse the staged installer instead of downloading it a second time. Outdated or stale staged files are cleaned up automatically.
	- Managed Preference Key: `<key>WorkflowStageUpdates</key>` `<true/>` | `<false/>` — default: `false`

- **Discovery Frequency** — Skip the app-discovery (scanning) phase on subsequent runs within a configurable time window. Useful when a user defers multiple times in a day — AAP won't re-scan every app each time, saving runtime, bandwidth, and system resources.
	- Managed Preference Key: `<key>DiscoveryFrequency</key>` `<integer>hours</integer>` — default: `24`; `0` runs discovery on every workflow execution

- **Force Discovery CLI trigger** — A new `--force-discovery` CLI trigger runs the app-discovery (scanning) phase immediately, even if `DiscoveryFrequency` hasn't elapsed yet. It's a one-shot trigger: it applies to the very next run only, then automatically clears itself — including when the run is relaunched via the LaunchDaemon (e.g. triggered remotely through Jamf), so it still takes effect even though the relaunched process doesn't see the original command-line flag.
	- CLI Trigger: `--force-discovery`
	- Note: an administrator-disabled discovery workflow (`WorkflowDisableAppDiscovery`) still takes priority — `--force-discovery` only bypasses the `DiscoveryFrequency` wait, not a hard disable.

- **Scheduled Discovery Only** — Keep discovery and pending-app reporting current while leaving installation entirely user-driven. Pair `WorkflowScheduledDiscovery=true` with `WorkflowDisableRelaunch=true`: AAP wakes on `DiscoveryFrequency`, runs a headless scan, refreshes the report/Support App data, optionally stages installers (`WorkflowStageUpdates`), optionally sends the queued-app notification, and schedules the next scan. It does not silently patch closed apps, evaluate deferral/hard-deadline UI, or install anything. Explicit `--pending-apps-dialog`, notification, Support App, and Install Now triggers remain available.
	- Managed Preference Key: `<key>WorkflowScheduledDiscovery</key>` `<true/>` | `<false/>` — default: `false`; effective only with `WorkflowDisableRelaunch=true`
	- CLI Trigger: `--workflow-discovery-only` — one-shot immediate headless discovery/report refresh; preserves the existing automatic schedule
	- `WorkflowDisableAppDiscovery=true` still takes priority. If `DiscoveryFrequency=0`, scheduled mode uses `DeferralTimerWorkflowRelaunch` (minimum two minutes) instead of spinning on the LaunchDaemon's 60-second interval.

- **Ignore DND Apps** — Exclude specific apps from Focus/Do-Not-Disturb display-sleep-assertion detection, so background utilities that permanently hold a display assertion (e.g. Logi Options+, Amphetamine) don't indefinitely block interactive patching from proceeding. (#149)
	- Managed Preference Key: `<key>IgnoreDNDApps</key>` `<string>App1,App2,App3</string>` — comma-separated app names, matched exactly as reported by macOS (including spaces)

- **Update queue reporting** — A new report file (`xyz.techitout.appAutoPatchReport.plist`) tracks every currently-queued app (name, installed version, available version) in a Munki-style `ItemsToInstall` array, making it easy for third-party reporting or inventory tools to surface pending updates for a Mac.

- **Root3 Support App Extension example** — A ready-to-deploy example integration (`Resources/SupportApp-Extension/`) for the [Root3 Support App](https://github.com/root3nl/SupportApp): shows the count of pending updates in a Support App tile, with a choice of two scripts for what happens when it's clicked — show a dialog listing the pending apps (with icons and current/new version) and "Install Now"/"Later" buttons before kicking off a `--workflow-install-now` patch run, or skip straight to the patch run with no dialog first. See the [Reporting](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Reporting) wiki page for setup instructions.

- **Version details in patch dialogs** — The deferral and hard-deadline dialogs now show each app's current and new version underneath its name, e.g. "Current Version: 128.0.6613.138 → New Version: 129.0.6668.59", so users know exactly what's changing before they install.

- **Startup & download reliability improvements**
	- AAP now waits for the Dock to become active (up to 2 minutes) before proceeding at startup, ensuring a full user session is established first.
	- The swiftDialog download and code-signing verification now automatically retry up to 3 times before failing, reducing false failures on flaky networks.

- **Verbose log retention** — When `VerboseMode` is enabled, the verbose log (`aap_verbose.log`) holds the full run transcript (regular output plus `[VERBOSE]` lines) and is archived (instead of being deleted every run) once it grows past a size threshold, matching the existing rotation behavior of the main log, with a capped number of archives to prevent unbounded disk usage. When `VerboseMode` is off, nothing is written to `aap_verbose.log`. `[VERBOSE]` lines never go to `aap.log`.

- **Banner image support** — The Patching, Deferral, and Hard Deadline dialogs can now display a custom banner (image, URL, solid colour, or gradient) across the top in place of the plain text title, using swiftDialog's `--bannerimage`/`--bannertitle`/`--bannerheight` options. If no banner image is configured, dialogs look exactly as before.
	- Managed Preference Key: `<key>BannerImage</key>` `<string>Filepath|URL|colour=#hex|gradient=colour,colour</string>` — leave unset to keep the standard text title
	- Managed Preference Key: `<key>BannerTitle</key>` `<string>Text</string>` — text shown inside the banner; leave unset for no title text at all (e.g. if your `BannerImage` already has title text baked into the image itself)
	- Managed Preference Key: `<key>BannerHeight</key>` `<integer>points</integer>` — optional, overrides swiftDialog's default banner height
	- Note: activating a banner image hides the standard dialog icon, per swiftDialog's own behavior
	- Not available on the compact discovery-scan and "all apps up to date" mini dialogs — they're too small to display a banner and always show the standard text title

- Apps found in `.Trash`, `/Applications (Parallels)/`, and `/Applications (Virtual Machines)/` are now automatically ignored during discovery.

- **Staging / background-patch progress dialog for Full Interactive mode** — Under `InteractiveMode 2`, a small progress window now stays visible while updates are staged and closed apps are silently patched, instead of leaving users looking at an empty screen between the discovery dialog closing and the deferral/hard-deadline dialog appearing.

- **"Install Now" confirmation prompt** — Clicking `Install Now` on the deferral dialog now shows a small confirmation prompt before proceeding, so users don't accidentally close their apps and trigger installs with a single click. The confirmation shows a small countdown (default 15 seconds) so users know how long they have to respond — the buttons are clickable immediately (no brief delay before they respond), and if the countdown runs out without a response, AAP proceeds with the install by default (the user already asked to install, so no response is treated as confirmation rather than a change of mind). Choosing "No" returns to the deferral dialog, and that dialog's own countdown timer picks up right where it left off (it does not reset). This confirmation only applies to the deferral dialog — the hard-deadline dialog is unaffected, since it offers no choice to begin with.
	- Managed Preference Key: `<key>DialogTimeoutConfirmInstall</key>` `<integer>seconds</integer>` — default: `15`

**Fixes**

- Fixed: the `RemoveInstallomatorPath` managed preference could be forced to `FALSE` even when explicitly set to `TRUE`
- Fixed: the Support Team Website field wasn't hidden when its managed value was set to `hide`
- Fixed: the Workspace One MDM URL wasn't populating correctly for Slack webhook notifications
- Fixed: Support Team Name values containing umlaut characters populated incorrectly
- Fixed: Installomator version/date now displays correctly in logs when the Installomator self-updater is disabled
- Fixed: under `InteractiveMode 2`, the staging/silent-patch progress dialog could be left open indefinitely (even after AAP itself exited) if every queued app was successfully patched silently, with none left to show the user
- Fixed: the self-update interval always used the 24-hour ("daily") schedule regardless of the configured `SelfUpdateFrequency` value, due to a zsh arithmetic quirk
- Hardened several file paths used internally by AAP (staging folder, error-log temp files) against tampering by other local users on shared/multi-user Macs; no configuration changes are needed and there is no expected behavior change on typical single-user deployments
- Fixed: leaving `BannerTitle` unset always fell back to showing the app title inside the banner - there was no way to display a `BannerImage` with no title text overlaid at all. Leaving `BannerTitle` unset now shows the banner image with no title text, useful if your `BannerImage` already has title text baked into the image itself
- Fixed: certain Installomator labels that call the `printlog` logging helper directly from within their own label code (e.g. `googlechrome`, which uses it to display a deprecation warning) would fail to be evaluated during discovery, silently skipping that app every run instead of detecting available updates for it

## New features/Specific Changes in 3.5.0
- [New Version Comparison Method options](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Version-Comparison-Methods)
	- New `versionComparisonMethod` key with the options `IS_AT_LEAST` and `EQUAL_TO`
 	- `IS_AT_LEAST`: Checks if the currently installed version is the same or greater than the new version available. Utilizes the "Is-At-Least" function.
 	- `EQUAL_TO`: Checks if the currently installed version is equal to the new version available
- Optional Label logic updates
	- Optional Labels will now be checked for both Installed and Update Available
 	- **Breaking Change**: Optional labels will be checked during the discovery phase. If you use Optional labels and had previously disabled the discovery workflow, it must now be enabled for the labels to be checked
 	- You can use an asterisk `*` to ignore all labels, and any optional labels will be omitted from the ignore list to be checked if installed and update available
- [Option to disable Installomator Debug Fallback for version comparison](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Version-Comparison-Methods#version-comparison-installomator-fallback)
	- Key: `VersionComparisonInstallomatorFallback` `<true/>` | `<false/>`
 	- TRUE (Default): If AAP is unable to do a version comparison due to a missing `appNewVersion` in Installomator, it falls back to using Installomator Debug mode, which will usually indicate if there is a new version or not for an app. Setting this key to TRUE will keep this functionality enabled
  	- FALSE: Disables the Installomator Debug Fallback. If the `appNewVersion` is unavailable, AAP will ignore the app and not add it to the queue
- [Added Zoom Call Active Check option:](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Zoom-Call-Active-Check) When enabled, if a user starts the install process and then starts a Zoom call, App Auto-Patch will skip the Zoom update to prevent closing Zoom in the middle of the meeting
	- Default is set to Enabled
   	- Managed Preference Key: `<key>ZoomCallActiveCheck</key>` `<true/>` | `<false/>`
  	- CLI Options: `--zoom-call-active-check-enabled` `--zoom-call-active-check-disabled`
- Updated info dialog with more information and easier-to-read formatting (PR #184)
	- Bolded labels and SupportTeamName
 	- Added a new section called "Software Information."
	- Added line for Installomator version (both version and versiondate)
	- Added the option to hide Telephone, Email, and/or Help Website by setting their value to "hide."
	- Renamed default label from "Started" to "AAP Started" to clarify timestamp intent
	- Renamed default software-version labels for a unified look
- Updated webhooks for both Slack and Teams (PR #185)
	- Renamed “Microsoft Intune” to “Intune” to prevent the button text from being truncated.
	- Shortened the title and added emojis for quick identification of success and failure.
	- Added version information for OS, Installomator, and AAP.
	- Removed the computer record URL since the button serves the same purpose.
	- Removed the hostname because it often matches the S/N, and the S/N is easier to search.
	- Made the card more compact and information-dense.
 - Fixed label matching to ensure all labels are correctly added to arrays without duplicates (#197)
 - Fixed NextAutoLaunch logic to prevent AAP from launching after install when WorkflowDisableRelaunch is set to TRUE
 - Added logic to pull and use the targetDir value from Installomator labels if present, and the app is not in the /Applications folder
 - Added logic to pull folderName value from Installomator labels if present
 - Added logic to pull versionKey value from Installomator labels if present
 - Added various verbose logging
 - Removed redundant Self Update Enabled logic
 - Added logic to the Installomator Debug Fallback to check output for "No previous app found" and ignore the app if so
 - Added missing `display_string_deferral_selecttitle` key
 - Various spelling and case corrections throughout
 - Fixed an issue preventing the monthly patching cadence flow from being triggered if no apps were found that need updates (Thanks @dan-snelson)
 - Added logic to skip pre-validation for Apple apps that are missing a TeamID (#198)
 - Added build number to script
 - Modified self update logic to use build number (This will allow beta versions to be updated to the final release)
 - Fixed a date format issue when using the monthly patching cadence that was causing AAP to restart upon completion immediately
 - Modified Installomator Debug Fallback to check for packageID if type = pkg or pkgInDmg or pkgInZip, and skip if packageID is blank and unable to complete version comparison
 - Moved get_installomator function to run before populating installomator app labels. This ensures the latest installomator data is retrieved before processing label variables, so they are correctly populated
 - Added a check to make sure the Installomator download is successful. If the labels are missing, AAP will retry getting Installomator twice. On the third failure, AAP will quit and not move forward
 - Added a warning in the log if the installomator label file count is less than the threshold (1000)
 - Adjusted version comparison logic to only allow the installomator version comparison fallback to run if `appNewVersion` is not populated. This will speed up the run time
 - Fixed a bug that allowed AAP to restart after install when `WorkflowDisableRelaunch` was set to TRUE (#199)
 - Adjusted deferral and patching dialog sizes to be consistent
 - Added logic to replace whitespace in version numbers with `-` to allow the `is-at-least` function to work correctly with version numbers containing spaces (ex, sublimemerge)
 - Created a helper function to identify the appPath and icon path for dialogs correctly. Overhauled all dialog logic to utilize the new helper function
 - Created a persistent one-time verbose log that will contain the verbose log output from the most recent run. This log is cleared at the beginning of each run

## New features/Specific Changes in 3.4.2
- Fixed order of `get_installomator` and `get_preferences`
- Complete re-write of logic to populate app names, icons, status, and statustext in the various dialogs: Fixes missing icons, inconsistent app names, statu,s and statustext updates
- Flipped buttons on the deferral dialog so that Defer is the primary button, preventing accidental installs. Renamed `Continue` to `Install Now`

## New features/Specific Changes in 3.4.0
- [Added App Auto-Patch Script Self Update functionality](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Self-Update-Function) (Feature Request #128)
	- Managed Config: Configure using the SelfUpdateEnabled | SelfUpdateFrequency keys
 - CLI: Configure using the --self-update-enabled | --self-update-disabled | --self-update-frequency triggers. Force update using --force-self-update-check trigger
- [Monthly Patching Cadence Functionality:](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Monthly-Patching-Cadence) Added the ability to set a Monthly Patching Cadence (e.g., Patch Tuesday).
	- MonthlyPatchingCadenceEnabled (TRUE|FALSE)
	- MonthlyPatchingCadenceOrdinalValue: Week of the month you want AAP to be scheduled (first|second|third|fourth|fifth|final)
	- MonthlyPatchingCadenceWeekdayIndex: Day of the week you want AAP to be scheduled (sunday|monday|tuesday|wednesday|thursday|friday|saturday)
	- MonthlyPatchingCadenceStartTime: Local time you want AAP to be scheduled (ex, `09:00:00`)
- Standardize timestamp format and use actual timezones instead of hard-coded UTC. Cleaned up and adjusted NextAutoLaunch format to use date datatype (#152)
- Added check for appName in Installomator label to populate the correct app name to improve app detection (Issue #155)
- Updated logic to populate app icons correctly for apps not located in the /Applications folder
- Added logic to check for appCustomVersion in Installomator label to pull the correct version of installed apps
- Fixed logic to clear the targetDir variable when scrubbing Installomator label fragments
- Fixed case on variables (Issue #178)
- Added logic to ignore PWA apps from Chrome & Edge (Issue #178)
- Added --reset-labels trigger functionality (Issue #171)
- Fixed error extraction from Installomator logs. Used in webhooks. The previous implementation returned null. (PR #174)
- Fixed Jamf Self Service Icon Overlay & added support for Jamf Self Service+ (PR #173)
- Added option to set the Dialog Icon to a custom filepath or URL via MDM or CLI (#179)
- New `restart_aap` function to handle all LaunchDaemon restart logic
- Fixed a bug that would result in a `Print: Entry, ":userInterface:dialogElements", Does Not Exist` message if no language entries exist in the PLIST
- Logging improvements

## New features/Specific Changes in 3.3
- Added receipt support for patching events. Each app patched by App Auto Patch now writes a JSON receipt into the AAP management folder `/Library/Management/AppAutoPatch/receipts`. Successful and failed patch attempts are recorded. 
- New `AAP-LatestPatches` Jamf Pro EA makes reporting on app patching easy. The script will report the successful and failed patch attempts along with a timestamp, version, Installomator exit code, and status.

## New features/Specific Changes in 3.2
 - Added [multi-language support](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/User-Interface-%7C-Multi%E2%80%90Language-Support): Entries can be added to the managed configuration profile for multiple languages, based on the setting for the user in macOS
 - Added [--workflow-install-now-silent](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Workflows#workflow-install-now-silent-version-32) option which runs through the workflow without deferrals but does not display dialogs
 - Added option to [disable Installomator Updates](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Installomator-Integration#installomator-update-disable) using <key>InstallomatorUpdateDisable</key> <string>TRUE,FALSE</string>
 - Added dialogTargetVersion and set to version 2.5.5 as minimum required due to issues with the deferral menu on older versions

## Getting Started with App Auto-Patch

App Auto-Patch automatically installs itself and the necessary components anytime it's run from outside the working folder `/Library/Management/AppAutoPatch/`
For more information on getting started and testing, please visit the [AAP Wiki](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki) page for more information

- After installation, you can run `sudo appautopatch` from the terminal with any parameters to configure as you'd like. Examples:

`sudo appautopatch --interactiveMode=2 --workflow-install-now --deadline-count-focus=2 --deadline-count-hard=4 --ignored-labels="microsoft* googlechrome* jamfconnect zoom* 1password* firefox* swiftdialog" --verbose-mode`

Or trigger the script directly to perform an install with the parameters you'd like. Example:

`./App-Auto-Patch-via-Dialog.zsh --interactiveMode=2 --workflow-install-now --deadline-count-focus=2 --deadline-count-hard=4 --ignored-labels="microsoft* googlechrome* jamfconnect zoom* 1password* firefox* swiftdialog" --verbose-mode`

 - You can find a mapping of 2.x variables to 3.5.0 configuration and command line options from the following TSV file: [Migration Options](https://github.com/App-Auto-Patch/App-Auto-Patch/blob/main/Resources/App-Auto-Patch%203.0.0-Migration-Options.tsv)
 - Profile Manifests to assist with building a configuration profile can be found in the Resources folder: [Profile Manifests](https://github.com/App-Auto-Patch/App-Auto-Patch/tree/main/Resources/Manifests)
 - An example configuration profile and a profile & plist containing all available options can be found in the resources: [Example Configurations](https://github.com/App-Auto-Patch/App-Auto-Patch/tree/main/Resources)

- To reset AAP to defaults:
  `./App-Auto-Patch-via-Dialog.zsh --reset-defaults`

- Clear Ignored, Required, Optional, and Excluded Background Labels:
  `./App-Auto-Patch-via-Dialog.zsh --reset-labels`

- Uninstall App Auto Patch:
  `./App-Auto-Patch-via-Dialog.zsh --uninstall`

## Learn More 

Please review the wiki: [App Auto-Patch Wiki](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki)

- [Getting Started](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Getting-Started)

- [Deferral Behavior](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Deferral-Behavior)

- [Configuration Settings](https://github.com/App-Auto-Patch/App-Auto-Patch/wiki/Configure-Settings)


***

You can also join the conversation at the [Mac Admins Foundation Slack](https://www.macadmins.org) in channel [#app-auto-patch](https://macadmins.slack.com/archives/C05D69E7SBH).

## Thank you
To everyone who has helped contribute to App Auto-Patch, including but not limited to:

- Robert Schroeder ([@robjschroeder](https://github.com/robjschroeder))
- Andrew Spokes ([@TechTrekkie](https://github.com/TechTrekkie))
- Dan Snelson ([@dan-snelson](https://github.com/dan-snelson))
- Andrew Clark ([@drtaru](https://github.com/drtaru))
- Andrew Barnett ([@andrewmbarnett](https://github.com/AndrewMBarnett))
- Trevor Sysock ([@bigmacadmin](https://github.com/bigmacadmin))
- Bart Reardon ([@bartreardon](https://github.com/bartreardon))
- Charles Mangin ([@option8](https://github.com/option8))
- Gil Burns ([@gilburns](https://github.com/gilburns))
### And special thanks to the Installomator Team
- Armin Briegel ([@scriptingosx](https://github.com/scriptingosx))
- Isaac Ordonez ([@issacatmann](https://github.com/issacatmann))
- Søren Theilgaard ([@Theile](https://github.com/Theile))
- Adam Codega ([@acodega](https://github.com/acodega))

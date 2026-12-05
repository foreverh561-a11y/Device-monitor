# Device Monitor 5.0 — Android source

Native Java Android app (min SDK 29, compile/target SDK 35). No root, subscription, or account required. Optional offline accounts are supported, with country/region and 12-hour, 24-hour or system time format preferences per account or guest. Default is 12-hour. Time zone and daily boundaries follow the phone. No analytics or telemetry. Only explicit direct HTTPS downloads use network access. Android provides historical events; the app does not continuously collect data when closed.

## Features
- New midnight-blue cards, gradient dashboard, weekly chart, app icons and simplified security review with expandable plain-language reasons. Temperature labels are approximate general guides, not manufacturer limits.
- Local account registration, sign-in, sign-out, deletion and guest mode. Username or email is only a local identifier; no email verification, online login, recovery, Google login or cloud sync. Password verifiers use PBKDF2-HMAC-SHA256 (600,000 iterations) and individual random salts in private app preferences. Profiles do not separate or restrict access to device-wide usage history. Uninstalling/clearing app data removes accounts. Do not reuse other passwords.
- Home, screen time, battery, background activity, security, tools, settings.
- Screen time counts interactive device intervals once, regardless of simultaneous apps. Unique active app time counts the union of unlocked, interactive intervals with at least one recorded resumed package. Concurrent app time counts intervals with two or more resumed packages. The non-overlapping allocation splits each interval evenly across those packages; this is not measured attention. Raw resumed time is shown separately and can overlap. Unknown screen state is excluded. Totals stop at the query snapshot rather than projecting old events forward. Android event retention, identical activity instances, device quirks, and paused picture-in-picture can limit accuracy. The headline unlocked-screen estimate excludes lock-screen intervals and unknown lock state. Total interactive screen includes all interactive intervals. The three lock-state buckets partition interactive time. Android Digital Wellbeing may use different rules; exact agreement is not promised.
- Battery sensors and direct link to Android's own per-app battery usage estimates. Public APIs do not expose precise per-app energy use or all running processes.
- Security review: third-party apps with sensitive requested/granted permission flags, declared accessibility/notification listener services, older target API or installer-source indicators. No malware verdict, signature trust database, automatic removal, or guarantee of safety. System apps excluded. Special permissions may need manual checking. Scan is local.
- APK download: enter trusted direct HTTPS URL, use Android DownloadManager, save to Downloads. Not a store scraper or installer; downloaded files are not automatically verified or installed. The OS controls download behavior and redirects.
- File editor: Android document picker, UTF-8 text up to 1 MiB; exports a copy. No unrestricted filesystem or app-private folder access.
- APK inspector: package/version/target/permissions when parseable, SHA-256 hash and archive entry names. Hash is not a malware or signature verification. APK input <=256 MiB; no extraction to arbitrary paths. Plain UTF-8 assets under assets/ or res/raw/ can be edited, one per exported copy; no compiled manifest/resource/DEX editing. Output is an unsigned APK copy, original remains intact. Old signature files are removed; use your own authorized signing key and zipalign/apksigner externally. Cannot update an original app without the appropriate signing key. Do not modify apps without authorization.

## Build APK
Use Android Studio with JDK 17, Android SDK platform 35 and Gradle 8.9. Run `gradle :app:assembleDebug`, or upload the extracted project (including hidden `.github` directory) to a GitHub repository. Under Actions > Build Android APK > Run workflow, download DeviceMonitor-APK artifact. Extract its DeviceMonitor.apk. Debug builds are signed by the build environment; an APK built with a different debug key may not update an installed prior copy. This project does not contain a built APK.

## Test
```
mkdir -p /tmp/dmtest
javac -d /tmp/dmtest app/src/main/java/com/devicemonitor/app/{UsageCalculator,ArchiveEditor,PasswordVerifier}.java tests/*.java
java -cp /tmp/dmtest com.devicemonitor.app.UsageCalculatorTest
java -cp /tmp/dmtest com.devicemonitor.app.ArchiveEditorTest
java -cp /tmp/dmtest com.devicemonitor.app.PasswordVerifierTest
```
Eight screen/event scenarios, archive editing checks and five password verifier checks passed locally. Android SDK unavailable in authoring environment, so Android compilation, permission flows and device integration remain unverified.

## v5.0 expansion (source preview)
This release retains v4 behavior and adds the following source implementations:
- Shared appearance palette: midnight, white/light, pure black AMOLED, neon purple, hacker green, glass light, follow system; selectable accent colors. Applies to main, account, security, workspace and new tools screens. Native dialog and widget styling is not fully customized.
- Usage explorer: latest 80 recorded resume events today, seven-day calendar, concurrent app time, local daily screen goal evaluated in the explorer, and exportable text usage report. No background limits, sleep measurement or overlay.
- Battery lab: Android health status and cycle count when reported, sampled battery level/temperature/plug state, graph of observed temperature samples and rough short-term discharge rate (not per-app). Samples at most once/minute while dashboard is visible or on entering lab, up to 720 samples or 7 days; gaps are not measured. No precise capacity percentage or full charge session tracking.
- Performance/network: RAM, storage, logical cores, uptime, hardware/OS/sensor count, device-wide total/mobile network bytes since boot, optional 3-second refresh while page is visible. No per-app CPU/FPS, in-game overlay, or Wi-Fi-specific accounting.
- Device Detective: local rule-based temperature, storage and memory guidance plus navigation to related tools; not an AI service.
- Security: installed non-system app snapshots with version/requested permission differences, visible non-system apps without launcher intent, APK current signer fingerprint comparison (not independent cryptographic verification), optional browser lookup of SHA-256 hash on VirusTotal after confirmation. No automatic upload, removal or malware verdict.
- Files: selected-folder large-file list and bounded SHA-256 duplicate detection; base APK extraction from visible installed apps (split APKs not included); ZIP entry viewer; literal text search in existing editor. No broad storage permission or automatic deletion. Directory scan uses Android picker and may be limited by provider.
- Privacy controls to clear battery/app snapshots; manual links to GitHub releases and build artifacts; home-screen battery widget with periodic system refresh and refresh on opening dashboard.
- Existing local accounts, regions, AM/PM preference and multitasking-aware calculations retained.

Not implemented in v5: continuous alerts and floating usage counter, monthly calendar with persistent historical totals, sleep estimates, complete charging session or per-app battery tracking, full APK/smali/compiled resource editing or signing, custom resumable downloader, ZIP creation/extraction, full code syntax highlighting, drag-and-drop dashboard, animations, profile photos, achievements, full Arabic localization, Shizuku, in-game overlay/FPS, online accounts/cloud sync, automatic update checks, or functional experimental feature switches. These need additional implementation or permissions; no fake placeholder measurements are used. The app uses Android's own Downloads interface for download management.

For a ZIP-only repository, upload `DeviceMonitor-v5-Android-Source.zip` and update the existing workflow unzip step to `unzip -o DeviceMonitor-v5-Android-Source.zip -d source`. The root of this ZIP contains `app/`, Gradle files, tests and workflow. Debug signing may change between CI builds; an existing installation may reject an update. Uninstalling clears local accounts and preferences; export reports before doing so. v5 Android compilation and device integration remain unverified; existing pure-Java tests and XML parsing passed locally.

# Tauri 2 constraints for a local-first mail client (desktop + mobile)

Research notes for [Ce que Tauri 2 permet pour un client mail desktop+mobile](https://github.com/LeoMartinDev/relay/issues/2).
Relay is a personal multi-account mail client: desktop and mobile are first-class; the local store is a working copy; Gmail, Outlook, and IMAP/SMTP remain canonical; there is no Relay server. Tauri 2 is already chosen.

**Versions quoted (as of 2026-08-20):**

- Tauri 2.0 stable announced 2024-10-02. ([Tauri 2.0 Stable Release](https://v2.tauri.app/blog/tauri-20/))
- Crate `tauri` newest on crates.io: **2.11.5** (published 2026-07-01). ([crates.io/crates/tauri](https://crates.io/crates/tauri))
- Official plugins live in [tauri-apps/plugins-workspace](https://github.com/tauri-apps/plugins-workspace) (`v2` branch), MSRV **1.77.2**. ([plugins-workspace README](https://github.com/tauri-apps/plugins-workspace/blob/v2/README.md))
- Plugin crate versions cited below are those on the `v2` branch / crates.io at research time (`tauri-plugin-http` 2.5.9, `tauri-plugin-sql` 2.4.0, `tauri-plugin-notification` 2.3.3, `tauri-plugin-stronghold` 2.3.1, `tauri-plugin-localhost` 2.3.2).

Primary sources only: [v2.tauri.app](https://v2.tauri.app/), GitHub `tauri-apps/*`, IETF RFC 8252, SQLite, and Apple / Android / Google docs that own the OS or Provider claim.

---

## 1. Supported shells and real mobile maturity

### What Tauri 2 claims

Tauri 2 targets **Linux, macOS, Windows, Android, and iOS** from one codebase: JS frontend, Rust application logic, Swift/Kotlin for deep system integration. ([Tauri 2.0 homepage](https://v2.tauri.app/); [What is Tauri?](https://v2.tauri.app/start/))

Official desktop floors:

- **macOS** Catalina (10.15)+; iOS needs full Xcode. ([Prerequisites](https://v2.tauri.app/start/prerequisites/))
- **Windows** 7+; Microsoft Edge **WebView2** is required (Evergreen Bootstrapper). MSI still needs VBSCRIPT, which Microsoft is deprecating. ([Prerequisites](https://v2.tauri.app/start/prerequisites/); [wry README](https://github.com/tauri-apps/wry/blob/dev/README.md) also lists Windows 7, 8, 10, 11)
- **Linux**: WebKitGTK 4.1 (`libwebkit2gtk-4.1-dev` on Debian). Distro packages differ. ([Prerequisites](https://v2.tauri.app/start/prerequisites/))

Mobile toolchains (official):

- **Android**: Android Studio + SDK Platform / Platform-Tools / NDK / Build-Tools / cmdline-tools; `rustup` targets `aarch64-linux-android`, `armv7-linux-androideabi`, `i686-linux-android`, `x86_64-linux-android`. ([Prerequisites](https://v2.tauri.app/start/prerequisites/))
- **iOS**: `rustup` targets `aarch64-apple-ios`, `x86_64-apple-ios`, `aarch64-apple-ios-sim`; CocoaPods. ([Prerequisites](https://v2.tauri.app/start/prerequisites/))
- Google is moving to **16 KB memory pages** for new Android submissions; Tauri documents NDK 28+ or a `rustc` linker flag. ([Mobile Plugin Development](https://v2.tauri.app/develop/plugins/develop-mobile/))

Capabilities can be scoped to `linux` / `macOS` / `windows` / `iOS` / `android`. ([Capabilities](https://v2.tauri.app/security/capabilities/))

### Maturity: production-possible, not desktop-parity

The 2.0 **RC** post (2024-08-01) walked back the “mobile as a first-class citizen” promise: the project can only “build the foundation for mobile” and iterate with adopters. It still says you **can** ship production Android/iOS apps with Tauri *now*, while acknowledging DX gaps and missing desktop plugins on mobile. ([Tauri 2.0 Release Candidate](https://v2.tauri.app/blog/tauri-2-0-0-release-candidate/))

The 2.0 **stable** post (2024-10-02) repeats: mobile is a headline feature; “We are not completely happy about the developer experience at the moment”; “On mobile not all of the official plugins are supported.” Focus after 2.0 is DX, docs, and mobile flow to published stores. ([Tauri 2.0 Stable Release](https://v2.tauri.app/blog/tauri-20/))

The official plugin matrix is the concrete gap list. Desktop-only (❌ iOS/Android): **autostart, CLI, positioner, single-instance, updater, window-state**. Marked unknown/untested (`?`) on mobile: **fs, localhost, persisted-scope, process, shell, stronghold, websocket** (workspace README). Fully listed on all five OS: **deep-link, http, log, notification, opener, os, sql, store, upload**, plus mobile-only plugins (biometric, NFC, barcode, haptics, geolocation). ([plugins-workspace README](https://github.com/tauri-apps/plugins-workspace/blob/v2/README.md))

Further mobile limits from first-party issues:

- **No multi-window API on Android or iOS.** ([tauri#12140](https://github.com/tauri-apps/tauri/issues/12140), [tauri#12142](https://github.com/tauri-apps/tauri/issues/12142), [wry#1580](https://github.com/tauri-apps/wry/issues/1580))
- Child webviews: wry documents `build_as_child` on macOS, Windows, Linux (X11 only) — not mobile. ([wry README](https://github.com/tauri-apps/wry/blob/dev/README.md))

**Implication for Relay:** one Tauri 2 app can cover the five shells. Treat mobile as a **supported but thinner** runtime: no tray, no autostart, no in-app updater (stores instead), one window, and several plugins still `?` or ❌. Mail logic that must run on all five OS should live in **Rust** (and thin Swift/Kotlin plugins), not in desktop-only plugins.

---

## 2. Webview: engine, limits, isolation, IPC

### Engines (OS webview, not bundled Chromium)

Tauri “relies on the operating system WebView and [does] not bundl[e] the WebView into the application binary.” ([Security](https://v2.tauri.app/security/)) Process-model footnote: **Windows = Microsoft Edge WebView2, macOS = WKWebView, Linux = webkitgtk**. ([Process Model](https://v2.tauri.app/concept/process-model/))

Mobile engines are the same OS widgets wry binds:

- **iOS**: WKWebView (Safari Develop menu inspects the webview). ([wry MOBILE.md](https://github.com/tauri-apps/wry/blob/dev/MOBILE.md))
- **Android**: Android System WebView (`chrome://inspect/#devices`). ([wry MOBILE.md](https://github.com/tauri-apps/wry/blob/dev/MOBILE.md))

Consequence: CSS/JS feature set, HTML mail rendering, and cookie/storage behaviour **differ by OS and by OS update**. There is no single Chromium version to pin. A minimal binary can be “little as 600KB” because the engine is not shipped. ([Tauri 2.0 homepage](https://v2.tauri.app/); [What is Tauri?](https://v2.tauri.app/start/))

Frontend: any stack that compiles to HTML/JS/CSS. ([What is Tauri?](https://v2.tauri.app/start/); homepage “Frontend Independent”)

### Process model and trust boundary

Each app has a **Core** process (Rust, full OS access) that creates windows/tray/notifications and **routes all IPC**. UI runs in WebView process(es). “never handle secrets in the Frontend”; put global state and DB in Core. ([Process Model](https://v2.tauri.app/concept/process-model/))

WebView code reaches the system **only** through IPC, gated by **capabilities**. Core/plugin Rust is unconstrained. ([Security](https://v2.tauri.app/security/); [Capabilities](https://v2.tauri.app/security/capabilities/); [Capability reference](https://v2.tauri.app/reference/acl/capability/))

### IPC

Two primitives: **Events** (one-way, both directions) and **Commands** (`invoke`, JSON-RPC-like; arguments and returns must be JSON-serializable). ([Inter-Process Communication](https://v2.tauri.app/concept/inter-process-communication/); [Calling Rust from the Frontend](https://v2.tauri.app/develop/calling-rust/))

Mobile entrypoint is `#[cfg_attr(mobile, tauri::mobile_entry_point)]` on `run()`. ([Calling Rust from the Frontend](https://v2.tauri.app/develop/calling-rust/))

CSP is optional in config; Tauri hashes local scripts and injects nonces when CSP is set. Connect to IPC with `ipc:` / `http://ipc.localhost` in the documented example. ([Content Security Policy](https://v2.tauri.app/security/csp/))

### Isolation pattern

Optional **isolation** intercepts every IPC message in a sandboxed `<iframe>`, encrypts with SubtleCrypto (AES-GCM, per-launch keys), then Core decrypts. Recommended “whenever it can be used.” Documented limitation: **ES modules will not load** inside the sandboxed iframe (Windows in particular cannot load external files there); Tauri inlines relative scripts at build. ([Isolation Pattern](https://v2.tauri.app/concept/inter-process-communication/isolation/))

Official docs do **not** mark isolation as desktop-only. They also do not certify it on WKWebView / Android WebView. Treat mobile isolation as **unverified by Tauri**, not as a promised control.

**Implication for Relay:** render Message HTML in the webview; keep tokens, IMAP passwords, and sync in Rust. Do not drive OAuth inside the app webview (see §5). UI toolkit is unconstrained as long as it is web.

---

## 3. Background process, periodic fetch, wake

**There is no first-party Tauri 2 plugin for background fetch, WorkManager, BGTaskScheduler, FCM, or APNs.** The official plugin list has notifications, not remote push or OS background-task wrappers. ([Features & Recipes](https://v2.tauri.app/plugin/); [plugins-workspace README](https://github.com/tauri-apps/plugins-workspace/blob/v2/README.md))

Tauri *does* document calling **shared Rust via JNI (Android) and FFI (iOS) “even when the application WebView is suspended.”** That is a hook for a *custom* plugin, not a scheduler. Lifecycle hooks: plugin `setup` (“run background tasks”), Android `onNewIntent` (notification click / deep link). ([Mobile Plugin Development](https://v2.tauri.app/develop/plugins/develop-mobile/); [Plugin Development](https://v2.tauri.app/develop/plugins/))

Desktop **autostart** exists (login launch) and is **❌ iOS/Android**. ([Autostart](https://v2.tauri.app/plugin/autostart/); plugins-workspace README)

### iOS / iPadOS (Apple)

- Apps do **not** keep a long-lived process. Background work is scheduled through `BGTaskScheduler`. ([BGTaskScheduler](https://developer.apple.com/documentation/backgroundtasks/bgtaskscheduler))
- **`BGAppRefreshTask`**: “short task typically used to refresh content” while backgrounded; requires the `fetch` capability. The system chooses *when*. ([BGAppRefreshTask](https://developer.apple.com/documentation/backgroundtasks/bgapprefreshtask))
- **`BGContinuedProcessingTask`**: long jobs that **start in the foreground** after a user action (export, etc.), may continue if the user backgrounds the app, show system UI, and are cancellable. Not a mail IDLE loop. Closing the app in the switcher cancels running tasks with no callback. ([Performing long-running tasks on iOS and iPadOS](https://developer.apple.com/documentation/backgroundtasks/performing-long-running-tasks-on-ios-and-ipados))
- **Local vs remote notifications:** local = app schedules content + trigger; remote = **your server** + **APNs**. Delivery is not guaranteed. ([User Notifications](https://developer.apple.com/documentation/usernotifications))

Tauri’s notification plugin on iOS uses `UNUserNotificationCenter` / `UNNotificationRequest` only (local). Channels are stubbed (`"not implemented"`). ([NotificationPlugin.swift](https://github.com/tauri-apps/plugins-workspace/blob/v2/plugins/notification/ios/Sources/NotificationPlugin.swift))

### Android (Google)

- **Doze** (device still, unplugged, screen off): suspends network, ignores wake locks, defers jobs/syncs/`JobScheduler`/standard alarms; brief maintenance windows. **App Standby** defers network for unused apps. Applies to all apps on Android 6+. ([Optimize for Doze and App Standby](https://developer.android.com/training/monitoring-device-state/doze-standby.html))
- Google’s recommended wake path for real-time messages is **FCM**, sharing one OS connection; high-priority FCM is for **user-visible** notifications. Maintaining your own persistent TCP is explicitly discouraged. Instant-messaging-style “must wake in Doze” without FCM is generally **not** an acceptable battery-optimization exemption. ([same](https://developer.android.com/training/monitoring-device-state/doze-standby.html))
- **WorkManager** is the supported persistent-work API. Periodic work has a **minimum interval of 15 minutes**, is inexact, and is subject to Doze. ([PeriodicWorkRequest](https://developer.android.com/reference/androidx/work/PeriodicWorkRequest); [Getting started with WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started))

**Implication for Relay:** on desktop, a running Core process can hold IMAP IDLE / HTTP watches. On mobile, that process **stops** when the OS suspends the app. Scheduled **local** notifications do not run Rust sync. True background sync needs a **custom** Swift `BGAppRefreshTask` / Kotlin `WorkManager` plugin that JNI/FFI’s into Rust for a **short** fetch — opportunistic, not IDLE. Provider **push** (APNs/FCM) needs a **server Relay does not have** (see §8).

---

## 4. Local notifications

First-party **`tauri-plugin-notification`** (JS + Rust): Windows, Linux, macOS, Android, iOS. Windows: “Only works for installed apps. Shows powershell name & icon in development.” ([Notifications](https://v2.tauri.app/plugin/notification/))

Capabilities: permission request, `sendNotification`, **actions** (including `foreground: false`, iOS `destructive`, text input), **attachments**, Android **channels**, `onAction`. ([Notifications](https://v2.tauri.app/plugin/notification/))

Scheduling is in the guest API (`Schedule.at` / `interval` / `every`, `allowWhileIdle`). `ScheduleEvery.Second` is **“Not supported on iOS.”** `ongoing` Android notifications are for a **service-managed** background task (download, music) — Relay would need that service. ([guest-js/index.ts](https://github.com/tauri-apps/plugins-workspace/blob/v2/plugins/notification/guest-js/index.ts); [JS reference](https://v2.tauri.app/reference/javascript/notification/))

iOS implementation is local `UNUserNotificationCenter` only; **not APNs**. Android channels work; iOS channel APIs reject. ([NotificationPlugin.swift](https://github.com/tauri-apps/plugins-workspace/blob/v2/plugins/notification/ios/Sources/NotificationPlugin.swift))

**Implication:** v1 can show **local** “new mail” toasts **when Core is running** (desktop always-on; mobile when foreground / just-synced). That is not Gmail-class push while the app is killed.

---

## 5. OAuth, deep links, credentials

### No first-party OAuth plugin

The official plugin catalog has **deep-link, opener, http, localhost, stronghold, biometric** — not OAuth, not ASWebAuthenticationSession, not Custom Tabs, not OS keychain. A 2023 request for an official OAuth plugin was closed in favour of deep-link. ([plugins-workspace#265](https://github.com/tauri-apps/plugins-workspace/issues/265); [Features & Recipes](https://v2.tauri.app/plugin/))

A **secure-storage / keychain** plugin was proposed ([plugins-workspace#2900](https://github.com/tauri-apps/plugins-workspace/pull/2900)) and is **not** an official v2 plugin in the support table.

Community plugins exist (`tauri-plugin-oauth`, `tauri-plugin-auth` for iOS `ASWebAuthenticationSession`) but are **not** first-party.

### How redirects must work (protocol + Providers)

[RFC 8252](https://datatracker.ietf.org/doc/html/rfc8252) (OAuth 2.0 for Native Apps):

- Native apps **MUST** use an **external** user-agent (system browser / OS auth session), **MUST NOT** use an embedded webview. (§5, §8.12)
- Public clients **MUST** implement **PKCE**. (§6)
- Redirect options: **private-use URI scheme**, **claimed https** (Universal Links / App Links), **loopback** `http://127.0.0.1:{port}/…` or `[::1]` (typical **desktop**). (§7.1–7.3)
- Claimed https “SHOULD” be preferred where the OS can guarantee the app. (§7.2)

Google (Gmail OAuth), same rules plus product bans:

- Installed apps open the **system browser** and handle a local redirect. ([OAuth 2.0 for iOS & Desktop Apps](https://developers.google.com/identity/protocols/oauth2/native-app))
- **Loopback** `http://127.0.0.1:port` / `[::1]:port`: supported for desktop; “support for the loopback IP address redirect option on **mobile apps is DEPRECATED**.”
- **Custom URI schemes**: documented for iOS; “**Custom URI schemes are no longer supported on Android** and Chrome apps.”
- **WKWebView** is a documented `disallowed_useragent` failure; use system browser / Sign in with Google / AppAuth. ([same Google page](https://developers.google.com/identity/protocols/oauth2/native-app))

### What Tauri actually gives Relay

| Need | First-party capability |
| --- | --- |
| Open system browser | **opener** `openUrl` — on iOS/Android “Only allows to open URLs via `open`”. ([Opener](https://v2.tauri.app/plugin/opener/)) |
| Receive `myapp://…` or https App/Universal Links | **deep-link**, all five OS. Mobile schemes **must** be in `tauri.conf.json` (no runtime register on macOS/iOS/Android). Desktop Linux/Windows can `register` at runtime. Linux/Windows deliver the URL as a **new process argv**; pair with **single-instance** (desktop-only). ([Deep Linking](https://v2.tauri.app/plugin/deep-linking/)) |
| Verified https callbacks | Android App Links (`assetlinks.json`); iOS Universal Links (`apple-app-site-association`). Needs a **host Relay does not operate** unless you publish static files somewhere. ([Deep Linking](https://v2.tauri.app/plugin/deep-linking/)) |
| Loopback listener for desktop OAuth | **Not** `tauri-plugin-localhost`. That plugin **serves app assets** on a port and is **`level = "none"` on Android and iOS**. ([Localhost](https://v2.tauri.app/plugin/localhost/); [localhost Cargo.toml](https://github.com/tauri-apps/plugins-workspace/blob/v2/plugins/localhost/Cargo.toml)) A tiny Rust `127.0.0.1` server in Core is the RFC 8252 desktop path. |
| In-app ASWebAuthenticationSession / Chrome Custom Tabs | **None first-party.** Custom Swift/Kotlin plugin. |
| HTTP token exchange | **http** plugin (JS) or `reqwest` from Rust on all five OS. ([HTTP Client](https://v2.tauri.app/plugin/http-client/)) |

### Secrets: not OS keychain

Map note (“secrets in the OS keychain”) is **not** implemented by a first-party plugin.

- **`tauri-plugin-stronghold`**: IOTA Stronghold encrypted **file vault**, password → 32-byte key (Argon2 helper). Cargo.toml marks android/ios `full`; workspace README still `?` on mobile. Path example: `{appDataDir}/vault.hold`. This is **not** Keychain/Keystore. ([Stronghold](https://v2.tauri.app/plugin/stronghold/); [stronghold Cargo.toml](https://github.com/tauri-apps/plugins-workspace/blob/v2/plugins/stronghold/Cargo.toml); [plugins-workspace README](https://github.com/tauri-apps/plugins-workspace/blob/v2/README.md))
- **`tauri-plugin-biometric`**: iOS/Android prompt only; does not store secrets. ([Biometric](https://v2.tauri.app/plugin/biometric/))

**Implication:** Account connect = **system browser + PKCE + deep-link** (Android: prefer **https App Links**, not custom schemes). Desktop may use **loopback** instead of (or in addition to) a custom scheme. Tokens stay in **Rust**; webview never sees them. Unlock UX on mobile can be biometric wrapping Stronghold or a future Keychain plugin.

---

## 6. Files, SQLite, size, backup

### Paths and fs

`appDataDir` / `appLocalDataDir` / `appConfigDir` / `appCacheDir` resolve to `{osDir}/{bundleIdentifier}`. iOS `resourceDir` is `{exe_dir}/assets`; Android resources are `asset://localhost/`, not a normal path. ([path API](https://v2.tauri.app/reference/javascript/api/namespacepath/))

**fs** plugin: scoped globs (`$APPDATA`, …), no `..` traversal. Default permission: read of app-specific dirs. iOS security-scoped URLs from the picker are managed by the plugin. Plugin README marks Android/iOS ✓; workspace README still `?`. ([File System](https://v2.tauri.app/plugin/file-system/); [fs README](https://github.com/tauri-apps/plugins-workspace/blob/v2/plugins/fs/README.md); [plugins-workspace README](https://github.com/tauri-apps/plugins-workspace/blob/v2/README.md))

**store**: KV JSON, listed on all five OS. ([plugins-workspace README](https://github.com/tauri-apps/plugins-workspace/blob/v2/README.md))

### SQLite

**`tauri-plugin-sql`** 2.4.0: sqlx; feature `sqlite` (also mysql/postgres, irrelevant for a local-first client). Cargo.toml: **full** on windows/linux/macos/android/ios. SQLite path is relative to **`BaseDirectory::AppConfig`**. JS: `Database.load('sqlite:test.db')`. Migrations in the Rust builder. Frontend `execute` is capability-gated (`sql:allow-execute`); default set is load/select/close. ([SQL](https://v2.tauri.app/plugin/sql/); [sql Cargo.toml](https://github.com/tauri-apps/plugins-workspace/blob/v2/plugins/sql/Cargo.toml))

Relay can also open SQLite **only in Rust** (rusqlite/sqlx) without exposing SQL to the webview — stricter than the plugin.

**Size:** Tauri does not cap DB size. SQLite’s own max is ~**17.5 TiB** at 4 KiB pages (default `SQLITE_MAX_PAGE_COUNT` 4294967294) or ~**281 TiB** at 64 KiB pages; default max string/BLOB **1e9** bytes. Real caps are **device disk** and **OS backup quotas**. ([SQLite Limits](https://sqlite.org/limits.html))

### Backup

Tauri has **no** iCloud Drive / Android Backup plugin.

**iOS / iCloud:** `Documents/` and `Application Support/` are backed up by default. Anything reconstitutable (large attachments, sync cache) **must** be excluded with `NSURLIsExcludedFromBackupKey` / `isExcludedFromBackup`. ([File System Basics](https://developer.apple.com/library/archive/documentation/FileManagement/Conceptual/FileSystemProgrammingGuide/FileSystemOverview/FileSystemOverview.html); [isExcludedFromBackupKey](https://developer.apple.com/documentation/foundation/urlresourcekey/isexcludedfrombackupkey)) Tauri fs does not document setting this flag — would be a small native/Rust `setattr` on iOS.

**Android Auto Backup:** on by default for API 23+ (`android:allowBackup`, default true). Includes internal files, DBs (`getDatabasePath` / `SQLiteOpenHelper`), and `getExternalFilesDir`. **Quota 25 MB per app** on Google Drive (latest backup only). Cache and `getNoBackupFilesDir()` are excluded. Sensitive apps should set `allowBackup=false` or exclude files via backup XML. Backup **kills the process** while copying. ([Back up user data with Auto Backup](https://developer.android.com/guide/topics/data/autobackup))

**Implication:** a full local Message cache will **not** fit in Android’s 25 MB cloud backup and **must not** ride iCloud as reconstitutable media. v1 should treat local store as **device-local**, exclude caches from backup, and never rely on OS backup as multi-device sync (already out of scope / ADR 0001).

---

## 7. Network, TLS, certificates

**`tauri-plugin-http`**: `fetch` from JS (capability URL allowlist) and `tauri_plugin_http::reqwest` from Rust. Documented **full** on all five OS. Default features: **`rustls-tls`**, http2, charset, system-proxy, cookies. Optional `native-tls`, `rustls-tls-native-roots`, `rustls-tls-webpki-roots`, `dangerous-settings`. ([HTTP Client](https://v2.tauri.app/plugin/http-client/); [http Cargo.toml](https://github.com/tauri-apps/plugins-workspace/blob/v2/plugins/http/Cargo.toml))

Default **rustls + webpki-roots** (not the OS certificate store unless you enable `rustls-tls-native-roots` / `native-tls`). Corporate MITM / extra CAs will fail until that is explicit.

**IMAP/SMTP/IDLE** are not HTTP: they belong in Rust crates (e.g. `imap` + rustls), not in the http plugin. WebView `fetch` is the wrong trust boundary for Provider traffic.

**`tauri-plugin-websocket`**: JS API over a Rust client; workspace README `?` on mobile. ([Websocket](https://v2.tauri.app/plugin/websocket/); [plugins-workspace README](https://github.com/tauri-apps/plugins-workspace/blob/v2/README.md)) Gmail/Graph HTTP and IMAP do not need this.

Apple **App Transport Security** applies to Apple HTTP APIs, not to a Rust TLS stack. Android **cleartext** policy similarly does not bind rustls. Still: do not use cleartext for Provider auth.

No first-party **certificate pinning** API; pinning would be custom rustls.

---

## 8. What breaks “one Rust binary + webview” for mail

The architecture (Core + OS webview) is fine for **compose, read, search offline, Account connect UI**. It is **not** a background mail daemon on mobile.

| Mail mechanism | Desktop Tauri 2 | Mobile Tauri 2 |
| --- | --- | --- |
| IMAP **IDLE** (long-lived TCP) | Works while the app process runs. Autostart can relaunch at login (desktop plugin). | OS suspends the process; Doze/App Standby **suspend network and jobs**; Apple does not offer unbounded background sockets. IDLE **dies**. |
| Periodic poll | Tokio interval in Core | Only via **custom** `BGAppRefreshTask` / WorkManager (≥15 min, inexact, opportunistic) calling into Rust while briefly awake |
| **Local** notification on new mail | Yes, from Core | Yes **if** Core ran a sync in that session or a background task completed; scheduling a toast does **not** sync |
| **Push** (Gmail `users.watch` → Pub/Sub; Graph change notifications; APNs; FCM) | Would need a **public HTTPS endpoint**. Gmail: Cloud Pub/Sub, watch renewed **≤7 days**, webhook or pull. ([Gmail push](https://developers.google.com/gmail/api/guides/push)) Relay has **no server**. No first-party FCM/APNs plugin. | Same server requirement. Android docs: use FCM, do not keep your own persistent connection. Apple remote notifications: **your server + APNs**. |
| OAuth in the **app webview** | Forbidden by RFC 8252 and Google (`disallowed_useragent` on WKWebView) | Same |
| Multi-window / tray “mail always running” | Tray + extra windows are desktop plugins | ❌ |

JNI/FFI from a native background callback into Rust is the **only** official mobile escape hatch when the webview is suspended. ([Mobile Plugin Development](https://v2.tauri.app/develop/plugins/develop-mobile/))

Gmail push also states notifications can be **delayed or dropped**; clients must still poll `history.list`. That is a Provider fact, independent of Tauri, and still needs a backend Relay refuses.

---

## 9. Facts that constrain the v1 spec

1. **Five shells, one web UI, Rust Core** is in-bounds for Tauri 2.x (`tauri` 2.11.x). Mobile is **stable but not plugin-complete**; do not spec tray, autostart, multi-window, or in-app updater on iOS/Android.
2. **HTML Message rendering** uses **WKWebView / WebView2 / WebKitGTK / Android WebView** — not a pinned Chromium. Sanitize in Core; never put tokens in the webview.
3. **Sync and Account credentials live in Core.** IPC is JSON commands/events with capabilities. Isolation is optional extra filtering, with a documented ES-module limitation.
4. **v1 notifications = local, Core-driven.** No first-party remote push. Mobile “new mail while killed” is **not** a Tauri feature and is incompatible with “no Relay server” if the bar is APNs/FCM.
5. **Account OAuth:** system browser + **PKCE**. Desktop: loopback `127.0.0.1` **or** custom scheme. Mobile: **deep-link**; Android Gmail must not rely on custom schemes (Google dropped them). Claimed **https** App/Universal Links need a static host. Do not use `tauri-plugin-localhost` for OAuth (asset server; no mobile).
6. **No first-party OS keychain.** Stronghold = passworded encrypted file. Biometric = unlock prompt only.
7. **SQLite is first-party on all five OS** (`tauri-plugin-sql` sqlite, or Rust-only sqlx/rusqlite under AppConfig/AppData). Size is disk, not Tauri. **Exclude** reconstitutable cache from iCloud; **do not** expect Android Auto Backup (25 MB) to hold a mailbox.
8. **TLS:** default http plugin is **rustls/webpki**, not OS roots. IMAP/SMTP need their own Rust TLS, same choice.
9. **IDLE is a desktop-foreground (or always-running desktop) feature.** Mobile v1 sync model is **foreground + opportunistic short background fetch** (custom plugin) + **open-to-sync**.
10. **UI toolkit** can be any web stack; native SwiftUI/Compose is only required for plugins Tauri does not ship (background tasks, Keychain, ASWebAuthenticationSession).

---

## 10. Open decisions this unblocks

These are now choosable from facts above; they are not decided here.

- **UI toolkit:** any HTML/JS/CSS framework (Svelte/React/Vue/vanilla). No Tauri constraint toward native UI. Mobile is a single webview window.
- **Notifications v1:** ship **`tauri-plugin-notification`** for local toasts when Core knows there is new mail. Explicitly **defer** APNs/FCM (would reopen “no Relay server”). Optional later: custom BGAppRefresh/WorkManager plugin whose only job is a short sync then a local notification.
- **Account connection / OAuth clients:**
  - **Desktop Gmail/Outlook:** public OAuth client, PKCE, **loopback** listener in Rust **or** deep-link custom scheme + single-instance; **opener** (or OS browser) for the authorize URL — not the app webview.
  - **iOS:** deep-link custom scheme and/or Universal Links; system browser via **opener**, or a **custom** `ASWebAuthenticationSession` plugin (not first-party).
  - **Android Gmail:** **App Links (https)**, not custom schemes; system browser via **opener**.
  - IMAP/SMTP password Accounts: form in UI → Core → Stronghold (or future Keychain plugin). Never store in `store` / web localStorage.
- **Local store engine:** **SQLite** is unblocked as the default (first-party plugin + mobile `full`). Alternative engines are not required by Tauri. Prefer Core-owned sqlx over exposing `sql:allow-execute` to the webview.
- **Secret storage v1:** Stronghold file in app data, password or biometric-gated; **or** a thin first-party-style Keychain/Keystore plugin you write. Do not wait for unmerged `secure-storage`.
- **Background policy to write into the spec:** desktop may IDLE while running; mobile v1 = sync on launch / resume / user refresh, plus optional OS-scheduled short fetch. Document that Inbox badges while killed are best-effort.

---

## 11. Uncertainties

- **fs / stronghold / websocket / localhost on mobile:** workspace README `?` vs several Cargo.toml `full` (sql/http/stronghold) or `none` (localhost). Runtime quality on iOS/Android for Stronghold and fs is **not certified** by the README matrix.
- **Isolation pattern on WKWebView / Android WebView:** undocumented; iframe + SubtleCrypto assumed.
- **WebView HTML mail quirks** (CID images, sandboxed iframes for Message bodies, CSP vs `asset:`): not specified by Tauri; must be prototyped per OS.
- **Google App Check / iOS App Attest** for Gmail OAuth: recommended by Google; no Tauri plugin.
- **`BGContinuedProcessingTask` availability** is recent iOS; using it for “user tapped Sync” is plausible but unproven with Tauri’s generated Xcode project.
- **Exact WorkManager 15-minute constant** is `MIN_PERIODIC_INTERVAL_MILLIS` in AndroidX; OEM battery killers can delay further. ([PeriodicWorkRequest](https://developer.android.com/reference/androidx/work/PeriodicWorkRequest))
- **WebView2 on Windows 7** vs Microsoft’s current support window: wry still lists 7–11; shipping policy may want a higher floor.
- **Plugin crate versions move independently** of `tauri` 2.11.5; pin both in the app.
- Outlook/Microsoft redirect URI **product** rules were not pulled from Microsoft docs in this pass; RFC 8252 + the same Tauri deep-link/opener split still apply. Confirm Entra public-client redirect types before registering the Outlook client.

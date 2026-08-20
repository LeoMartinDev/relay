# How Relay talks to Gmail (v1)

**Ticket:** [Comment Relay parle à Gmail](https://github.com/LeoMartinDev/relay/issues/3)
**Map:** [Spec v1 de Relay](https://github.com/LeoMartinDev/relay/issues/1)
**Domain (locked):** Relay is a personal multi-account email client. No Relay server. The Provider is canonical. Desktop + mobile. Inbox = union of Provider inboxes. Vocab: Relay, Account, Provider, Message, Thread, Inbox.

This note answers: for a Gmail Account, should v1 specify the Gmail API, IMAP/SMTP, or a mix — and what that implies for auth, sync, push, quotas, and the adapter the core sees.

Every factual claim below is tied to a first-party Google page.

---

## Recommendation (v1)

**Use the Gmail API only.** Do not speak IMAP or SMTP to a Gmail Account.

| Decision | Choice | Why (one line) |
| --- | --- | --- |
| Protocol | Gmail REST API (`gmail.googleapis.com`) | Native Threads, labels, history, drafts; Google tells IMAP/SMTP clients that need less than permanent-delete to migrate here. |
| Scope | `https://www.googleapis.com/auth/gmail.modify` | Least-privilege mail-client scope: read, compose, send, label, trash. Not `https://mail.google.com/` (permanent delete). |
| Auth | Installed-app OAuth 2.0 (Desktop + iOS + Android clients), PKCE, system browser | Matches Tauri desktop + mobile; no Relay server to hold a client secret. |
| Sync | Full sync then `users.history.list`; poll | Incremental, label-accurate, works with no Relay server. |
| Push | **Out of v1.** Poll `history.list`. | `users.watch` delivers only via Cloud Pub/Sub to a backend. That is a Relay server. |
| Send | `users.messages.send` / `users.drafts.send` | SMTP requires `https://mail.google.com/` and Google treats SMTP-only as a minimum-scope violation. |
| IMAP | Separate **IMAP Provider**, not the Gmail Account path | Labels-as-folders, All Mail, folder-size caps, 15-client cap, daily bandwidth, and the broadest OAuth scope. |

A Gmail Account’s Inbox in Relay is the set of Threads that currently carry Gmail’s `INBOX` system label. Archive is “remove `INBOX`”. That mapping is the Provider’s own model, not a Relay invention.

---

## 1. Auth

### 1.1 Client type: installed / native, not “web”

Google’s OAuth 2.0 overview treats phones, tablets, and computers as **installed applications**. You register a client per platform: Android, iOS (also used for macOS), or **Desktop app** — not a “Web application” client. Installed apps “cannot keep secrets”; a Desktop client secret in a Tauri binary is not a secret. Refresh tokens are always returned for installed apps.

- Overview: <https://developers.google.com/identity/protocols/oauth2>
- Installed / iOS / desktop flow (PKCE, loopback, system browser): <https://developers.google.com/identity/protocols/oauth2/native-app>
- Policies (one OAuth client per platform; do not use a web client for native/mobile): <https://developers.google.com/identity/protocols/oauth2/policies>

Desktop (macOS / Linux / Windows, not UWP): Google recommends listening on a loopback address (`http://127.0.0.1:port` or `http://[::1]:port`) and registering the client as **Desktop app**. Use PKCE (`S256`). Open the **system browser**, not an embedded webview (`disallowed_useragent`). Loopback redirect on **mobile** is deprecated.

Relay v1 therefore registers at least:

- one **Desktop app** client (Tauri desktop, loopback + PKCE),
- one **iOS** client (and Android if Android ships),

in the same Cloud project, with Gmail API enabled.

OAuth 2.0 Policies also require tokens encrypted at rest. That matches the map’s “secrets in the OS keychain”.

### 1.2 Scopes a mail client actually needs

Gmail classifies scopes on [Choose Gmail API scopes](https://developers.google.com/workspace/gmail/api/auth/scopes):

| Scope | Class | What it allows | Enough for Relay? |
| --- | --- | --- | --- |
| `gmail.labels` | Non-sensitive | See/edit labels only | No — no bodies. |
| `gmail.send` | **Sensitive** | Send on the user’s behalf | No — cannot read Inbox. |
| `gmail.readonly` | **Restricted** | View messages and settings | Read-only client. No archive/send/drafts. |
| `gmail.compose` | **Restricted** | Manage drafts and send | No read of existing mail. |
| `gmail.modify` | **Restricted** | Read, compose, send. **Does not** allow immediate permanent delete bypassing Trash | **Yes — v1 default.** |
| `https://mail.google.com/` | **Restricted** | Full mailbox including permanent delete | Only if v1 specified skip-Trash delete. It should not. |

Google’s own copy on `https://mail.google.com/`: request it **only** if the app must immediately and permanently delete threads and messages, bypassing Trash; all other actions use less permissive scopes.

IMAP/SMTP OAuth is **not** a narrower door. The SASL XOAUTH2 spec states the scope for IMAP, POP, and SMTP is `https://mail.google.com/`, and: if the app does not need that full mail scope, **migrate to the Gmail API and use more granular restricted scopes**.

- IMAP/SMTP OAuth: <https://developers.google.com/workspace/gmail/imap/xoauth2-protocol>

Google’s OAuth verification FAQ is explicit that IMAP/SMTP **always** pull in `https://mail.google.com/`, that using that scope without skip-Trash delete violates least privilege, and that SMTP-only (send via SMTP with the full mail scope) **violates the minimum-scope policy** — you must move to `gmail.send` on the API.

- FAQ, section “IMAP / SMTP”: <https://support.google.com/cloud/answer/13463817>

**v1 scope string:** `https://www.googleapis.com/auth/gmail.modify` (plus OpenID identity scopes `openid email profile` if Relay wants a stable Google account id / address on the consent response). Do not request `https://mail.google.com/`.

Approved Gmail use cases include “Built-in and web email clients that allow users to compose, send, read, and process email via a user interface.” Relay matches that. Limited Use (no ads, no resale, no training global ML on user mail) still applies.

- Workspace user data policy: <https://developers.google.com/workspace/workspace-api-user-data-developer-policy>
- Additional requirements (Limited Use, secure handling): <https://developers.google.com/terms/api-services-user-data-policy>

### 1.3 Restricted scopes, verification, CASA — what a *personal* installed app can do

`gmail.readonly`, `gmail.modify`, `gmail.compose`, and `https://mail.google.com/` are **restricted**. Restricted scopes require restricted-scope OAuth verification **unless the app qualifies for an exception**. If the app stores or transmits restricted-scope data **on servers**, a security assessment is required.

- Scopes page (“If you store restricted scope data on servers (or transmit), then you must go through a security assessment”): <https://developers.google.com/workspace/gmail/api/auth/scopes>
- Restricted-scope verification (exceptions, CASA when data is accessed from/through a third-party server, annual LOA): <https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification>
- Consent-screen categories (restricted → basic verification + additional verification + security assessment): <https://developers.google.com/workspace/guides/configure-oauth-consent>
- CASA process: <https://support.google.com/cloud/answer/13465431>
- App Defense Alliance CASA: <https://appdefensealliance.dev/casa>

**Exceptions that matter for Relay (daily driver, single person):**

From [When is verification not needed](https://support.google.com/cloud/answer/13464323) and the restricted-scope page:

| Exception | Meaning for Relay |
| --- | --- |
| **Personal use** | The app is for you (or fewer than 100 people you know). Verification is **not mandatory**. Users click through the **unverified app** warning. Growing past 100 users requires verification. |
| **Development / Testing / Staging** | Verification not required. Keep a separate Cloud project. Publishing status **Testing** = only allowlisted test users, **hard cap 100**, and (see below) **7-day refresh tokens**. |
| Internal / Workspace-only | Not Relay’s product shape (personal client, not an org app). |

**Publishing status vs token lifetime** (this is the daily-driver trap):

| Consent status | Who can sign in | Refresh tokens | Warnings |
| --- | --- | --- | --- |
| **Testing** + External | Only the ≤100 test-user list | Expire in **7 days** if any non-identity scope is requested | “App is in testing” UI |
| **Published** + External + **Unverified** | Any Google user, but **100-user cap** for sensitive/restricted | Normal lifetime (not the 7-day Testing rule) | “Unverified app” / Danger UI; app name/logo withheld |
| **Published** + **Verified** | Public | Normal lifetime | Normal consent |

Sources:

- 7-day Testing refresh tokens: <https://developers.google.com/identity/protocols/oauth2> (“Refresh token expiration”)
- App-state table (Testing vs Published Unverified vs Verified): <https://developers.google.com/identity/protocols/oauth2/production-readiness/overview>
- Personal-use / 100-user wording: <https://support.google.com/cloud/answer/13464323>
- “Production” = not personal use, not testing, not internal: <https://developers.google.com/identity/protocols/oauth2/policies>

Other refresh-token death reasons (must re-consent): user revoked access; unused for **six months**; user **changed password and the token includes Gmail scopes**; 100 refresh tokens per Google Account per client ID (oldest dropped); Workspace admin policy.

**Practical split for Relay:**

1. **Personal daily driver / v1 dogfood (the locked product):** stay under the personal-use / <100-user exception. **Do not leave the OAuth consent screen in Testing** if you want the client to stay signed in longer than a week. Publish the project (In Production) while remaining unverified; accept the unverified-app click-through. Tokens live in the keychain. No CASA, no public homepage, no Google review — because you are not asking Google to let *the public* grant `gmail.modify`.
2. **Public / store distribution:** that is a production app using restricted Gmail scopes. You must complete restricted-scope verification (brand + demo video + privacy policy on a public homepage + permitted type = email client). Google will then tell you whether a CASA assessment is required. Restricted-scope docs gate CASA on accessing restricted data **from or through a third-party server**. Relay has no Relay server, so argue local-only; **do not assume Google will waive CASA** — Trust & Safety decides after you submit. Assessment is annual. FAQ: restricted-scope verification ~**6 weeks**; Google does not charge for CASA, assessors do.

You **cannot** ship a public Gmail-capable Relay by “just using IMAP instead.” IMAP OAuth is the *broader* restricted scope, and the FAQ will tell you to migrate to the API.

Gmail no longer wants password sharing with third-party clients. App passwords are documented as **not recommended**; look for Sign in with Google.

- <https://support.google.com/mail/answer/7126229>

---

## 2. Mailbox model: Threads, labels, Inbox, archive, spam, trash, drafts, attachments

### 2.1 Threads are first-class on the API

A Thread is a Gmail conversation. `users.threads.list` lists them (`q` uses the same syntax as the Gmail search box; `labelIds` ANDs labels; `includeSpamTrash` defaults to excluding spam/trash). `threads.list` payloads do **not** include messages — call `threads.get`. Each Message has a `threadId`.

- Overview (Thread, Label, Draft, Message): <https://developers.google.com/workspace/gmail/api/guides>
- `threads.list`: <https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.threads/list>

Relay already presents mail as Threads. The Gmail adapter should sync Threads, not flatten to Messages and regroup locally.

### 2.2 Labels, not folders

Gmail organizes with labels. A Message may have many labels. Types:

- **SYSTEM:** `INBOX`, `SPAM`, `TRASH`, `UNREAD`, `STARRED`, `IMPORTANT`, `SENT` (not manually applied), `DRAFT` (not manually applied), plus `CATEGORY_*` tabs.
- **USER:** person-created labels.

Labels live on Messages. A Thread’s labels are the union of its Messages’. Adding a label to a Thread labels **existing** messages only; later arrivals do not inherit it. You cannot apply labels other than `DRAFT` to draft messages.

- <https://developers.google.com/workspace/gmail/api/guides/labels>
- Archive in the Gmail product: archived mail is still under All Mail; Gmail does not use folders. <https://support.google.com/mail/answer/9259770>

**Relay mappings (Provider-canonical):**

| Person action | Gmail API |
| --- | --- |
| Inbox | Threads with system label `INBOX` (`labelIds=INBOX` or `q=in:inbox`) |
| Archive | `messages.modify` / `threads.modify`: **remove** `INBOX` (do not add `TRASH`) |
| Mark read / unread | remove / add `UNREAD` |
| Star | add / remove `STARRED` |
| Move to spam | add `SPAM` (typically also drop `INBOX`) |
| Trash | `threads.trash` / `messages.trash` (adds `TRASH`; untrash exists) |
| Permanent delete | `messages.delete` — **requires** `https://mail.google.com/`. **Out of v1.** |
| Custom labels | `labels.*` + `modify` add/remove (up to 100 label ids per `messages.modify`) |

`messages.modify` is the label-edit RPC:

- <https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages/modify>

### 2.3 Drafts

Drafts are a **separate resource**. The draft has a stable id; the inner Message id **changes on every replace**. Drafts may only have the `DRAFT` label. Sending deletes the draft and creates a new Message with `SENT`.

- <https://developers.google.com/workspace/gmail/api/guides/drafts>

If Relay’s local composer is the working copy, either (a) keep drafts only locally until send (Provider never sees them — then they do not appear on the other shell), or (b) upsert via `drafts.create` / `drafts.update` so the Provider remains the bus (ADR 0001). v1 should pick (b) for drafts the person expects on both desktop and mobile.

### 2.4 Attachments and MIME

- Read: `messages.get` with `format=full` (parsed payload; attachment metadata + `body.attachmentId`) or `format=raw` (base64url RFC 822). Use `format=minimal` on already-cached messages (labels only). Then `messages.attachments.get` for bytes.
  - Formats: <https://developers.google.com/workspace/gmail/api/reference/rest/v1/Format>
  - `messages.get`: <https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages/get>
  - Attachments: <https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages.attachments/get>
- Send: build RFC 2822 MIME, base64url in `raw`, `messages.send` (media upload URI for large payloads). Upload modes: simple / multipart / resumable.
  - Sending: <https://developers.google.com/workspace/gmail/api/guides/sending>
  - Uploads: <https://developers.google.com/workspace/gmail/api/guides/uploads>
- Product size: personal Gmail **25 MB** total attachments per message. Workspace sending is typically 25 MB (some Enterprise editions higher on web). Over-limit on the web becomes a Drive link — a Gmail-web behavior, not something the API does for Relay.
  - <https://support.google.com/mail/answer/6584>

Replies that should stay in a Thread must set `threadId` and RFC 2822 `In-Reply-To` / `References` / matching `Subject` (sending guide).

### 2.5 Incremental sync (`history`)

Google documents two modes: **full sync** (first connect, or when history is gone) and **partial sync** (`history.list`). Push is optional and only *triggers* a partial sync.

Full sync: `messages.list` (or, for Relay, `threads.list`) → batch `messages.get` / `threads.get` (`format=full`/`raw` first time, `minimal` later) → persist the latest `historyId`.

Partial sync: `history.list?startHistoryId=…` returns `messageAdded`, `messageDeleted`, `labelAdded`, `labelRemoved` in chronological order. IDs in those records are typically only `id` + `threadId` — fetch the Message for body. `startHistoryId` is required. History IDs increase but are **not contiguous**. Invalid/stale id → **HTTP 404** → full sync. Records are “typically available for at least one week” and “typically valid for at least a week, but in some rare circumstances may be valid for only a few hours.”

Current mailbox `historyId` is also on `users.getProfile`.

- Sync guide: <https://developers.google.com/workspace/gmail/api/guides/sync>
- `history.list`: <https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.history/list>
- `getProfile`: <https://developers.google.com/workspace/gmail/api/reference/rest/v1/users/getProfile>

Batch HTTP: up to 100 calls per batch; Google **does not recommend** batches larger than 50 (rate limit). Each inner call still consumes quota.

- <https://developers.google.com/workspace/gmail/api/guides/batch>

---

## 3. Push vs poll — and doing it without a Relay server

### 3.1 Gmail API push (`users.watch` + Pub/Sub)

The API “notifies **your backend server** application.” Delivery is **Cloud Pub/Sub** only: you create a topic in **your** GCP project, grant `gmail-api-push@system.gserviceaccount.com` publish, then `users.watch` with that `topicName`. The project id in the topic **must match** the project executing `watch`.

Watch expires in **at most 7 days**; Google recommends renewing daily. Payload is `{ emailAddress, historyId }` — then you call `history.list`. Max **one notification per user per second** (extras dropped). Notifications can be delayed or dropped; you must still poll `history.list` as fallback.

Push subscription = HTTPS webhook to **your server**. Pull subscription = your process pulling Pub/Sub. Pull still needs GCP credentials on a Pub/Sub subscription, not the user’s Gmail OAuth token. Embedding a service account in a distributed desktop app is not “no Relay server”; it is a cloud backend stuffed into the binary.

Pub/Sub is a billed Google Cloud product (first 10 GiB/month of basic throughput free, then $40/TiB). Gmail watch traffic for one person is tiny; the blocker is architecture, not cents.

- Push guide: <https://developers.google.com/workspace/gmail/api/guides/push>
- `users.watch`: <https://developers.google.com/workspace/gmail/api/reference/rest/v1/users/watch>
- Pub/Sub pricing: <https://cloud.google.com/pubsub/pricing>

**v1: do not use `watch`.** It is incompatible with “no Relay server.”

### 3.2 Poll (v1)

The desktop/mobile process, while running (and on a conservative interval / OS wake), calls `history.list` from the last stored `historyId`. If 404, full sync. This is exactly the fallback Google already requires even with push. Cost: `history.list` = **2 quota units**; 6,000 units/user/minute is 3,000 such calls — polling every 15–60s per Account is nowhere near the cap.

IMAP `IDLE` (Gmail advertises `IDLE` in `CAPABILITY`) would give mailbox-open push without Pub/Sub. Using it for a Gmail Account reintroduces IMAP OAuth (`https://mail.google.com/`), a second protocol, and Google’s “migrate to the API” rule. **Do not mix IDLE + API in v1.**

---

## 4. Quotas, cost, limits

### 4.1 Gmail API quota units

- **1,200,000** units / minute / project
- **6,000** units / minute / user / project
- **80,000,000** units / day / project as a “daily billing threshold” (usage under it does not currently bill; Google plans charges for over-quota usage later in 2026 with ≥90 days notice)

Selected method costs (units): `getProfile` 1, `labels.list` 1, `history.list` 2, `messages.list` 5, `messages.modify` 5, `threads.list` 10, `messages.get` 20, `attachments.get` 20, `threads.get` 40, `messages.send` / `drafts.send` 100, `watch` 100.

Standard use is **no additional cost** today. Exponential backoff on 429 / user-rate-limit. Per-user rate limits “cannot be increased for any reason” (handle-errors doc).

- Usage limits: <https://developers.google.com/workspace/gmail/api/reference/quota>
- Errors: <https://developers.google.com/workspace/gmail/api/guides/handle-errors>
- 2026 quota/billing model: <https://developers.google.com/workspace/tools-safety>

A personal daily driver (a handful of Accounts, poll + opportunistic full body fetch) is not quota-bound. Initial full sync of a huge mailbox is the spike: batch `threads.get` (40 units) and stay under 6,000/min (~150 `threads.get`/min) with backoff.

API also: **500 recipients per email** (quota page). Workspace sending table: Gmail API 500 recipients/message vs SMTP-via-IMAP/POP **100**.

### 4.2 Product sending limits (independent of API vs SMTP)

- Personal Gmail: on the order of **500 messages/day** and **500 recipients in one message**; then 1–24h cooldown.
  - <https://support.google.com/mail/answer/22839>
- Google Workspace: **2,000** messages/user/day (1,500 mail merge; 500 trial); API 500 recipients/message; SMTP 100.
  - <https://support.google.com/a/answer/166852>

### 4.3 IMAP-specific caps (reasons not to use IMAP for Gmail)

- **15** simultaneous email clients per account (“Too many simultaneous connections”).
  - <https://support.google.com/mail/answer/7126229>
- Folder size limits in Gmail settings (1000 / 2000 / 5000 / 10000) can hide older mail from IMAP. API `ImapSettings.maxFolderSize` documents the same values.
  - <https://developers.google.com/workspace/gmail/api/reference/rest/v1/ImapSettings>
- IMAP sessions ~**24 hours**; with OAuth, ~access-token lifetime (**~1 hour**) per TCP connection. Reconnect + refresh.
  - <https://developers.google.com/workspace/gmail/imap/imap-smtp>
- Workspace bandwidth guidelines for IMAP: **2500 MB/day download**, **500 MB/day upload**; “no more than 500 labels” as a best practice.
  - <https://support.google.com/a/answer/1071518>
- Endpoints: `imap.gmail.com:993` (SSL), `smtp.gmail.com` 465/587.

None of these apply to the Gmail API path.

---

## 5. What Gmail IMAP offers — and what it breaks

Google documents IMAP extensions for “a more Gmail-like experience,” then immediately says web/mobile apps may instead want the REST API.

- <https://developers.google.com/workspace/gmail/imap/imap-extensions>
- IMAP/SMTP overview: <https://developers.google.com/workspace/gmail/imap/imap-smtp>

**What it offers**

- Standard IMAP + `IDLE` + `X-GM-EXT-1`.
- `X-GM-MSGID` / `X-GM-THRID`: 64-bit ids, decimal form of the API hex ids — so IMAP *can* name the same Message/Thread as the API.
- `X-GM-LABELS` FETCH/STORE/SEARCH.
- `X-GM-RAW`: Gmail search syntax.
- Special-Use `\All`, `\Drafts`, `\Sent`, `\Junk`, `\Flagged`, `\Trash`, plus Gmail `\Important`. `[Gmail]/All Mail` is the `\All` mailbox.
- XOAUTH2 (not passwords). IMAP is always on for personal Gmail as of January 2025 (no enable/disable toggle).

**What it breaks relative to Relay’s model**

1. **Labels become folders.** “Gmail treats labels as folders for the purposes of IMAP.” A Message with three labels appears as three folder listings. The core would have to reconstruct labels via `X-GM-LABELS` and treat folder SELECT as a view, not as identity — or it will show duplicates.
2. **All Mail (`\All`).** The special-use mailbox is the whole mailbox. Clients that also SELECT INBOX + every label folder duplicate the same Message. Google’s IMAP client tips exist because naive IMAP clients mishandle Sent, Drafts, delete, and spam.
   - <https://support.google.com/mail/answer/78892> — e.g. deleting from an IMAP folder lands in All Mail, not Trash, unless you point delete at Trash (then 30-day purge); don’t enable a second junk filter; don’t save a second Sent copy (Gmail already copies SMTP sends to Sent).
3. **Archive is not an IMAP folder.** Archive = not in INBOX, still in All Mail. A generic IMAP “move to Archive folder” is a Gmail-specific hack.
4. **User can hide labels from IMAP** and cap folder size; the API sees the real mailbox (`gmail.imap_admin` is Workspace domain-wide only).
5. **OAuth scope is the nuclear one** (`https://mail.google.com/`), which Google will reject at verification if you don’t need skip-Trash delete.
6. **Password IMAP is the deprecated path.** Sign in with Google / XOAUTH2 is what Google wants; app passwords are “not recommended.”

IMAP remains the right protocol for **non-Gmail** Accounts (the generic IMAP Provider). It is the wrong protocol for an Account whose Provider *is* Gmail.

---

## 6. Sending: Gmail API vs SMTP

| | Gmail API `messages.send` / `drafts.send` | SMTP `smtp.gmail.com` + XOAUTH2 |
| --- | --- | --- |
| Scope | `gmail.modify` or `gmail.compose` or `gmail.send` | **`https://mail.google.com/` only** |
| Google verification stance | Intended path | SMTP-only with full mail scope = **minimum-scope violation**; migrate to `gmail.send` |
| Threading | Set `threadId` + RFC headers | Headers only; easy to fork Threads |
| Drafts | First-class `drafts` resource, visible in Gmail | APPEND to `[Gmail]/Drafts` if you also speak IMAP |
| Recipients / message | 500 (API quota + Workspace table) | 100 for “SMTP by POP or IMAP users” |
| Quota units | 100 | IMAP/SMTP bandwidth + sending product limits |
| Mix with API sync | Same history stream (`SENT` label appears in `history`) | Second stack; Sent-copy pitfalls (Google: don’t save another copy) |

**v1: send only through the Gmail API.** A mix (API sync + SMTP send) still requires the full mail scope for SMTP, which is strictly worse than `gmail.modify` and fails Google’s least-privilege FAQ.

---

## 7. Adapter surface (what the Gmail Provider exposes to the core)

The core should not import Gmail types. The Gmail adapter implements the same Provider port as Outlook / IMAP, with Gmail-shaped behavior behind it.

**Identity & auth**

- Connect Account: installed-app OAuth (`gmail.modify`), PKCE, system browser, per-platform client ids.
- Store refresh token in the OS keychain; treat invalid_grant / password-change as “reconnect this Account.”
- Surface the unverified-app warning as an expected first-run step for personal use; do not pretend Google verified Relay.

**Read / sync**

- `list_threads(view)` where Inbox view = Provider label `INBOX` (exclude `SPAM`/`TRASH` unless asked).
- `get_thread` / `get_message` (`full`/`raw`/`minimal`).
- `get_attachment`.
- Incremental cursor: opaque `historyId` (persist per Account). `sync()` = `history.list` or full resync on 404.
- Search: pass through Gmail `q` (same as the Gmail search box) for this Account; do not invent a second language in the adapter.

**Write (Provider remains canonical)**

- `modify_labels` (read, star, custom labels).
- `archive` / `unarchive` = remove / add `INBOX`.
- `trash` / `untrash` (not `delete`).
- `spam` / `not_spam`.
- `upsert_draft` / `delete_draft` / `send_draft` / `send_message` (MIME + `threadId` for replies).
- `create_user_label` / `rename` / `delete`.

**Do not expose on the port**

- Pub/Sub watch, GCP project ids, quota units (adapter-internal).
- IMAP folders, All Mail, `X-GM-*`, SMTP.
- Permanent delete (would force `https://mail.google.com/`).

**Inbox union:** the core concatenates each Account adapter’s Inbox Threads. For Gmail that set is “has `INBOX`.” No Relay-side All Mail.

---

## 8. Consequences for the spec v1

1. Specify **one Gmail protocol: Gmail API**. IMAP/SMTP are the generic Provider, not a Gmail fallback or a send side-channel.
2. Specify **OAuth installed-app** (Desktop + mobile clients), scope **`gmail.modify`**, keychain-backed refresh tokens.
3. Write the personal-use path into the spec: unverified click-through, **<100 users**, **do not use Testing status** for a daily driver (7-day tokens). Public distribution is a later, explicit “submit restricted-scope verification (+ CASA if Google requires it)” gate — not a v1 blocker.
4. Specify **poll + `history.list`**, not `users.watch`. Push waits until someone reopens “Relay server” or accepts a Google Cloud sidecar.
5. Specify Gmail **labels** in the Gmail adapter; map Inbox/archive/spam/trash as above. Do not teach the core that Gmail has folders.
6. Specify send/drafts on the API; 25 MB personal attachment limit; 500 recipients/message on the API; personal daily send cap ~500.

That is enough for the spec to freeze the Gmail Account path without implementing the client.

---

## Sources (first-party)

**Gmail API**

- [Gmail API overview](https://developers.google.com/workspace/gmail/api/guides)
- [Choose Gmail API scopes](https://developers.google.com/workspace/gmail/api/auth/scopes)
- [Synchronize clients with Gmail](https://developers.google.com/workspace/gmail/api/guides/sync)
- [users.history.list](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.history/list)
- [Configure push notifications](https://developers.google.com/workspace/gmail/api/guides/push)
- [users.watch](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users/watch)
- [Manage labels](https://developers.google.com/workspace/gmail/api/guides/labels)
- [users.messages.modify](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages/modify)
- [users.threads.list](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.threads/list)
- [Create and send email messages](https://developers.google.com/workspace/gmail/api/guides/sending)
- [Create and send draft emails](https://developers.google.com/workspace/gmail/api/guides/drafts)
- [Upload attachments](https://developers.google.com/workspace/gmail/api/guides/uploads)
- [Message format](https://developers.google.com/workspace/gmail/api/reference/rest/v1/Format)
- [messages.get](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages/get)
- [messages.attachments.get](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages.attachments/get)
- [users.getProfile](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users/getProfile)
- [Usage limits](https://developers.google.com/workspace/gmail/api/reference/quota)
- [Resolve errors](https://developers.google.com/workspace/gmail/api/guides/handle-errors)
- [Batch requests](https://developers.google.com/workspace/gmail/api/guides/batch)
- [ImapSettings](https://developers.google.com/workspace/gmail/api/reference/rest/v1/ImapSettings)

**Gmail IMAP / SMTP**

- [IMAP extensions](https://developers.google.com/workspace/gmail/imap/imap-extensions)
- [IMAP, POP, and SMTP](https://developers.google.com/workspace/gmail/imap/imap-smtp)
- [XOAUTH2](https://developers.google.com/workspace/gmail/imap/xoauth2-protocol)
- [Add Gmail to another email client](https://support.google.com/mail/answer/7126229)
- [IMAP client settings](https://support.google.com/mail/answer/78892)
- [Gmail bandwidth limits (Workspace)](https://support.google.com/a/answer/1071518)

**OAuth / restricted scopes**

- [Using OAuth 2.0 to Access Google APIs](https://developers.google.com/identity/protocols/oauth2)
- [OAuth 2.0 for iOS & Desktop Apps](https://developers.google.com/identity/protocols/oauth2/native-app)
- [OAuth 2.0 Policies](https://developers.google.com/identity/protocols/oauth2/policies)
- [Restricted scope verification](https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification)
- [OAuth app state overview](https://developers.google.com/identity/protocols/oauth2/production-readiness/overview)
- [When is verification not needed](https://support.google.com/cloud/answer/13464323)
- [OAuth API Verification FAQ](https://support.google.com/cloud/answer/13463817)
- [Security assessment (CASA)](https://support.google.com/cloud/answer/13465431)
- [Configure OAuth consent](https://developers.google.com/workspace/guides/configure-oauth-consent)
- [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)
- [Workspace user data and developer policy](https://developers.google.com/workspace/workspace-api-user-data-developer-policy)

**Limits / pricing**

- [Limits for sending & getting mail](https://support.google.com/mail/answer/22839)
- [Gmail sending limits (Workspace)](https://support.google.com/a/answer/166852)
- [Send attachments](https://support.google.com/mail/answer/6584)
- [Organize & archive email](https://support.google.com/mail/answer/9259770)
- [Pub/Sub pricing](https://cloud.google.com/pubsub/pricing)
- [Workspace API quota/billing changes](https://developers.google.com/workspace/tools-safety)

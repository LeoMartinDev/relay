# How Relay talks to Outlook

Research for [Comment Relay parle à Outlook](https://github.com/LeoMartinDev/relay/issues/4), part of [Spec v1 de Relay](https://github.com/LeoMartinDev/relay/issues/1).

**Question.** For an Outlook / Microsoft 365 Account, which protocol should Relay specify in v1 — Microsoft Graph, IMAP/SMTP, or a mix — and what follows from that?

**Domain (locked).** Relay is a personal multi-account email client. No Relay server. The Provider is canonical. Desktop and mobile. Vocabulary: Relay, Account, Provider, Message, Thread, Inbox.

---

## Recommendation (v1)

**Specify Microsoft Graph as the Outlook Provider. Do not mix IMAP/SMTP on the same Outlook Account.**

| Choice | Verdict |
| --- | --- |
| Microsoft Graph only | **v1.** One delegated public-client registration covers outlook.com and Microsoft 365. Delta query is a local-store sync protocol. `conversationId` is the Thread key. Well-known folders map Inbox / archive / drafts / sent / junk / trash. `sendMail` writes Sent Items without SMTP AUTH. |
| IMAP/SMTP only | Rejected for the Outlook adapter. Still the path for *generic* IMAP Accounts. Microsoft treats IMAP/POP/SMTP as legacy protocols: basic features only, often disabled, OAuth scopes distinct from Graph `Mail.*`, no conversation grouping, no categories, no delta, send depends on SMTP AUTH (commonly off). |
| Mix (Graph read + SMTP send, or Graph + IMAP IDLE) | Rejected. Two OAuth resources, two failure modes, Sent Items / draft identity drift, and the only mix advantage (IMAP IDLE without a webhook host) does not justify the surface. |

Graph **change notifications** (webhooks, Event Hubs, Event Grid) need a publicly reachable receiver. That is a Relay server, which is out of scope. v1 **polls** Graph **delta query** while the shell is running. OS notifications are local, derived from that poll — not Graph push.

---

## 1. Auth

### Public client, not a confidential web app

Relay ships on the person's device and cannot hold a client secret. Microsoft classifies desktop and mobile apps as **public clients**: they authenticate **on behalf of the user**, not as an application identity. Public clients must not redeem codes with a `client_secret`. ([Public and confidential client apps](https://learn.microsoft.com/en-us/entra/identity-platform/msal-client-applications); [Auth code flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow).)

v1 registration:

1. Entra app registration with **Supported account types** = *Any Entra ID tenant + personal Microsoft accounts* so both work/school and outlook.com / Hotmail / Live can sign in. ([Register an application](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app).)
2. Platform **Mobile and desktop applications**. For a system browser (the right default for Tauri): redirect URI `http://localhost`. Embedded webview uses `https://login.microsoftonline.com/common/oauth2/nativeclient`. ([Configure desktop apps](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-desktop-app-registration).)
3. **Allow public client flows** = Yes.
4. Authorization code flow **with PKCE** (`code_challenge` / `code_verifier`). Native redirect URIs in the authorize request are `http://localhost` (system browser) or `…/nativeclient` (embedded). ([Auth code flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow).)
5. Refresh tokens: request `offline_access` with the Graph `Mail.*` scopes. Native refresh tokens are long-lived but can be revoked; the adapter must re-prompt. ([Auth code flow — refresh tokens](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow); IMAP OAuth doc also documents `offline_access` for the same identity platform. [Authenticate IMAP/POP/SMTP with OAuth](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth).)

Store tokens in the OS keychain (map constraint). No Relay-side token vault.

Windows Web Account Manager (WAM) does not need a redirect URI in MSAL; that is a later desktop optimization, not a v1 protocol choice. ([Configure desktop apps](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-desktop-app-registration).)

### Graph `Mail.*` scopes

The Outlook mail REST API is Graph, for **personal or organization** mailboxes. ([Outlook mail REST API](https://learn.microsoft.com/en-us/graph/api/resources/mail-api-overview).)

Delegated scopes Relay needs for the full mail loop:

| Scope | Why | Delegated `AdminConsentRequired` in Graph | Personal Microsoft accounts |
| --- | --- | --- | --- |
| `Mail.ReadWrite` | Read, draft, update, delete, move (archive / trash). Does **not** send. | No | Yes |
| `Mail.Send` | `sendMail`, send draft, reply, forward. Saves Sent Items even without `Mail.ReadWrite`. | No | Yes |
| `Mail.Read` / `Mail.ReadBasic` | Insufficient alone: no write, move, or (for Basic) body/attachments. | No | Yes |

Source: [Microsoft Graph permissions reference — Mail](https://learn.microsoft.com/en-us/graph/permissions-reference). `Mail.*.Shared` is work/school only; v1 is a personal client, so skip shared-mailbox scopes.

Least-privilege split (`Mail.Read` + `Mail.Send` without write) cannot archive, trash, or update drafts. v1 should request **`Mail.ReadWrite` + `Mail.Send` + `offline_access` + `openid`/`profile`/`User.Read`**.

### Publisher verification and who can actually consent

The permissions table saying admin consent is *not required* for delegated `Mail.ReadWrite` / `Mail.Send` is **not** the same as “every Microsoft 365 user can click Allow.”

- **Publisher verification** attaches a verified Partner ID to the app. Unverified publishers show as unverified on the consent prompt. ([Publisher verification](https://learn.microsoft.com/en-us/entra/identity-platform/publisher-verification-overview).)
- **Risk-based step-up consent** (on by default when user consent is allowed): newly registered **multitenant** apps that are **not publisher verified** and request more than basic sign-in/profile are treated as risky. Users cannot consent; the request steps up to **admin consent** (`AADSTS90094`). Applies to apps registered after 8 November 2020 requesting consent in a **foreign** tenant. ([Risk-based step-up consent](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-risk-based-step-up-consent); same policy restated in [publisher verification](https://learn.microsoft.com/en-us/entra/identity-platform/publisher-verification-overview).)
- Tenant admins are steered to allow user consent **only for verified publishers** (`microsoft-user-default-low`). Mailbox scopes are high-impact; many tenants disable user consent entirely. ([Configure user consent](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-user-consent).)

**Consequences for Relay.**

| Account | What the person hits |
| --- | --- |
| Personal Microsoft account (outlook.com, Hotmail, Live) | Delegated `Mail.Read`, `Mail.ReadWrite`, `Mail.Send` are marked available for MSA. No tenant admin. Unverified publisher is mainly a consent UX warning, not a hard block. |
| Microsoft 365 / work or school | Connecting Relay often needs **admin consent** until the publisher is verified, *and* still needs admin consent in locked-down tenants afterward. Treat “Need admin approval” as a supported, documented outcome — not a bug. |

v1 should plan publisher verification (Partner Center + publisher domain) before expecting Microsoft 365 Accounts to connect without an admin. Personal Accounts can ship earlier.

Do not use application (app-only) permissions. Those require a confidential client and admin consent for every mailbox — a Relay server.

---

## 2. Sync, Threads, folders, drafts, attachments

Graph is designed for a **local store** of a mailbox. The mail overview lists “Synchronize messages or mail folder hierarchy” and “Get notified of changes” as first-class use cases. ([Outlook mail REST API](https://learn.microsoft.com/en-us/graph/api/resources/mail-api-overview); [Outlook mail concept overview](https://learn.microsoft.com/en-us/graph/outlook-mail-concept-overview).)

Data plane: **primary** cloud mailboxes on Exchange Online (Microsoft 365) and personal Microsoft accounts. **Not** in-place archive mailboxes. Shared mailboxes exist but are out of Relay’s personal-client v1. ([Outlook mail concept overview](https://learn.microsoft.com/en-us/graph/outlook-mail-concept-overview).)

### Delta query (the sync protocol)

Delta query is a **pull** model: the app asks for changes since the last token. Change notifications are the **push** model. Microsoft’s own guidance is to use delta so you are not re-reading the whole collection (and to combine with notifications *when you have a receiver*). ([Delta query overview](https://learn.microsoft.com/en-us/graph/delta-query-overview).)

Message delta is **per folder**:

```http
GET https://graph.microsoft.com/v1.0/me/mailFolders/{id}/messages/delta
```

Follow `@odata.nextLink` until `@odata.deltaLink`. Persist the deltaLink. Replay it later for incremental creates/updates/deletes. Track **each folder** you care about (Inbox, Archive, Drafts, Sent, Deleted, Junk, and any user folders you sync). ([Delta query for messages](https://learn.microsoft.com/en-us/graph/delta-query-messages).)

Constraints that the adapter must implement:

- `$select`, `$top`, `$expand` work; `$search` does not on delta.
- `$filter` is only `receivedDateTime ge/gt`; a filtered delta returns **at most 5,000** messages.
- Default order is **not** guaranteed unless `$orderby=receivedDateTime desc`.
- `Prefer: odata.maxpagesize={x}` caps page size.
- `410 Gone` + `Location` with an empty delta token means **full resync** of that folder. ([Delta query overview](https://learn.microsoft.com/en-us/graph/delta-query-overview); [Delta query for messages](https://learn.microsoft.com/en-us/graph/delta-query-messages).)

Folder hierarchy itself also has a delta function on `mailFolder`. ([mailFolder resource](https://learn.microsoft.com/en-us/graph/api/resources/mailfolder).)

### Threads

Relay presents mail as Threads. Graph has **no** personal-mailbox Thread resource (do not use Microsoft 365 *group* `conversation` objects).

Each `message` has:

- `conversationId` — the conversation the Message belongs to (Relay Thread key on this Provider).
- `conversationIndex` — position in that conversation.

([message resource](https://learn.microsoft.com/en-us/graph/api/resources/message).)

The adapter:

1. Syncs Messages (per folder, via delta).
2. Groups them by `conversationId` into Threads.
3. On open-thread, can additionally `GET /me/messages?$filter=conversationId eq '{id}'` (list messages supports OData `$filter`). ([List messages](https://learn.microsoft.com/en-us/graph/api/user-list-messages).)

IMAP has no equivalent; a generic IMAP adapter would approximate Threads from RFC `Message-ID` / `References` / `In-Reply-To`. That is a different Provider’s problem.

### Folders vs Inbox vs archive

Outlook is **folder-based**: a Message lives in one `mailFolder` (`parentFolderId`). That is unlike Gmail labels. Well-known names are locale-independent. ([mailFolder](https://learn.microsoft.com/en-us/graph/api/resources/mailfolder); [mail API overview](https://learn.microsoft.com/en-us/graph/api/resources/mail-api-overview).)

| Relay concept | Graph well-known folder | Notes |
| --- | --- | --- |
| Inbox (this Account’s contribution) | `inbox` | Messages in Inbox. Optional later: `inferenceClassification` `focused` / `other` (Focused Inbox). |
| Archive | `archive` | One-click Archive **folder**, not Exchange Online Archive Mailbox. Graph **does not** access in-place archives. |
| Drafts | `drafts` | `isDraft` distinguishes unsent Messages. |
| Sent | `sentitems` | Graph send APIs save here by default. |
| Trash | `deleteditems` | `message: move` with `destinationId: deleteditems`. |
| Spam | `junkemail` | |
| Filed elsewhere | any other `mailFolder` | Not in the unified Inbox. |

Archive / trash / file = **`POST …/messages/{id}/move`** with a well-known name or folder id. Move **copies then deletes**; the Message `id` **changes** unless the adapter sent `Prefer: IdType="ImmutableId"`. ([message: move](https://learn.microsoft.com/en-us/graph/api/message-move); [mail API overview — IDs](https://learn.microsoft.com/en-us/graph/api/resources/mail-api-overview).)

v1 should use **immutable IDs** for the local store. Exception documented by Microsoft: sending a draft still mints a new id.

`GET /me/messages` walks the whole mailbox (including Deleted and Clutter), page size 1–1000, default 10. Use `$select` to avoid 504s. That listing is for search/debug, not the Inbox. Relay Inbox = union of each Account’s Provider inbox — for Outlook, **Messages currently in `inbox`**. ([List messages](https://learn.microsoft.com/en-us/graph/api/user-list-messages).)

**Categories** (`outlookCategory`, `message.categories`) are colored tags shared with calendar/contacts, not folders. They are the closest Outlook analog to extra labels. IMAP does not expose them. ([Outlook mail concept overview](https://learn.microsoft.com/en-us/graph/outlook-mail-concept-overview).)

### Drafts

Create draft → update → send, or create-and-send in one `sendMail`. Reply / reply-all / forward have both “do it now” and “create draft then send” variants. Drafts live in `drafts`; sent copies in `sentitems`. ([Create and send mail](https://learn.microsoft.com/en-us/graph/outlook-create-send-messages); [message methods](https://learn.microsoft.com/en-us/graph/api/resources/message).)

### Attachments

- **&lt; 3 MB:** `POST` on the message `attachments` collection.
- **3–150 MB:** `createUploadSession`, then ranged `PUT` (up to 4 MB per range). Resume-friendly.
- Exchange Online **default mailbox message size is 35 MB send / 36 MB receive**; admins may raise it up to 150 MB. Graph’s 150 MB upload cap is the API ceiling, not every mailbox’s quota.
- `hasAttachments` is **false** for inline-only images; parse `body` for `src`.

([Large attachments](https://learn.microsoft.com/en-us/graph/outlook-large-attachments); [createUploadSession](https://learn.microsoft.com/en-us/graph/api/attachment-createuploadsession); [Exchange Online limits](https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits); [message.hasAttachments](https://learn.microsoft.com/en-us/graph/api/resources/message).)

Bodies: default HTML; `Prefer: outlook.body-content-type="text"` for plain text. Graph strips unsafe HTML unless `Prefer: outlook.allow-unsafe-html`. MIME get/send is supported if Relay wants a raw RFC822 path. ([Create/send messages](https://learn.microsoft.com/en-us/graph/outlook-create-send-messages); [mail API overview](https://learn.microsoft.com/en-us/graph/api/resources/mail-api-overview).)

Graph JSON send allows **500** recipients across To/Cc/Bcc on one Exchange Online message. ([message resource](https://learn.microsoft.com/en-us/graph/api/resources/message).)

---

## 3. Push vs poll (no Relay server)

### Graph change notifications require a host Microsoft can call

Delivery channels: **HTTPS webhooks**, **Azure Event Hubs**, **Azure Event Grid**. ([Change notifications overview](https://learn.microsoft.com/en-us/graph/change-notifications-overview).)

Webhooks:

> You need to define a **publicly accessible HTTPS-secured endpoint** that receives the notifications. If your endpoint isn't publicly accessible, Microsoft Graph doesn't send notifications to your endpoint.

Subscription create POSTs a **validation token** to that URL; the endpoint must echo it. Notifications must get a 2xx within **3 seconds** or Graph retries (up to 4 hours) and will **drop** traffic to slow endpoints. ([Webhooks](https://learn.microsoft.com/en-us/graph/change-notifications-delivery-webhooks).)

Event Hubs / Event Grid avoid a public URL but still require **Azure** (event hub, Key Vault or RBAC, tenant). That is still a hosted service, not a local shell.

Outlook mail subscriptions:

- Resource: `/me/messages` or `/me/mailFolders('inbox')/messages`.
- Max **1,000** active subscriptions **per mailbox** (all apps).
- Max lifetime **10,080 minutes (~7 days)**; rich (resource-data) subscriptions **1,440 minutes (~1 day)**. Must renew.
- Average latency &lt; 1 minute, max 3 minutes for `message`.

([Change notifications overview](https://learn.microsoft.com/en-us/graph/change-notifications-overview).)

A desktop or phone process behind NAT **cannot** be that `notificationUrl`. A tunnel (ngrok, Cloudflare) would be a Relay-operated ingress — still a server.

**v1: do not subscribe.** Poll delta on a timer while Relay is in the foreground / has network. When the shell wakes, replay each folder’s `deltaLink`. Handle `410` with full folder resync. OS banners are local, after the poll sees new Inbox Messages.

IMAP **IDLE** *would* give near-real-time without a webhook host; Microsoft documents IDLE as a client option for Exchange Online IMAP. ([POP3 and IMAP4 in Exchange Online](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/pop3-and-imap4/pop3-and-imap4).) That is the one argument for a mix, and it is not enough given IMAP’s other gaps and disablement (below).

---

## 4. Quotas and limits

**Graph Outlook service**, per **app ID + mailbox** ([Throttling limits — Outlook](https://learn.microsoft.com/en-us/graph/throttling-limits)):

| Limit | Value |
| --- | --- |
| Requests | 10,000 per 10 minutes |
| Concurrent requests | **4** |
| Upload (PATCH/POST/PUT) | 150 MB per 5 minutes |

JSON batch: Graph forwards **up to four** unordered Outlook requests in parallel — the same concurrency cap. `dependsOn` serializes a batch. ([Throttling limits — Outlook batching](https://learn.microsoft.com/en-us/graph/throttling-limits).)

On 429: honor `Retry-After`; do not stampede. ([Throttling guidance](https://learn.microsoft.com/en-us/graph/throttling).)

Global Graph cap (all services): 130,000 requests per 10 seconds per app across tenants — irrelevant next to the per-mailbox 4-wide / 10k cap for a personal client.

**Exchange Online send** (independent of Graph vs SMTP) ([Exchange Online limits](https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits)):

- 10,000 recipients / 24 h per mailbox
- Recipient limit customizable up to 1,000 (Graph documents **500** on a single JSON message)
- 30 messages / minute
- Default message size 35 MB send

`sendMail` returns `202 Accepted`; delivery can still fail later under those limits. ([user: sendMail](https://learn.microsoft.com/en-us/graph/api/user-sendmail).)

List messages: `$top` max 1,000; large `$select` payloads can 504. ([List messages](https://learn.microsoft.com/en-us/graph/api/user-list-messages).)

Adapter rules of thumb: at most **four** in-flight Graph calls per Outlook Account; `$select` metadata on delta; fetch bodies/attachments on demand; backoff on 429; treat 410 on delta as resync.

---

## 5. IMAP/SMTP at Microsoft — still supported, for whom, which gaps

Microsoft still documents IMAP/POP/SMTP as **legacy protocols** with **OAuth (XOAUTH2)**. Support includes **Microsoft 365 and Outlook.com**. Scopes are **not** Graph `Mail.*`:

| Protocol | Delegated scope |
| --- | --- |
| IMAP | `https://outlook.office.com/IMAP.AccessAsUser.All` |
| POP | `https://outlook.office.com/POP.AccessAsUser.All` |
| SMTP AUTH | `https://outlook.office.com/SMTP.Send` |

SASL XOAUTH2; authorization code or device code; `offline_access` for refresh. App-only IMAP/SMTP is a different confidential-client path (`IMAP.AccessAsApp`, Exchange `New-ServicePrincipal`, `Add-MailboxPermission`) — not Relay. ([Authenticate IMAP/POP/SMTP using OAuth](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth).)

**Basic authentication is disabled in all Exchange Online tenants** and cannot be re-enabled. App passwords for basic-auth clients are gone with it. IMAP/SMTP **must** use modern auth. ([Deprecation of Basic authentication](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-basic-authentication-exchange-online).)

### Who can actually use IMAP/SMTP

**Microsoft 365**

- POP3/IMAP4 are **enabled by default** per mailbox — **unless security defaults are on**, in which case they are **automatically disabled**. ([POP3 and IMAP4 in Exchange Online](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/pop3-and-imap4/pop3-and-imap4).)
- Endpoints: IMAP `outlook.office365.com:993` SSL/TLS; SMTP `smtp.office365.com:587` STARTTLS.
- Microsoft’s product statement: IMAP/POP give **basic** email and offline access and **do not** offer rich mail, calendar, contacts, or the rest of Outlook. Send is **SMTP**, not IMAP. IDLE *may* give near-real-time if the client supports it.
- **SMTP AUTH** is a separate switch. Microsoft **highly recommends disabling it organization-wide** and enabling only mailboxes that still need it. Security defaults disable it. Tenants created after **January 2020** have SMTP AUTH **off** by default (enable per mailbox). Modern Outlook clients **do not** use SMTP AUTH. ([SMTP AUTH](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission); [device SMTP](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365).)

**Outlook.com (personal)**

- POP and IMAP are **disabled by default**; the person must enable them under Settings → Mail → Forwarding and IMAP.
- **Modern auth / OAuth2 is required.**
- IMAP/POP `outlook.office365.com`; SMTP `smtp-mail.outlook.com:587` STARTTLS.
- Microsoft documents IMAP connection errors when the same Account is configured as IMAP in **multiple** clients, plus extra breakage for some non-`@outlook.com` / `@hotmail.com` / `@live.com` aliases.

([POP, IMAP, and SMTP settings for Outlook.com](https://support.microsoft.com/en-us/office/pop-imap-and-smtp-settings-for-outlook-com-d088b986-291d-42b8-9564-9c414e2aa040).)

### Gaps vs Graph (why IMAP is the wrong Outlook adapter)

| Capability | Graph | Microsoft IMAP/SMTP |
| --- | --- | --- |
| outlook.com + Microsoft 365 with one API | Yes | Separate enablement; SMTP AUTH often off |
| Conversation / Thread id | `conversationId` | Reconstruct from headers |
| Archive folder vs archive mailbox | Well-known `archive` (not in-place archive) | Whatever IMAP special-use the server advertises |
| Categories / Focused Inbox | Yes | No |
| Incremental sync token | Delta per folder | UID/HIGHESTMODSEQ if the server supports CONDSTORE; not documented as Graph-class |
| Drafts as first-class | Draft APIs + `isDraft` | APPEND to Drafts; client-defined |
| Send → Sent Items | Default on `sendMail` / send draft | Client must IMAP APPEND; fails if SMTP AUTH is off |
| Attachments 3–150 MB | Upload session | IMAP literal / SMTP size; no Graph session |
| Push without Relay server | No (webhook = public HTTPS) | IMAP IDLE possible |
| Security defaults / admin policy | Graph still works | IMAP and SMTP AUTH often disabled |
| OAuth | `Mail.ReadWrite` `Mail.Send` | Extra `IMAP.AccessAsUser.All` + `SMTP.Send` |

IMAP remains the right **generic IMAP Provider** (non-Outlook hosts, and Microsoft mailboxes the person *chooses* to add as IMAP). It is not the Outlook Account adapter.

---

## 6. Sending: Graph vs SMTP

**Graph `POST /me/sendMail`** (JSON or MIME):

- Least privileged permission: **`Mail.Send`**, delegated, for **work/school and personal** Microsoft accounts.
- Saves to **Sent Items** unless `saveToSentItems: false`.
- Alternative: create draft, attach (including large upload session), then `send`.
- `202 Accepted` means accepted for processing, not delivered.

([user: sendMail](https://learn.microsoft.com/en-us/graph/api/user-sendmail); [permissions](https://learn.microsoft.com/en-us/graph/permissions-reference).)

**SMTP AUTH** (`smtp.office365.com` / `smtp-mail.outlook.com`, XOAUTH2, scope `SMTP.Send`):

- Microsoft’s own mail clients do not use it.
- Disabled by security defaults, disabled by default on post-2020 tenants, and Microsoft recommends leaving it off except for printers/legacy apps.
- Does not create a Graph `message` with a stable id / `conversationId` as part of the same API round-trip; the Sent copy is a separate IMAP/Graph concern.

**v1 send path for Outlook Accounts: Graph only.** Same token as sync. Drafts, reply/forward, attachments, and Sent Items stay one object model. SMTP is not a fallback inside the Outlook adapter; a mailbox with Graph `Mail.Send` consented does not need SMTP AUTH enabled.

---

## Adapter surface (what Outlook exposes to the core)

The Outlook adapter is a Graph client. The core should not see HTTP, folders-as-protocol, or delta tokens.

| Core need | Adapter maps to |
| --- | --- |
| Connect Account | Public-client auth code + PKCE; account type any org + MSA; scopes `Mail.ReadWrite` `Mail.Send` `offline_access`; tokens in OS keychain; surface admin-consent failure distinctly from user cancel. |
| Identity | Graph `/me` (UPN / mail). |
| Inbox | Messages in well-known `inbox` (not `/me/messages` all folders). |
| Thread | Group by `conversationId`; order with `conversationIndex` / `receivedDateTime`. |
| Sync local copy | Per-folder message delta + folder-hierarchy delta; persist `deltaLink`; `410` → full folder resync. Poll on an interval / on foreground. **No Graph subscription.** |
| Read / unread | `PATCH isRead`. |
| Archive | `move` → `archive`. |
| Trash | `move` → `deleteditems` (or delete API). |
| File to folder | `move` → folder id; list `mailFolders`. |
| Provider tags | `categories` (optional v1; folders are the primary Outlook filing model). |
| Drafts | Create/update in `drafts`; `send`; `isDraft`. |
| Send / reply / forward | Graph send / reply / replyAll / forward (or draft variants). Always this Account as From. |
| Attachments | Metadata on sync; bytes on demand; upload session if ≥ 3 MB; respect mailbox 35 MB default. |
| Search (online) | Graph `$search` / `$filter` on `/me/messages` when the network is up; local store when offline (store engine is a separate spec ticket). |
| Message stable id | `Prefer: IdType="ImmutableId"`; still treat send-draft as a new id. |
| Backoff | Max 4 concurrent Graph calls per Account; `Retry-After` on 429. |

**Out of the Outlook adapter:** IMAP IDLE, SMTP AUTH, Graph webhooks, in-place archive mailboxes, shared mailboxes, app-only credentials, EWS.

**Generic IMAP Provider** (other ticket) may still connect a Microsoft mailbox if the person pastes IMAP settings — that Account is not the Outlook Provider.

---

## Spec v1 implications (for the map)

1. **Outlook Provider = Microsoft Graph.** One Entra public-client app. No IMAP/SMTP mix for that Account type.
2. **Poll delta; never Graph webhooks in v1** (webhook = publicly reachable HTTPS service = Relay server).
3. **Thread = `conversationId`.** Inbox = well-known `inbox`. Archive = well-known `archive` folder (not Exchange Archive Mailbox).
4. **Send = Graph `Mail.Send`.** Do not depend on SMTP AUTH.
5. **Microsoft 365 connect** may require tenant admin consent and, for smooth user consent, **publisher verification**. Personal Microsoft accounts are the easier first cohort.
6. **IMAP/SMTP** stay the generic Provider; Microsoft still supports them with OAuth but they are optional, often disabled, and too thin for Relay’s Thread/Inbox/draft loop.

---

## Sources

All claims above follow these first-party pages:

- [Outlook mail API overview (Graph)](https://learn.microsoft.com/en-us/graph/outlook-mail-concept-overview)
- [Outlook mail REST API](https://learn.microsoft.com/en-us/graph/api/resources/mail-api-overview)
- [message resource](https://learn.microsoft.com/en-us/graph/api/resources/message)
- [mailFolder resource (well-known names)](https://learn.microsoft.com/en-us/graph/api/resources/mailfolder)
- [List messages](https://learn.microsoft.com/en-us/graph/api/user-list-messages)
- [message: move](https://learn.microsoft.com/en-us/graph/api/message-move)
- [user: sendMail](https://learn.microsoft.com/en-us/graph/api/user-sendmail)
- [Create, send, and process messages](https://learn.microsoft.com/en-us/graph/outlook-create-send-messages)
- [Delta query overview](https://learn.microsoft.com/en-us/graph/delta-query-overview)
- [Delta query for messages](https://learn.microsoft.com/en-us/graph/delta-query-messages)
- [Change notifications overview](https://learn.microsoft.com/en-us/graph/change-notifications-overview)
- [Change notifications via webhooks](https://learn.microsoft.com/en-us/graph/change-notifications-delivery-webhooks)
- [Change notifications via Event Hubs](https://learn.microsoft.com/en-us/graph/change-notifications-delivery-event-hubs)
- [Large attachments](https://learn.microsoft.com/en-us/graph/outlook-large-attachments)
- [attachment: createUploadSession](https://learn.microsoft.com/en-us/graph/api/attachment-createuploadsession)
- [Graph permissions reference](https://learn.microsoft.com/en-us/graph/permissions-reference)
- [Graph throttling](https://learn.microsoft.com/en-us/graph/throttling)
- [Graph throttling limits (Outlook)](https://learn.microsoft.com/en-us/graph/throttling-limits)
- [Public vs confidential clients](https://learn.microsoft.com/en-us/entra/identity-platform/msal-client-applications)
- [OAuth 2.0 authorization code flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow)
- [Register an application](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app)
- [Configure desktop apps](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-desktop-app-registration)
- [Publisher verification](https://learn.microsoft.com/en-us/entra/identity-platform/publisher-verification-overview)
- [Risk-based step-up consent](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-risk-based-step-up-consent)
- [Configure user consent](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-user-consent)
- [Authenticate IMAP, POP, SMTP with OAuth](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth)
- [POP3 and IMAP4 in Exchange Online](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/pop3-and-imap4/pop3-and-imap4)
- [SMTP AUTH (authenticated client submission)](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission)
- [Deprecation of Basic authentication](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-basic-authentication-exchange-online)
- [Exchange Online limits](https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits)
- [Outlook.com POP/IMAP/SMTP settings](https://support.microsoft.com/en-us/office/pop-imap-and-smtp-settings-for-outlook-com-d088b986-291d-42b8-9564-9c414e2aa040)
- [SMTP from devices / apps](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365)

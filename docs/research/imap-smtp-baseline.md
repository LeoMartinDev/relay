# IMAP/SMTP baseline for a generic Relay Account (v1)

**Ticket:** [Socle IMAP/SMTP sur lequel Relay peut compter](https://github.com/LeoMartinDev/relay/issues/5)
**Map:** [Spec v1 de Relay](https://github.com/LeoMartinDev/relay/issues/1)
**Question:** What can a generic IMAP/SMTP Account actually offer Relay in v1, portably?

This note is the contract for a **generic IMAP/SMTP adapter**. First-class Gmail and Outlook Accounts have their own tickets; this document only states what IMAP/SMTP itself can guarantee. It does not choose Gmail API vs Gmail IMAP, nor Microsoft Graph vs Outlook IMAP.

Domain terms follow `CONTEXT.md`: Relay, Account, Provider, Message, Thread, Inbox. The Provider remains canonical ([ADR 0001](../adr/0001-provider-is-canonical.md)).

---

## 1. What “portable” means here

**Portable** means a client can implement it against IMAP4rev1 ([RFC 3501](https://www.rfc-editor.org/rfc/rfc3501)) plus SMTP Message Submission ([RFC 6409](https://www.rfc-editor.org/rfc/rfc6409)), and it will work on a typical personal mailbox: Dovecot, Cyrus, Fastmail-class hosts, and the IMAP/SMTP endpoints of Gmail and Outlook *when those endpoints are used as generic IMAP*.

**Opportunistic** means: use the extension when `CAPABILITY` (IMAP) or `EHLO` (SMTP) advertises it; never require it for the Account to be usable.

**Not portable** means: a Gmail- or Outlook-shaped behaviour (or a rare extension) that a generic adapter must not assume.

IMAP4rev2 ([RFC 9051](https://www.rfc-editor.org/rfc/rfc9051)) folds several popular extensions into the base protocol (IDLE, UIDPLUS, MOVE, ENABLE, SASL-IR, LIST-EXTENDED, SPECIAL-USE attributes, NAMESPACE, UNSELECT). Most hosts still speak IMAP4rev1 plus a capability list. Relay should speak IMAP4rev1 and treat rev2 as a superset.

Reference server reality (what a well-run host *can* offer, not a v1 requirement):

- [Dovecot RFC support](https://doc.dovecot.org/latest/core/summaries/rfc.html): IDLE, CONDSTORE/QRESYNC, NOTIFY, SPECIAL-USE, THREAD, MOVE, UIDPLUS, QUOTA, OAUTHBEARER, Google XOAUTH2, SMTP submission.
- [Cyrus IMAP RFC support](https://www.cyrusimap.org/3.10/imap/rfc-support.html): the same family, plus OBJECTID ([RFC 8474](https://www.rfc-editor.org/rfc/rfc8474)). Cyrus LIST returns SPECIAL-USE flags unless `specialusealways` is off.

---

## 2. Authentication

### 2.1 Password (common, portable)

Two on-the-wire ways to send a username and password, both of which **must** run inside TLS:

| Mechanism | Spec | Notes |
|---|---|---|
| `AUTHENTICATE PLAIN` | [RFC 4616](https://www.rfc-editor.org/rfc/rfc4616), IMAP [RFC 3501](https://www.rfc-editor.org/rfc/rfc3501) §6.2.2, SMTP [RFC 4954](https://www.rfc-editor.org/rfc/rfc4954) | SASL PLAIN: `authzid NUL authcid NUL password`. Intended only with a confidentiality layer (TLS). |
| `LOGIN` (IMAP) | [RFC 3501](https://www.rfc-editor.org/rfc/rfc3501) §6.2.3 | Traditional user/password. The RFC says it **SHOULD NOT** be used except as a last resort, and **MUST NOT** be sent if the server advertises `LOGINDISABLED` ([RFC 2595](https://www.rfc-editor.org/rfc/rfc2595) §3.2). |

SASL `LOGIN` (a separate, poorly specified mechanism) is widely deployed on SMTP; prefer PLAIN when both are advertised.

Cleartext IMAP/SMTP is deprecated. [RFC 8314](https://www.rfc-editor.org/rfc/rfc8314) recommends Implicit TLS: IMAP port **993**, SMTP submission port **465** (`submissions`). STARTTLS on IMAP 143 ([RFC 2595](https://www.rfc-editor.org/rfc/rfc2595)) and SMTP submission **587** ([RFC 6409](https://www.rfc-editor.org/rfc/rfc6409), [RFC 8314](https://www.rfc-editor.org/rfc/rfc8314) §3.3) remains the common transition path. The adapter must refuse to authenticate before TLS is up.

`SASL-IR` ([RFC 4959](https://www.rfc-editor.org/rfc/rfc4959)) lets the client send the initial SASL response on the `AUTHENTICATE` line. Gmail’s XOAUTH2 examples depend on it. Use it when advertised; otherwise do the extra round trip.

### 2.2 App password (common, not a protocol)

An **app password** is not an IMAP or SMTP mechanism. It is a Provider-issued secret that the client sends *as* a password through PLAIN/LOGIN.

Google documents this as an optional fallback when 2-Step Verification is on, and says app passwords are **not recommended** if “Sign in with Google” is available ([Gmail IMAP client help](https://support.google.com/mail/answer/7126229)). Outlook.com documents an app password when the Microsoft-account password is not accepted, while also requiring Modern Auth / OAuth2 on the IMAP/SMTP settings page ([Outlook.com POP/IMAP/SMTP settings](https://support.microsoft.com/en-us/office/pop-imap-and-smtp-settings-for-outlook-com-d088b986-291d-42b8-9564-9c414e2aa040)).

For a generic adapter this is just **password auth**. Relay stores it in the OS keychain like any other secret.

### 2.3 OAuth2: XOAUTH2 (common on two big Providers) vs OAUTHBEARER (IETF, less deployed)

| Mechanism | Spec | Where it actually shows up |
|---|---|---|
| **XOAUTH2** | Google: [OAuth 2.0 Mechanism](https://developers.google.com/workspace/gmail/imap/xoauth2-protocol). Microsoft: [Authenticate IMAP/POP/SMTP with OAuth](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth) | Gmail IMAP/SMTP advertise `AUTH=XOAUTH2`. Exchange Online / Outlook.com IMAP advertise `AUTH=XOAUTH2`. Same SASL initial response: `base64("user=" user "^Aauth=Bearer " token "^A^A")`. |
| **OAUTHBEARER** | [RFC 7628](https://www.rfc-editor.org/rfc/rfc7628) | The IETF SASL mechanism for OAuth 2.0 bearer tokens. Dovecot lists RFC 7628 **and** Google XOAUTH2 as implemented. Not what Gmail’s or Microsoft’s IMAP docs tell clients to send. |

XOAUTH2 is **not** an RFC. Token issuance is **not** portable: Gmail scope `https://mail.google.com/` vs Microsoft `https://outlook.office.com/IMAP.AccessAsUser.All` and `https://outlook.office.com/SMTP.Send`, plus different OAuth clients, refresh, and consent. A generic IMAP Account cannot “just do OAuth2” without a Provider-specific token source.

**v1 implication:** the generic adapter’s *required* auth is password (including app password) over TLS. XOAUTH2/OAUTHBEARER are optional strategies, wired to a named token source. They are the expected path when the same IMAP endpoint is Gmail or Outlook *and* the Provider has disabled passwords — they are not a property of IMAP.

### 2.4 Exotic (out of the generic v1 contract)

- **GSSAPI / Kerberos**, **NTLM**: Exchange documents NTLM as an IMAP extension in [MS-OXIMAP4](https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oximap4/b0f9d5f1-ac42-4b27-a874-0c3bf9e3b9b5). Enterprise, not a personal-client default.
- **DIGEST-MD5**, **CRAM-MD5**: still listed by Dovecot; declining on the public Internet; CRAM does not protect the password equivalently to TLS+PLAIN.
- **SCRAM-SHA-256** ([RFC 7677](https://www.rfc-editor.org/rfc/rfc7677)): Dovecot implements it; not advertised by Gmail or Outlook IMAP.
- **ANONYMOUS**: irrelevant to a personal Account.

---

## 3. Synchronization

Relay keeps a local working copy; the Provider is the authority ([RFC 4549](https://www.rfc-editor.org/rfc/rfc4549) + ADR 0001). Sequence numbers are useless across sessions. The disconnected-client rule is: **always UID**.

### 3.1 Identity that actually persists: UID + UIDVALIDITY

[RFC 3501](https://www.rfc-editor.org/rfc/rfc3501) §2.3.1.1:

- A UID is a 32-bit value, strictly ascending in a mailbox, not necessarily contiguous.
- Combined with **UIDVALIDITY**, it “MUST NOT refer to any other message in the mailbox or any subsequent mailbox with the same name forever.”
- The tuple **(mailbox name, UIDVALIDITY, UID)** names one immutable RFC 5322 / MIME body. Flags can change; body, size, and BODYSTRUCTURE must not.
- **UIDNEXT** is a hint that new mail may have arrived; it is not a promise that a message with that UID exists.

If UIDVALIDITY increases, every cached UID for that mailbox is junk and must be refetched ([RFC 4549](https://www.rfc-editor.org/rfc/rfc4549) §4.1). That is the generic adapter’s invalidation rule.

`UIDPLUS` ([RFC 4315](https://www.rfc-editor.org/rfc/rfc4315)) is the usual optimization: `APPENDUID` / `COPYUID` return the new UIDs, and `UID EXPUNGE` deletes only the UIDs the client named (so a reconnect does not expunge someone else’s `\Deleted`). Dovecot, Cyrus, and Exchange IMAP (via [MS-OXIMAP4](https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oximap4/b0f9d5f1-ac42-4b27-a874-0c3bf9e3b9b5)) implement UIDPLUS. Gmail’s published capability example does not list it; the adapter must work without `APPENDUID` (SELECT the destination and SEARCH/FETCH).

`MOVE` ([RFC 6851](https://www.rfc-editor.org/rfc/rfc6851)) is COPY + store `\Deleted` + UID EXPUNGE as one command. IMAP4rev2 includes it. Fall back to the three-step dance when `MOVE` is absent, preferring `UID EXPUNGE` over `EXPUNGE` so other clients’ `\Deleted` flags are not collateral.

### 3.2 Poll (always works)

[RFC 3501](https://www.rfc-editor.org/rfc/rfc3501) `NOOP` (and `CHECK`) is the portable way to harvest unsolicited `EXISTS` / `EXPUNGE` / `FETCH FLAGS` on the selected mailbox. `STATUS` (UIDNEXT, UNSEEN, MESSAGES) polls a mailbox that is not selected.

This is the **mandatory** sync path. It is enough for v1 correctness. It is not enough for a snappy Inbox.

### 3.3 IDLE (common, opportunistic)

[RFC 2177](https://www.rfc-editor.org/rfc/rfc2177) (folded into IMAP4rev2 §6.3.13): the client says it is ready for unsolicited updates on the **selected** mailbox. The server may send `EXISTS`, `EXPUNGE`, and (in rev2) `FETCH`. The client must send `DONE` and re-IDLE at least every **29 minutes** so idle timeouts do not drop the session.

If `IDLE` is not advertised, the client **MUST** poll ([RFC 2177](https://www.rfc-editor.org/rfc/rfc2177)).

Limits that are part of the protocol, not bugs:

- One selected mailbox per connection. Watching Inbox *and* syncing Sent needs two connections ([RFC 5465](https://www.rfc-editor.org/rfc/rfc5465) states this as the reason NOTIFY exists).
- IDLE is not a push service for every folder.

Dovecot and Cyrus implement IDLE. Gmail’s documented `CAPABILITY` includes `IDLE` ([Gmail IMAP extensions](https://developers.google.com/workspace/gmail/imap/imap-extensions)). Exchange Online’s OAuth IMAP examples assume a modern IMAP stack that commonly advertises `IDLE`; Outlook.com has historically been weaker — treat IDLE as **if advertised**.

### 3.4 NOTIFY (uncommon, not a v1 contract)

[RFC 5465](https://www.rfc-editor.org/rfc/rfc5465) lets a client subscribe to MessageNew / MessageExpunge / FlagChange / MailboxName across **named mailboxes or whole personal namespace**, including while another mailbox is selected. Dovecot and Cyrus implement it. Gmail’s documented capability list does not include `NOTIFY`. [MS-OXIMAP4](https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oximap4/b0f9d5f1-ac42-4b27-a874-0c3bf9e3b9b5) does not specify it.

**Do not require NOTIFY.** A second IMAP connection IDLEing INBOX is the portable “new mail” design.

### 3.5 CONDSTORE / QRESYNC (useful, not guaranteed)

[RFC 7162](https://www.rfc-editor.org/rfc/rfc7162) (obsoletes 4551/5162):

- **CONDSTORE:** per-message `MODSEQ`, `HIGHESTMODSEQ` on SELECT, `FETCH` changed-since, guarded `STORE`. Efficient flag resync.
- **QRESYNC:** SELECT-time resync of flags *and* expunges (`VANISHED`), after `ENABLE QRESYNC`. Requires extra server state.

IMAP4rev2 **recommends** both but did **not** fold them into the base protocol ([RFC 9051](https://www.rfc-editor.org/rfc/rfc9051) Appendix F): they raise the implementation bar.

Dovecot and Cyrus implement RFC 7162. Gmail’s official capability transcript does not list `CONDSTORE` or `QRESYNC`. Microsoft’s IMAP4 extensions spec covers NTLM, delegate access, and UIDPLUS — not CONDSTORE/QRESYNC.

**v1:** cache `(UIDVALIDITY, UIDNEXT)` and refetch flags with `UID FETCH 1:* FLAGS` (or UID ranges) when IDLE/NOOP says the mailbox moved. If `CONDSTORE` is advertised, use `CHANGEDSINCE` as an optimization. Never require QRESYNC.

---

## 4. Folders and SPECIAL-USE

### 4.1 The only mailbox the base spec guarantees: INBOX

[RFC 3501](https://www.rfc-editor.org/rfc/rfc3501) §5.1: the name `INBOX` is reserved, case-insensitive, and is the primary mailbox for this user on this server. That is Relay’s per-Account contribution to the unified Inbox.

There is **no** `\Inbox` SPECIAL-USE attribute in [RFC 6154](https://www.rfc-editor.org/rfc/rfc6154). Inbox is a reserved name, not a LIST flag.

### 4.2 SPECIAL-USE (common on good servers, optional on the wire)

[RFC 6154](https://www.rfc-editor.org/rfc/rfc6154) adds LIST attributes (all optional, any subset):

| Attribute | Meaning for Relay |
|---|---|
| `\Sent` | Where copies of sent Messages go (or where the server already put them). |
| `\Drafts` | In-progress composition. May be a real mailbox or a view of `\Draft` flags. |
| `\Trash` | Deleted Messages for clients that do **not** use the IMAP `\Deleted`+EXPUNGE model. |
| `\Junk` | Spam. Server or client may file here. |
| `\Archive` | “Out of the Inbox, still accessible.” Server-defined. |
| `\All` | Virtual “every Message.” Almost certainly virtual; Gmail’s All Mail. |
| `\Flagged` | Virtual view of `\Flagged`. Gmail Starred. |

RFC 6154: a mailbox may have several attributes; a store may have several mailboxes with the same attribute; **most** stores have at most one of each. Clients should still tolerate duplicates (Cyrus even documents two `\Sent` names — `Sent` and `Sent Messages` — in common autocreate recipes).

The `SPECIAL-USE` **capability** is only required for the *extended* LIST selection/return options. Servers may emit the attributes on ordinary `LIST` with no capability. Gmail does exactly that and says it is not something the client `ENABLE`s ([Gmail IMAP extensions](https://developers.google.com/workspace/gmail/imap/imap-extensions)).

Gmail also emits `\Important` (later standardized as [RFC 8457](https://www.rfc-editor.org/rfc/rfc8457)). That is Priority Inbox, not a generic role.

IMAP4rev2 folds the RFC 6154 attribute list into base LIST.

### 4.3 When SPECIAL-USE is missing

Localized folder names (`Éléments envoyés`, `Gesendet`, `Deleted Items`) are **not** a protocol contract. The adapter may offer a one-time mapping UI (Sent / Drafts / Junk / Trash / Archive). Heuristics on English names are a convenience, not a guarantee.

`NAMESPACE` ([RFC 2342](https://www.rfc-editor.org/rfc/rfc2342), in IMAP4rev2) is how the client learns the personal hierarchy delimiter and prefix. Use it when advertised so `INBOX/Sent` vs `Sent` is not guessed.

---

## 5. Threads

Relay v1 presents mail as Threads. IMAP does **not** give a portable Thread id.

### 5.1 Portable: reconstruct from RFC 5322 headers

[RFC 5322](https://www.rfc-editor.org/rfc/rfc5322) §3.6.4:

- `Message-ID` SHOULD be present and unique.
- A reply SHOULD set `In-Reply-To` to the parent’s Message-ID(s).
- `References` is the thread chain: parent’s `References` (or single `In-Reply-To`) plus parent’s `Message-ID`.

Fetch those fields with `BODY.PEEK[HEADER.FIELDS (MESSAGE-ID IN-REPLY-TO REFERENCES SUBJECT)]` so `\Seen` is not flipped. Build Threads **in Relay** from that graph. Missing or duplicate Message-IDs happen; the client must tolerate them.

The **REFERENCES** algorithm in [RFC 5256](https://www.rfc-editor.org/rfc/rfc5256) (derived from Netscape Mail/News) is the standard way to do that clustering, including “base subject” fallback. A disconnected client that also implements RFC 5256’s base-subject rules stays consistent with a THREAD-capable server.

### 5.2 Server THREAD (not portable as a requirement)

[RFC 5256](https://www.rfc-editor.org/rfc/rfc5256) `THREAD=REFERENCES` and `THREAD=ORDEREDSUBJECT` return a tree of sequence numbers/UIDs. Dovecot and Cyrus implement this. Gmail’s documented capabilities do not. [MS-OXIMAP4](https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oximap4/b0f9d5f1-ac42-4b27-a874-0c3bf9e3b9b5) does not.

Even when present, THREAD is computed **inside one mailbox**. A Gmail-style conversation that spans labels/folders will not match a per-mailbox THREAD.

### 5.3 Provider thread ids (not generic IMAP)

- Gmail `X-GM-THRID` ([Gmail IMAP extensions](https://developers.google.com/workspace/gmail/imap/imap-extensions)): 64-bit id aligned with the Gmail UI / API. Requires `X-GM-EXT-1`. **Not** RFC 5256.
- IMAP `THREADID` / `EMAILID` / `MAILBOXID` ([RFC 8474](https://www.rfc-editor.org/rfc/rfc8474)): Cyrus implements OBJECTID; IMAP4rev2 only *recommends* it. Gmail and Outlook IMAP do not document it.

**v1 generic adapter:** Thread = client-side RFC 5322 (+ RFC 5256 REFERENCES algorithm). Do not wait for the server to name the Thread.

---

## 6. Flags vs keywords

[RFC 3501](https://www.rfc-editor.org/rfc/rfc3501) §2.3.2:

| Token | Kind | Portable meaning |
|---|---|---|
| `\Seen` | system | Read. STORE/FETCH. BODY fetch (not PEEK) sets it. |
| `\Flagged` | system | Star / urgent. |
| `\Deleted` | system | Marked for later EXPUNGE. Not the same as “in Trash.” |
| `\Answered` | system | Replied. |
| `\Draft` | system | Unfinished composition. |
| `\Recent` | system, session | First session to see the message. **Cannot** be STOREd. Removed in IMAP4rev2. **Do not** use as unread. |
| `foo` (no `\`) | **keyword** | Server-defined. Client may create new ones only if SELECT returns `\*` in `PERMANENTFLAGS`. |

`PERMANENTFLAGS` tells the client which flags survive the session. A STORE of a flag not in that list is ignored or session-only ([RFC 3501](https://www.rfc-editor.org/rfc/rfc3501) §7.1).

IANA also registers keywords such as `$Junk` / `$NotJunk` / `$MDNSent` / `$Important` ([RFC 8457](https://www.rfc-editor.org/rfc/rfc8457)). Those are conventions, not a guarantee that Outlook.com or a random ISP will persist them.

**v1:** implement `\Seen`, `\Flagged`, `\Deleted` (plus `\Draft` / `\Answered` when composing/replying). Treat keywords as best-effort. Do **not** encode Relay-only state (snooze, local tags) as keywords — they will not round-trip on every Provider, and ADR 0001 forbids local-only state as the bus between shells.

Trash UX: either MOVE to the `\Trash` mailbox (RFC 6154’s model) or `\Deleted`+EXPUNGE (classic IMAP). Both exist; the special-use mailbox is the one users understand. UID EXPUNGE ([RFC 4315](https://www.rfc-editor.org/rfc/rfc4315)) is the safe expunge.

---

## 7. MIME, attachments, size

Messages are [RFC 5322](https://www.rfc-editor.org/rfc/rfc5322) with [MIME](https://www.rfc-editor.org/rfc/rfc2045) ([RFC 2045](https://www.rfc-editor.org/rfc/rfc2045)–[2049](https://www.rfc-editor.org/rfc/rfc2049)). IMAP does not have an “attachment” object. An attachment is a body part, usually `Content-Disposition: attachment` ([RFC 2183](https://www.rfc-editor.org/rfc/rfc2183)) or a non-text part with a filename.

Portable fetch set ([RFC 3501](https://www.rfc-editor.org/rfc/rfc3501) §6.4.5):

- `UID`, `FLAGS`, `INTERNALDATE`, `RFC822.SIZE` — metadata and octet size of the whole message.
- `BODYSTRUCTURE` — server-parsed MIME tree (preferred over client-parsing `BODY[]` for layout).
- `ENVELOPE` — parsed RFC 5322 envelope (Date, Subject, From, To, …).
- `BODY.PEEK[HEADER.FIELDS (…)]` — threading headers without setting `\Seen`.
- `BODY.PEEK[<section>]` — one part.
- `BODY.PEEK[]<offset.length>` — partial fetch for large parts.

`RFC822.SIZE` is the only portable per-message size. There is **no** portable “max attachment size” in IMAP. Limits the adapter *can* discover:

- SMTP `SIZE` ([RFC 1870](https://www.rfc-editor.org/rfc/rfc1870)): EHLO advertises the MSA’s fixed maximum; `MAIL FROM … SIZE=` lets the server reject before DATA.
- IMAP `QUOTA` ([RFC 2087](https://www.rfc-editor.org/rfc/rfc2087), updated by [RFC 9208](https://www.rfc-editor.org/rfc/rfc9208)): Gmail advertises `QUOTA`; Dovecot/Cyrus implement it.
- `APPENDLIMIT` ([RFC 7889](https://www.rfc-editor.org/rfc/rfc7889)): Dovecot implements it; not universal.

Provider *policy* caps (Gmail ~25 MiB, Outlook.com similar) are not IMAP. The map already lists offline attachment policy as unspecified; the adapter should expose `RFC822.SIZE`, BODYSTRUCTURE part sizes, and any advertised SMTP SIZE / APPENDLIMIT, and let the spec decide what to download.

`BINARY` ([RFC 3516](https://www.rfc-editor.org/rfc/rfc3516)) avoids quoted-printable/base64 expansion; IMAP4rev2 includes the FETCH side. Fall back to `BODY.PEEK[section]` and decode MIME in the client.

---

## 8. SMTP: sending

Relay sends as one Account. The portable path is **Message Submission**, not inbound SMTP on port 25.

| Port | Role | Spec |
|---|---|---|
| **587** | Submission with STARTTLS | [RFC 6409](https://www.rfc-editor.org/rfc/rfc6409): MSA, “normally over port 587”, authenticated submission. [RFC 3207](https://www.rfc-editor.org/rfc/rfc3207) STARTTLS. |
| **465** | `submissions` Implicit TLS | [RFC 8314](https://www.rfc-editor.org/rfc/rfc8314) §3.3; preferred long-term. 587+STARTTLS remains widely deployed. |
| 25 | MTA-to-MTA relay | Not what an MUA should use. RFC 8314 asks MSPs to deprecate cleartext 25 for submission. |

[RFC 6409](https://www.rfc-editor.org/rfc/rfc6409) expects the MSA to authenticate the submitter ([RFC 4954](https://www.rfc-editor.org/rfc/rfc4954) `AUTH`). Same split as IMAP: PLAIN after TLS is portable; XOAUTH2 is what Gmail and Outlook.com submission speak when OAuth is required.

After `250 OK`, the Message is the Provider’s. Saving a copy is a **separate IMAP APPEND** to `\Sent` (with `\Seen`), except where the Provider already files sent mail (Gmail’s documented IMAP advice: do not also save a sent copy; SMTP to Gmail already copies to Sent — [IMAP client settings](https://support.google.com/mail/answer/78892)).

Opportunistic SMTP extensions: `PIPELINING`, `8BITMIME`, `ENHANCEDSTATUSCODES`. Do not require `SMTPUTF8`, `CHUNKING`/`BDAT`, or `BINARYMIME`.

Compose as RFC 5322 + MIME, set `Message-ID`, and on reply set `In-Reply-To` / `References` ([RFC 5322](https://www.rfc-editor.org/rfc/rfc5322) §3.6.4) so Threads stay reconstructible on every Account type.

---

## 9. What will not be portable

These are real user features on some Providers. A generic IMAP adapter must not pretend they exist.

| Feature | Why it is not generic IMAP |
|---|---|
| **Gmail labels** | Gmail “treats labels as folders.” `X-GM-LABELS` FETCH/STORE and `X-GM-RAW` search require `X-GM-EXT-1` ([Gmail IMAP extensions](https://developers.google.com/workspace/gmail/imap/imap-extensions)). RFC 3501 COPY is a **new** message in the destination mailbox; Gmail COPY is “add a label” and the same logical mail appears under several folder names with **different UIDs**. `X-GM-MSGID` exists specifically to identify a message *across folders*. |
| **Gmail All Mail / Starred / Important** | LIST attributes `\All`, `\Flagged`, plus Gmail `\Important`. `\All` is defined as a virtual mailbox in RFC 6154; many non-Gmail servers never offer it. |
| **Gmail thread id** | `X-GM-THRID` ≠ RFC 5256 THREAD ≠ RFC 5322 References. |
| **Gmail folder size limits / 15 connections** | Product policy, [documented by Google](https://support.google.com/mail/answer/7126229). Not IMAP. |
| **Outlook / Exchange categories** | MAPI/Graph. Not IMAP keywords. [MS-OXIMAP4](https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oximap4/b0f9d5f1-ac42-4b27-a874-0c3bf9e3b9b5) does not define a category mapping. |
| **Outlook conversations** | Graph/MAPI conversation index. Not `THREAD=` and not a FETCH item on Outlook IMAP. |
| **OAuth client, scopes, refresh** | Per-Provider identity platform. Same XOAUTH2 *encoding*, different token. |
| **NOTIFY, QRESYNC as requirements** | Implemented by Dovecot/Cyrus; absent from Gmail’s and Microsoft’s IMAP extension specs. |
| **Custom keywords as Relay state** | Only if `\*` ∈ PERMANENTFLAGS. Exchange/Outlook.com IMAP is not specified to honour arbitrary keywords. |
| **`\Recent` as unread** | Session flag; gone in IMAP4rev2. Unread = `NOT \Seen`. |
| **Shared mailboxes / ACL** | [RFC 4314](https://www.rfc-editor.org/rfc/rfc4314). Out of v1 personal scope. Microsoft documents delegate IMAP in MS-OXIMAP4 — first-class Outlook, not generic. |
| **Sieve, server-side filters** | Cyrus/Dovecot feature; not IMAP. |
| **OBJECTID / EMAILID** | RFC 8474; recommended by IMAP4rev2; Cyrus yes; Gmail/Outlook IMAP no. |
| **iCloud / Proton native APIs** | Out of the map. Generic IMAP may still be how some of those Accounts connect, with whatever subset the host speaks. |

---

## 10. Portable v1 adapter contract

This is the minimum a generic IMAP/SMTP Account type must implement for the spec. Everything else is an optional fast path.

### Transport

1. IMAP: Implicit TLS **993** ([RFC 8314](https://www.rfc-editor.org/rfc/rfc8314)). Fallback: 143 + STARTTLS when advertised ([RFC 2595](https://www.rfc-editor.org/rfc/rfc2595)). Never authenticate in the clear.
2. SMTP: submission **587** + STARTTLS ([RFC 6409](https://www.rfc-editor.org/rfc/rfc6409)) and/or **465** Implicit TLS ([RFC 8314](https://www.rfc-editor.org/rfc/rfc8314)). Not port 25.
3. Validate TLS certificates. After STARTTLS, re-CAPABILITY / re-EHLO.

### Auth (required)

4. Discover `AUTH=` / `LOGINDISABLED` / `STARTTLS`.
5. **Required:** username + secret over TLS via `AUTHENTICATE PLAIN` ([RFC 4616](https://www.rfc-editor.org/rfc/rfc4616)), else IMAP `LOGIN` if not disabled ([RFC 3501](https://www.rfc-editor.org/rfc/rfc3501) §6.2.3). The secret may be an app password.
6. **Optional plugin:** SASL XOAUTH2 or OAUTHBEARER when advertised **and** Relay has a Provider-specific access token. Not part of “generic IMAP works.”
7. Store secrets in the OS keychain (map constraint). Prefer `SASL-IR` when advertised.

### Mailbox discovery

8. `CAPABILITY`, then `NAMESPACE` if advertised, then `LIST`.
9. Treat `INBOX` as the Account’s inbox ([RFC 3501](https://www.rfc-editor.org/rfc/rfc3501) §5.1).
10. If LIST returns RFC 6154 attributes, map `\Sent` `\Drafts` `\Trash` `\Junk` `\Archive` to those roles. Ignore `\All` / `\Flagged` as required folders (they are views). If attributes are missing, require a user mapping for Sent/Drafts/Trash (Junk/Archive optional).
11. Do not invent Gmail `[Gmail]/…` paths except when those attributes appear.

### Sync (required)

12. Identify a Message as `(mailbox, UIDVALIDITY, UID)` ([RFC 3501](https://www.rfc-editor.org/rfc/rfc3501) §2.3.1.1). On UIDVALIDITY change, drop that mailbox’s UID cache ([RFC 4549](https://www.rfc-editor.org/rfc/rfc4549)).
13. Initial sync: `SELECT` / `UID FETCH` of `FLAGS RFC822.SIZE ENVELOPE BODYSTRUCTURE` plus threading headers via `BODY.PEEK[HEADER.FIELDS (MESSAGE-ID IN-REPLY-TO REFERENCES)]`. Bodies and large parts on demand (or per a later spec policy).
14. Incremental: compare `UIDNEXT` / `EXISTS`; `UID FETCH` new UIDs; notice expunges via `UID SEARCH ALL` (or vanished set). Poll with `NOOP`/`STATUS` at least.
15. If `IDLE` is advertised, IDLE the selected Inbox connection and re-issue at ≤29 minutes ([RFC 2177](https://www.rfc-editor.org/rfc/rfc2177)). Otherwise poll. Do not require NOTIFY, CONDSTORE, or QRESYNC.
16. One selected mailbox per connection. Extra connections are allowed; do not assume a high connection budget (Gmail documents a cap of 15).

### Flags and mutations

17. STORE `\Seen` `\Flagged` `\Deleted` (and `\Answered` / `\Draft` as needed). Honour `PERMANENTFLAGS`.
18. Archive: MOVE/COPY out of INBOX to `\Archive` if present; else a mapped folder; else “not offered” for this Account.
19. Trash: MOVE to `\Trash` if present; else `\Deleted` + `UID EXPUNGE` if `UIDPLUS`, else a careful EXPUNGE.
20. Copy/move: `UID MOVE` if advertised ([RFC 6851](https://www.rfc-editor.org/rfc/rfc6851)); else UID COPY + `\Deleted` + UID EXPUNGE. Do not assume COPY is “add a label.”
21. Append drafts/sent with IMAP `APPEND` ([RFC 3501](https://www.rfc-editor.org/rfc/rfc3501) §6.3.11). Use `APPENDUID` when offered ([RFC 4315](https://www.rfc-editor.org/rfc/rfc4315)).

### Threads, search, MIME

22. Build Threads in Relay from Message-ID / In-Reply-To / References ([RFC 5322](https://www.rfc-editor.org/rfc/rfc5322) §3.6.4), using the RFC 5256 REFERENCES algorithm. Server `THREAD=` and `X-GM-THRID` are optimizations for specific Providers, not this adapter.
23. IMAP `SEARCH` is optional for local-first v1 (Relay searches the copy). If used, stick to RFC 3501 criteria; not `X-GM-RAW`.
24. Attachments = MIME parts from `BODYSTRUCTURE`. Fetch with `BODY.PEEK[section]`. Partial fetch for large parts. Surface `RFC822.SIZE` and SMTP `SIZE` / `APPENDLIMIT` when advertised.

### SMTP

25. `EHLO`, STARTTLS or implicit TLS, `AUTH`, `MAIL FROM` / `RCPT TO` / `DATA`. Declare `SIZE=` when the server advertised SIZE ([RFC 1870](https://www.rfc-editor.org/rfc/rfc1870)).
26. From is the Account. Do not require the MSA to file `\Sent`; APPEND a copy unless the user/Provider is known to auto-save (Gmail IMAP settings doc).

### Explicitly out of this adapter

27. Labels, categories, Provider thread ids, `$`-keywords as product features, NOTIFY-only push, QRESYNC-only sync, shared mailboxes, server-side Sieve, and any Gmail `X-GM-*` or Microsoft Graph field.

---

## 11. Known gaps: Gmail via IMAP

Sources: [IMAP extensions](https://developers.google.com/workspace/gmail/imap/imap-extensions), [XOAUTH2](https://developers.google.com/workspace/gmail/imap/xoauth2-protocol), [Add Gmail to another client](https://support.google.com/mail/answer/7126229), [IMAP client settings](https://support.google.com/mail/answer/78892).

| Topic | Gmail-via-IMAP behaviour | Generic contract |
|---|---|---|
| Auth | Password login to IMAP is being pushed out; “Sign in with Google” / XOAUTH2 with scope `https://mail.google.com/`. App passwords exist but are discouraged. IMAP cannot be disabled as of Jan 2025 (always on). | Generic Account still uses password; Gmail-as-IMAP in the wild often **needs** XOAUTH2. |
| Identity | `X-GM-MSGID` is stable across folders. UID is per label-folder. | Relay’s portable key is (mailbox, UIDVALIDITY, UID) — **duplicates** the same mail under each label. |
| Labels | Folders + `X-GM-LABELS`. CREATE/RENAME/DELETE folders = labels. System labels under `[Gmail]` / `[GoogleMail]`. | No label graph. Archive ≠ “remove Inbox label.” |
| Special-use | LIST includes `\All` (All Mail), `\Sent`, `\Drafts`, `\Junk`, `\Trash`, `\Flagged` (Starred), plus `\Important`. XLIST is deprecated (2013). | Use the RFC 6154 attributes; do not require `\All` / `\Flagged` / `\Important`. |
| Threads | `X-GM-THRID` matches Gmail UI. | Header reconstruction will **diverge** from Gmail conversations (subject grouping, missing headers). |
| Sent | SMTP to Gmail already copies to Sent; clients must **not** also APPEND. | Generic path APPENDS to `\Sent` → duplicate Sent on Gmail unless special-cased. |
| Delete | Google’s IMAP advice: mark deleted, do not expunge Inbox, do not file to Trash (Trash IMAP delete becomes 30-day purge). Deleted IMAP mail remains in All Mail. | Generic Trash MOVE ≠ Gmail semantics. |
| Sync extras | Documented CAPABILITY: `IMAP4rev1 UNSELECT IDLE NAMESPACE QUOTA ID XLIST CHILDREN X-GM-EXT-1` (plus AUTH=XOAUTH2, SASL-IR, LITERAL+). No documented CONDSTORE, QRESYNC, NOTIFY, THREAD, MOVE. | Opportunistic extras still apply if a future handshake adds them; do not code as required. |
| Search | `X-GM-RAW` is Gmail search syntax. | RFC 3501 SEARCH only. |
| Limits | 15 simultaneous clients; optional IMAP folder size cap (e.g. 10 000). Google asks clients to send RFC 2971 `ID`. | Must tolerate `NO` on extra connections and truncated folders. |

A first-class Gmail Account (other ticket) is how Relay gets labels, one id per message, and Gmail Threads. This adapter will look like Thunderbird-on-Gmail: usable, wrong-shaped.

---

## 12. Known gaps: Outlook via IMAP

Sources: [Outlook.com IMAP/SMTP settings](https://support.microsoft.com/en-us/office/pop-imap-and-smtp-settings-for-outlook-com-d088b986-291d-42b8-9564-9c414e2aa040), [OAuth for IMAP/POP/SMTP](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth), [Basic auth deprecation](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-basic-authentication-exchange-online), [MS-OXIMAP4](https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oximap4/b0f9d5f1-ac42-4b27-a874-0c3bf9e3b9b5).

| Topic | Outlook-via-IMAP behaviour | Generic contract |
|---|---|---|
| Auth | Outlook.com: IMAP **disabled by default**; **OAuth2 / Modern Auth required**; IMAP 993 SSL; SMTP `smtp-mail.outlook.com:587` STARTTLS. Exchange Online: Basic auth **disabled in all tenants**; app passwords for non-2SV apps are blocked by that deprecation. SASL XOAUTH2 with Entra scopes `IMAP.AccessAsUser.All` / `SMTP.Send`. | Password auth will **fail** on Microsoft 365 and current Outlook.com. Generic IMAP against those hosts is OAuth or nothing. |
| Extensions (documented) | MS-OXIMAP4: NTLM, delegate access, **UIDPLUS**. Not CONDSTORE, QRESYNC, NOTIFY, THREAD, SPECIAL-USE, OBJECTID. | Stick to RFC 3501 + UIDPLUS + IDLE-if-advertised. |
| Folders | Well-known names (`Sent Items`, `Deleted Items`, `Junk Email`, `Archive`, `Drafts`) rather than a documented SPECIAL-USE LIST. Localized names vary. | User mapping likely required. |
| Categories / well-known flags | Categories live in MAPI/Graph. Do not expect them as IMAP keywords. | `\Flagged` / `\Seen` only. |
| Conversations | Outlook conversation threading is not an IMAP THREAD attribute. | Header reconstruction; will not match Outlook’s conversation view. |
| Calendar / tasks in the mailbox | May appear as unusable IMAP folders. | Ignore or hide `\Noselect` / non-mail. |
| Reliability | Outlook.com documents IMAP connection errors with multiple clients and a “This was me” prompt on [account activity](https://account.live.com/activity); custom domains via Outlook.com IMAP are a known broken case (Microsoft’s workaround: POP). | Expect `NO` / dropped connections; not a second-class Graph. |
| Shared / delegate | MS-OXIMAP4 delegate access; OAuth doc has a shared-mailbox XOAUTH2 username trick. | Out of generic personal v1. |

A first-class Outlook Account (other ticket) is how Relay gets categories, conversations, and a stable item id. Outlook-via-IMAP is a compatibility Account: read/unread, flag, folder list, send.

---

## 13. Sources

### IETF

- [RFC 1870](https://www.rfc-editor.org/rfc/rfc1870) — SMTP SIZE
- [RFC 2045](https://www.rfc-editor.org/rfc/rfc2045)–[2049](https://www.rfc-editor.org/rfc/rfc2049) — MIME
- [RFC 2177](https://www.rfc-editor.org/rfc/rfc2177) — IDLE
- [RFC 2183](https://www.rfc-editor.org/rfc/rfc2183) — Content-Disposition
- [RFC 2342](https://www.rfc-editor.org/rfc/rfc2342) — NAMESPACE
- [RFC 2595](https://www.rfc-editor.org/rfc/rfc2595) — IMAP/POP STARTTLS, LOGINDISABLED
- [RFC 2971](https://www.rfc-editor.org/rfc/rfc2971) — IMAP ID
- [RFC 3207](https://www.rfc-editor.org/rfc/rfc3207) — SMTP STARTTLS
- [RFC 3501](https://www.rfc-editor.org/rfc/rfc3501) — IMAP4rev1
- [RFC 4314](https://www.rfc-editor.org/rfc/rfc4314) — ACL
- [RFC 4315](https://www.rfc-editor.org/rfc/rfc4315) — UIDPLUS
- [RFC 4549](https://www.rfc-editor.org/rfc/rfc4549) — disconnected IMAP sync
- [RFC 4616](https://www.rfc-editor.org/rfc/rfc4616) — SASL PLAIN
- [RFC 4954](https://www.rfc-editor.org/rfc/rfc4954) — SMTP AUTH
- [RFC 4959](https://www.rfc-editor.org/rfc/rfc4959) — SASL-IR
- [RFC 5256](https://www.rfc-editor.org/rfc/rfc5256) — SORT/THREAD
- [RFC 5321](https://www.rfc-editor.org/rfc/rfc5321) — SMTP
- [RFC 5322](https://www.rfc-editor.org/rfc/rfc5322) — Internet Message Format (Message-ID, In-Reply-To, References)
- [RFC 5465](https://www.rfc-editor.org/rfc/rfc5465) — NOTIFY
- [RFC 6154](https://www.rfc-editor.org/rfc/rfc6154) — SPECIAL-USE
- [RFC 6409](https://www.rfc-editor.org/rfc/rfc6409) — Message Submission (port 587)
- [RFC 6851](https://www.rfc-editor.org/rfc/rfc6851) — MOVE
- [RFC 7162](https://www.rfc-editor.org/rfc/rfc7162) — CONDSTORE / QRESYNC
- [RFC 7628](https://www.rfc-editor.org/rfc/rfc7628) — SASL OAUTHBEARER
- [RFC 7889](https://www.rfc-editor.org/rfc/rfc7889) — APPENDLIMIT
- [RFC 8314](https://www.rfc-editor.org/rfc/rfc8314) — Implicit TLS (993 / 465)
- [RFC 8457](https://www.rfc-editor.org/rfc/rfc8457) — `$Important` / `\Important`
- [RFC 8474](https://www.rfc-editor.org/rfc/rfc8474) — OBJECTID
- [RFC 9051](https://www.rfc-editor.org/rfc/rfc9051) — IMAP4rev2
- [RFC 9208](https://www.rfc-editor.org/rfc/rfc9208) — IMAP QUOTA (updates 2087)

### Implementations

- [Dovecot CE — RFC support](https://doc.dovecot.org/latest/core/summaries/rfc.html)
- [Cyrus IMAP 3.10 — RFC support](https://www.cyrusimap.org/3.10/imap/rfc-support.html)

### Gmail / Google

- [Gmail IMAP extensions](https://developers.google.com/workspace/gmail/imap/imap-extensions)
- [Gmail SASL XOAUTH2](https://developers.google.com/workspace/gmail/imap/xoauth2-protocol)
- [Add Gmail to another email client](https://support.google.com/mail/answer/7126229)
- [IMAP email client settings for Gmail](https://support.google.com/mail/answer/78892)

### Microsoft

- [Outlook.com POP, IMAP, and SMTP settings](https://support.microsoft.com/en-us/office/pop-imap-and-smtp-settings-for-outlook-com-d088b986-291d-42b8-9564-9c414e2aa040)
- [Authenticate IMAP, POP, or SMTP using OAuth](https://learn.microsoft.com/en-us/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth)
- [Deprecation of Basic authentication in Exchange Online](https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/deprecation-of-basic-authentication-exchange-online)
- [MS-OXIMAP4: IMAP4 Extensions](https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oximap4/b0f9d5f1-ac42-4b27-a874-0c3bf9e3b9b5)

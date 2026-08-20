# Relay

A personal email client for one person. It is not a team or shared inbox.

## Language

**Relay**:
The personal email client this repo is building. One person uses it; they may connect several Accounts.
_Avoid_: team inbox, shared mailbox, tenant

**Account**:
A mail identity the person connects to Relay (for example a Gmail, Outlook, or IMAP identity). Distinct Accounts belong to the same person; they are not other users. Sending always names one Account as the sender.
_Avoid_: user, tenant, mailbox (when meaning a connected identity)

**Provider**:
The remote mail system that owns an Account's messages (Gmail, Outlook, an IMAP server, and the like). Relay is not a Provider and does not host mail.
_Avoid_: backend, Relay cloud, server (when meaning a Relay-hosted service)

**Message**:
An email that belongs to an Account. The Provider is the authority on that Message; Relay keeps a Working copy so the person can read, search, and compose without the network.
_Avoid_: email (as the name of the object)

**Working copy**:
The on-device subset of an Account's Messages — bodies, Thread grouping, and Provider state — that Relay keeps so the person can work without the network. It is not the authority.
_Avoid_: cache (when meaning this subset), replica, mailbox file

**Thread**:
A conversation of Messages grouped together for reading and reply. v1 presents mail as Threads, not as a flat list of Messages.
_Avoid_: conversation (as the name of the object)

**Inbox**:
The default list of Threads: the union of what each Account's Provider treats as in the inbox (not archived, not filed elsewhere). The person can narrow that list to a single Account.
_Avoid_: All Mail, mailbox (when meaning this list or an Account)

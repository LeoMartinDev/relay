# Gmail Accounts use the Gmail API

A Gmail Account talks to Gmail only through the Gmail API (scope `gmail.modify`), not IMAP or SMTP. Incremental sync is `history.list` on a poll; Pub/Sub push needs a backend, so it stays out of v1. Inbox is the `INBOX` system label; archive removes that label. Detail: [Comment Relay parle à Gmail](https://github.com/LeoMartinDev/relay/issues/3).

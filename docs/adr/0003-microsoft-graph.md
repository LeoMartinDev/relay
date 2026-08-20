# Outlook Accounts use Microsoft Graph

An Outlook / Microsoft 365 Account talks to Microsoft only through Graph (`Mail.ReadWrite` + `Mail.Send`), not IMAP or SMTP on that Account. Incremental sync is delta query on a poll; Graph change-notification webhooks need a public HTTPS endpoint, so they stay out of v1. Detail: [Comment Relay parle à Outlook](https://github.com/LeoMartinDev/relay/issues/4).

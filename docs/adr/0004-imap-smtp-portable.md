# Generic IMAP/SMTP is a portable subset, not Gmail or Outlook

A generic IMAP/SMTP Account is guaranteed UID+UIDVALIDITY identity, INBOX, system flags, MIME via BODYSTRUCTURE, SMTP submission (587/465), and Threads rebuilt in Relay from RFC 5322 headers. IDLE, SPECIAL-USE, and OAuth2 (XOAUTH2) are opportunistic. Gmail labels and Outlook categories/conversations are not this adapter. Gmail and Outlook Accounts stay on their native APIs (ADR 0002, ADR 0003). Detail: [Socle IMAP/SMTP sur lequel Relay peut compter](https://github.com/LeoMartinDev/relay/issues/5).

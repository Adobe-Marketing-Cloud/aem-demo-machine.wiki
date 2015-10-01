The Demo Machine includes a local SMTP/POP/IMAP server, Apache James v3. This allows for demos requiring the use of email (inbound and outbound) with local server and demo users. The server is preconfigured with inboxes for the following users.

Your can configure your preferred email client (e.g. Mac Mail) for these inboxes as per below. Other important configuration settings:
SMTP server is on port 1025 (no SSL)
POP server is on port 1110 (no SSL)

User name is the email address and password is "password" as usual for the default demo users.

The email server can be started/stopped from the Demo Machine GUI (Infrastructure menu) and via the ANT start_james and stop_james targets.
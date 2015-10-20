
## Apache James SMTP/POP (MacOS, Unix, Windows)
 
The Demo Machine includes a local SMTP/POP/IMAP server, Apache James v3. This allows for demos requiring the use of email (inbound and outbound) with local server and demo users. 

The email server is setup with inboxes for the users defined in the demo.emailserver.users.* properties and the domains defined in the demo.emailserver.domains.* properties.

Your can configure your preferred email client (e.g. Mac Mail) for these inboxes as per the demo.emailserver.* properties, e.g.:
- SMTP server is on port 1025 (no SSL), driven by demo.emailserver.smtp property
- POP server is on port 1110 (no SSL), driven by demo.emailserver.pop property
- password is "password", driven by demo.emailserver.password property
- user name is the email address

The email server can be started/stopped from the Demo Machine GUI (Infrastructure menu) and via the ANT start_james and stop_james targets. The james_config target lists the registered users and domains.
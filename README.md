# Postiz Meta Legal Pages

This standalone static site contains legal information for the Meta application named Postiz, operated by Bruno Arruda in Brazil. The app is used exclusively for the Daily Prayer Stories Facebook public-comment responder.

## Pages

- `index.html` — legal-document index
- `privacy.html` — Privacy Policy
- `terms.html` — Terms of Service
- `data-deletion.html` — Data Deletion Instructions

## Processing summary

The bot receives Facebook comment webhooks, identifies the comment and post, stores processing records in SQLite, waits at least 120 seconds, and prepares a reply. When configured with an OpenAI API key, comment text is sent to OpenAI for reply generation. Administrative tools support monitoring and CSV export. The current build is configured for dry-run and does not publish replies. Instagram, Messenger, private messages, video publishing, and post scheduling are outside this app’s intended scope.

There is no fixed retention period or automatic deletion by age. Deletion requests are handled manually by email and operator action in SQLite. Related comment, reply, and queue rows can be removed transactionally. Backups, logs, downloaded CSV exports, and provider-held records require separate handling.

Privacy, support, and deletion contact: [brunocortessaude@gmail.com](mailto:brunocortessaude@gmail.com).

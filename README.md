# legal-triage

AI-powered incoming document and email classification for law firms. Classifies by client/matter, document type, urgency, and deadline presence using local LLMs via Ollama.

## Features

- Watches incoming folders or IMAP mailboxes for new documents
- Classifies document type (motion, discovery, court order, letter, etc.)
- Identifies client/matter from content
- Extracts deadlines and flags urgency
- Auto-files to configured folder structure

## Tech Stack

- Python + Ollama (qwen3:30b-a3b for fast classification)
- IMAP support for email monitoring
- YAML-configurable classification profiles

## Status

**Scaffolded** — architecture defined, implementation in progress.

## License

MIT

## Chord & Lyrics Sheet Extractor Wiki
Welcome to the project wiki for the **Chord & Lyrics Sheet Extractor**—a mobile-first tool for importing, editing, arranging, transposing, and sharing performance-ready chord charts.

Use this wiki to document how each part of the project works, key technical decisions, and contributor guidance. As the project grows, create focused subpages and link them below.

## Project at a glance

The application helps musicians and worship leaders prepare clean, readable chord-and-lyrics sheets for tablets and laptops. It supports importing from chord sites, screen-fitted multi-column viewing, chord editing, transposition, offline persistence, and shareable setlists.

## Wiki pages

Create and maintain subpages for areas such as:

- [[Getting Started]] — local setup, prerequisites, and common development commands
- [[Architecture]] — frontend, backend, storage, and request flow
- [[Song Import and Scraping]] — supported providers, parsing, normalization, and safeguards
- [[Chord Parsing and Transposition]] — chord model, enharmonic handling, and simplification
- [[Sheet Viewer and Layout]] — fit-to-screen behaviour, columns, themes, and accessibility
- [[Editing and Arrangement]] — chord editing, section management, and song reordering
- [[Setlist Sharing]] — snapshots, expiry, permissions, and privacy model
- [[Persistence and Offline Support]] — IndexedDB caching and client-side state
- [[Security]] — allow-lists, SSRF protection, rate limiting, and request limits
- [[Testing]] — test structure, fixtures, and verification commands
- [[Deployment]] — Firebase configuration, CI/CD, secrets, and operational costs
- [[Roadmap]] — planned features and future improvements

## Contributing to this wiki

Keep each page focused on one feature or subsystem. Include:

- Its purpose and user-facing behaviour
- Important files, components, or services
- Key design decisions and constraints
- How to test or safely change it
- Known limitations and follow-up work

When a page becomes large, split supporting details into child pages and link back here.
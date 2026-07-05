# POS Integration Test Suite

A single-file, static, client-side tool for testing Pay On Site (POS) integrations.

**Live site:** https://csaudemont-tech.github.io/pos-test-suite/

## About

- **Fully client-side.** No backend, no server, no build step. The entire app is `index.html`.
- **No secrets.** This repository is public and contains no API keys, tokens, or credentials.
- **State is local.** All state lives in the browser via `localStorage`; nothing is sent to a server by the page itself.
- **One external dependency:** the [`marked`](https://github.com/markedjs/marked) Markdown library, loaded at runtime from the jsDelivr CDN, plus Google Fonts. Everything else is self-contained.

## Hosting

Served by GitHub Pages from the `main` branch, root (`/`) folder. `index.html` is the site root.
A `.nojekyll` file is present so GitHub Pages serves files with underscores in their paths verbatim (Jekyll processing disabled).

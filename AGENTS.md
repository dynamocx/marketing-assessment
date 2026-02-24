# AGENTS.md

## Cursor Cloud specific instructions

This is a single-file static HTML application (`index.html`) with no build system, no package manager, and no backend. All logic runs client-side in the browser.

### Running the app

Serve `index.html` with any static HTTP server, e.g.:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080` in a browser.

### Key behaviors on localhost

- The app detects `localhost` / `127.0.0.1` and **skips** GoHighLevel CRM API calls, logging to the browser console instead. No external API credentials are needed for local development.
- CDN-loaded assets (Google Fonts, Font Awesome) require internet access but the app functions without them.

### Lint / Test / Build

- There are no lint, test, or build scripts — no `package.json` or build tooling exists.
- To validate the HTML, use an external HTML validator or browser DevTools.
- Manual browser testing is the primary way to verify changes.

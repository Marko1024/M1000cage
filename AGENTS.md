# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
This is a static, single-page website. There is no package manager, lockfile, build system, test suite, or lint config. The only meaningful asset is `Nyig/index.html` (a LibreOffice-exported HTML document). `README.md` and `Docs` are placeholder files.

### Dependencies
There are no dependencies to install. The startup update script is intentionally a no-op. Python 3 and Node.js are available on the VM if a static server is needed.

### Running the site (development)
Serve the repo root with any static HTTP server, then open the file in a browser:

```
python3 -m http.server 8000
```

- Rendered page: `http://localhost:8000/Nyig/index.html`
- Directory listing: `http://localhost:8000/`

Note: `Nyig/index.html` is a LibreOffice export whose body is a `<pre>` block containing HTML-escaped source code, so the browser intentionally displays the inner markup as plain text rather than rendering it as an Instagram-story page. This is expected behavior, not a server/config bug.

### Lint / test / build
None exist in this repo. There is nothing to lint, test, or build.

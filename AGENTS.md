# AGENTS.md

## Project overview

This repository is a minimal static site: a single `index.html` file that displays `hello world!!!`. There are no package managers, build steps, tests, or linters configured.

## Cursor Cloud specific instructions

### Running the application

Serve the site with Python's built-in HTTP server from the repository root:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080/` in a browser. The page should display `hello world!!!`.

For long-running development, use a tmux session (e.g. `static-http-server`) so the server persists across agent turns.

### Lint / test / build

None are configured for this repository. There is no `package.json`, `Makefile`, or CI configuration. Verification is limited to confirming the static file server returns HTTP 200 and the expected body:

```bash
curl -s http://localhost:8080/
```

### Dependencies

No install step is required. Python 3 is available on the VM and is sufficient to serve the site.

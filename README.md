# Second DO app — static one-pager

A single self-contained `index.html` (HTML + CSS + a tiny bit of JS).
No build step, no external assets, no dependencies.

## Files

- `index.html` — the whole site.

## Deploy

Upload this folder (or just `index.html`) to the second Digital Ocean app using
whatever upload/deploy option its UI offers. If the app is linked to a GitHub
repo instead, put this folder in that repo and push — the app redeploys.

Keep `index.html` at the served root so it loads at `/`.

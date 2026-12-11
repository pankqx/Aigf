# AGENTS.md: Meera — animated AI companion

Instructions for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. People can read it too.

## What this is
An animated AI companion that chats, teaches small things and shows 11 emotions, drawn in SVG. One static file.

## Stack
One `index.html` (HTML/CSS/JS + SVG). A small worker in `worker/` proxies chat calls to OpenRouter so the key stays server-side.

## Run it
```bash
python3 -m http.server 8000
cd worker && wrangler secret put OPENROUTER_KEY   # one-time, for the chat proxy
```

## Deploy
GitHub Pages (https://pankqx.github.io/Aigf/) + a Cloudflare Worker for the chat proxy.

## Layout
- `worker/`: serverless proxy

## Project rules
- The OpenRouter key lives only in the worker's secrets, never in `index.html`.

## Owner rules (same in every one of Pankaj's repos)

### Git identity: hard rule
- Author every commit as the owner only:
  ```bash
  git config user.name "Pankaj"
  git config user.email "pankqx@gmail.com"
  ```
- Never commit with `17rhytms@gmail.com` or any other email.
- No `Co-Authored-By` lines, no "Generated with ..." lines, no AI or tool names and no session links in commit messages, PR titles or PR descriptions.
- Small commits with plain messages that say what changed. Never push a broken build to `main`.

### Safety
- Never commit secrets: `.env` files, API keys, tokens, service-role keys, passwords. Keep `.env.example` (if any) up to date with the names only.
- Do not commit `node_modules/`, build output, caches or editor junk.
- Do not add a dependency without saying what it does and why it is needed.

### Working with Pankaj
- Pankaj rebuilds and extends these projects himself with his private build guides. When he asks how something works or asks for help with a step, explain it in plain English and give a hint first. Write the full solution only when he asks for it.
- Prefer readable code over clever code. Add a short comment where the reason is not obvious.
- Update the README when setup or behaviour changes.

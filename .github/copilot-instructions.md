# Copilot / AI agent instructions for express-demo

This repository is a minimal Express (v5) demo using CommonJS. The goal of these instructions is to give an AI coding agent the concrete, repo-specific context needed to be productive quickly.

**Big picture**
- **App type:** Small Node/Express web app (see [package.json](package.json)).
- **Module system:** CommonJS (`"type": "commonjs"` in [package.json](package.json)).
- **Entrypoint:** `main` is `index.js` in [package.json](package.json); if `index.js` is missing, look for `app.js` or other top-level JS files.

**Key files to check first**
- [package.json](package.json): scripts, `main`, dependencies.
- Root-level JS files (likely `index.js` or `app.js`) — the runtime entrypoint.

**How to run / common developer commands**
- Install deps: `npm install` (reads `package.json`).
- Start manually (if `index.js` exists): `node index.js` or add a `start` script in [package.json](package.json).
- Tests: none currently; `npm test` runs the placeholder from [package.json](package.json).

**Patterns & conventions (discoverable in this repo)**
- Prefer plain CommonJS modules (use `require()` / `module.exports`).
- No TypeScript/compile step present — keep edits JS-first unless adding a clear project-wide change.
- Small, single-process Express app pattern: middleware + routes in the entrypoint or sibling modules.

**Integration points & external deps**
- Primary dependency: `express` (v5.x) — route handlers and middleware are the likely integration surface.
- No DB/third-party SDKs listed in [package.json](package.json); expect any added integrations to be explicit in `dependencies`.

**Guidance for code changes, PRs, and suggestions**
- Prefer minimal, focused changes that preserve CommonJS style.
- If adding a `start` script, update [package.json](package.json) rather than assuming a new process manager.
- When proposing new files, place server entry code at project root (e.g., `index.js`) or in a new `src/` folder and update `main` accordingly.

**What I could not confirm automatically**
- No `index.js` or other runtime files discovered at time of scan — verify which file is intended as the app entrypoint before making runtime edits.

If anything here is unclear or you want more detail (example routes, preferred test runner, or recommended `start` script), tell me which area to expand and I will update this file.

# DUPLICA AI

DUPLICA AI is an independent software-building workbench. It turns a product brief into a structured, editable implementation plan and project workspace.

## Current delivery: browser MVP

- Responsive dashboard with original DUPLICA AI identity.
- Create, save, reopen, rename and delete project briefs (browser local storage).
- Generate a structured product blueprint from a brief (deterministic starter engine; no claim of human-level AI).
- Research shortcuts that open web searches in a new tab.
- Export project briefs and blueprints as Markdown or JSON.
- Local-first: no account, API key or paid service required for this prototype.

## Run

Open `index.html` in a modern browser, or deploy the `duplica-ai/` folder as a static site (GitHub Pages, Cloudflare Pages, Netlify, etc.).

## Important limitations

This MVP does not clone proprietary source code, private datasets, protected media, or model weights. It creates independent project plans and starter specifications based on public information and user-provided requirements. Live AI generation, authenticated web crawling, code execution, sandboxed tests, multi-user accounts, and production deployment are later backend integrations; they are not represented as already implemented.

## Repository layout

- `index.html` — complete responsive client-side application.
- `README.md` — setup and scope.
- `ARCHITECTURE.md` — next-stage technical architecture.

## Privacy

Projects are stored in the current browser's local storage. Clearing browser data removes them. Do not store secrets or sensitive information in project briefs.

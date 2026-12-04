# DUPLICA AI — Architecture

## MVP (implemented in this branch)
A static, local-first browser application. The project workspace and generated blueprints are stored in browser local storage. Research buttons delegate searches to public search engines in a separate tab.

## Production target

1. **Web client**: React/TypeScript, accessible responsive UI, project editor, preview, diff and export.
2. **API**: Python FastAPI, authentication, project CRUD, job queue and audit trail.
3. **Orchestrator**: task planner that decomposes a brief into research, specification, implementation, test and release tasks.
4. **Research gateway**: search-provider adapters, domain allowlists, robots.txt and terms-of-service checks, rate limits, source URLs, timestamps and citations. Never bypass authentication or paywalls.
5. **Code generation**: template and open-source component registry with license metadata; generated code must be original or compatible with its license.
6. **Execution sandbox**: isolated containers, no ambient secrets, CPU/memory/time quotas, network egress policy and artifact scanning.
7. **Testing**: unit, integration, accessibility, security and browser tests; no release on failing critical checks.
8. **Deployment adapters**: user-authorized GitHub, static hosting and container targets. Secrets stored server-side, never in browser local storage.
9. **AI providers**: pluggable local/open-weight model runtime and optional hosted providers. Zero-cost mode uses deterministic templates and local models where hardware permits; hosted inference and production hosting may incur costs.

## Security and legal boundaries
- Public web research only; respect site terms, robots directives, rate limits and copyright.
- Do not copy proprietary source, private data, branding, or protected catalogs.
- Require user confirmation before external publishing, destructive actions, purchases or sending data to third parties.
- Treat web pages, repositories and model output as untrusted input.
- Keep credentials out of generated code and client-side storage.

## Current status
Only the browser MVP described in README is implemented. The production target is architecture, not a claim of deployed functionality.

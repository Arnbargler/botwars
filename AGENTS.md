# Agent instructions

## Workflow
- Read README.md, ROADMAP.md and the linked project documentation before editing. Inspect current code and git status; preserve unrelated local changes.
- Prefer small, understandable changes and existing dependencies; discuss major architecture changes before implementation.
- Diagnose before modifying. Distinguish measured results, assumptions, automated tests and real hardware validation.
- Run relevant existing tests and report failures or checks not performed. Update documentation when behaviour, requirements or next steps change.
- Keep ROADMAP.md current as a navigation and priority guide; avoid duplicating authoritative detailed documents.
- Never commit credentials, private keys, personal data, runtime databases or machine-specific secrets. These repositories are public.
- Ask before privileged operations, installing system packages, restarting live services, destructive actions or changing production configuration. Remote access is not blanket permission.
- Review diffs before commits; push only when authorized. Never force-push or discard user changes.

## Project-specific rules
- Preserve TypeScript/Vite/Phaser and separation of simulation from rendering and UI.
- Keep combat autonomous after Ready; behaviour sliders affect decisions, not immutable class capabilities.
- Ordinary bots must not share radar contacts or target omnisciently; Spy sharing is planned. Preserve teamwork movement semantics in README.
- Prefer fixed-step simulation and seeded reproducibility where needed. Do not introduce multiplayer networking prematurely.
- Run npm run build and verify roster sliders, autonomous battle, inspection and results in a browser where available.

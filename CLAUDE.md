# CLAUDE.md

Node.js/TypeScript Epson "Scan to Computer" service (ESM, Zod config, Vitest, ESLint, Prettier).

- `npm run typecheck` runs `tsc -p tsconfig.all.json` (Vitest does not typecheck).
- Replay tests (`src/esci2/scanner.test.ts`, `src/esci/scanner.test.ts`) pin wire bytes against hardware captures; never hand-edit gamma/CMX byte tables without re-capturing.
- Never `@`-mention issue reporters or contributors with requests for action without maintainer approval.
- Human reference docs: `GLOSSARY.md`, `docs/PROTOCOL-REFERENCE.md`, `docs/REVERSE-ENGINEERING.md`.

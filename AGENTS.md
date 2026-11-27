# AGENTS.md

Canonical instructions for every coding agent working in this repository (Codex, OpenCode, Claude Code, Gemini CLI, Antigravity, Cursor, Grok Build, Grok Bot, and others).
`CLAUDE.md`, `GEMINI.md`, `.cursor/rules/build-standard.mdc`, and `llms.txt` only point here. Edit this file, never the pointers.
This repository targets Build Standard for LLMs v1.2.0.

## Project

- Name: FORGE Compiler (`forge-compiler`)
- Purpose: Educational FORGE language compiler pipeline, deterministic stack VM, retro browser workbench, and zero-dependency Node.js CLI.
- Maintainer: Alexander Stephen Donahue (Independent Researcher, Spokane, WA, USA; ORCID `0009-0006-8168-9648`; `0_0@0thernes.art`)
- Manifest: [repo.yaml](repo.yaml)
- Version: [VERSION](VERSION) (`14.2.0`, matching [package.json](package.json), [CHANGELOG.md](CHANGELOG.md), `src/compiler/constants.js`, and [CITATION.cff](CITATION.cff))
- Stack: JavaScript (ES2022 ESM), React + Vite (browser workbench), zero-dependency Node.js CLI (`bin/forge.mjs`), Vitest + V8 coverage, ESLint, Prettier. Pinned dev toolchain: Node.js 24 LTS (`.nvmrc`: `24.18.0`), npm `11.18.0`.
- Layout:
  - `src/compiler/`: Lexer, parser, analyzer, codegen, linker, stack VM, capabilities, AST tree-walk differential oracle, Web Worker wrapper
  - `src/cli/`: Zero-dependency `forge.cli/v1` automation CLI (`run`, `check`, `compile`, `capabilities`, `version`, `help`)
  - `src/`: React browser workbench (`App.jsx`, `useCompilerWorker.js`, retro themes)
  - `bin/`: CLI entrypoint (`forge.mjs`)
  - `tests/`: Vitest suites (lexer, parser, VM, conformance, 92-case differential corpus, CLI, contracts, examples, tooling)
  - `scripts/`: Docs link checker (`verify-docs.mjs`), metadata verifier (`verify-release.mjs`), CLI package verifier (`verify-cli-package.mjs`), mutation sensitivity gate (`verify-mutation-sensitivity.mjs`), artifact verifier (`verify-artifact.mjs`)
  - `docs/`: Language reference, architecture, CLI contract, release runbook, roadmap, competitive landscape, JSON schemas
- Status: Active

## Commands

Every command must work from a clean clone:

- Install: `npm ci --ignore-scripts --no-audit --no-fund`
- Dev server: `npm run dev`
- CLI: `npm run --silent forge -- capabilities --json --pretty`
- Tests: `npm test` (or `npm run test:coverage`)
- Mutation sensitivity: `npm run verify:mutation`
- Lint and format: `npm run lint` and `npm run format:check`
- Docs & metadata checks: `npm run check:docs`, `npm run verify:metadata`, `npm run check:package`
- Production build & artifact check: `npm run build` and `npm run check:artifact`
- Full local verification: `npm run verify`

## Hard rules

- R1. Nothing may gate, block, or slow a commit or push. No branch protection, no required status checks, no commit or tag signing requirements, no git hooks (`pre-commit`, `pre-push`, `commit-msg`), no push protection, no merge queues, and no coverage, lint, SAST, or SBOM requirement that fails or blocks anything; those tools may only report.
- R2. Commit and push straight to `main`. No pull requests and no feature branches. Fixes for failing checks are follow-up commits to `main`.
- R3. CI is informational. CI reports results on every push. A red CI run is a finding to fix, never a barrier.
- R4. Banned tools and files. No Dependabot or Renovate auto-PRs, no PR templates, no CodeRabbit, no Copilot review or `.github/copilot-instructions.md`, no `FUNDING` file unless the owner asks.
- R5. One-person lean, not corporate. Prefer one file over a framework, one command over a checklist, plain text over portals.
- R6. Never fabricate. Every claim, number, badge, screenshot, and test result must come from a real run of the current code. Unverified means labeled unverified.
- R7. Classify every finding as exactly one of: `bug`, `error`, `issue`, `problem`, `concern`, `dilemma`, `conflict`, `gap`, `hole`, `blindspot`.
- R8. Precedence when rules collide: owner's explicit instruction, then these hard rules, then Build Standard v1.2.0 items, then ecosystem conventions.

## Key project docs

- [README.md](README.md): overview, CLI and browser quickstart, pipeline, commands
- [CLAIMS.md](CLAIMS.md): verifiable claims mapped to commands, tests, and falsification criteria
- [LIMITATIONS.md](LIMITATIONS.md): runtime limits, untested surfaces, and literal-versus-metaphor distinctions
- [REPLICATION.md](REPLICATION.md): clean-clone build and verification protocol
- [SECURITY.md](SECURITY.md): execution model, resource bounds, and vulnerability reporting
- [docs/CLI.md](docs/CLI.md): `forge.cli/v1` automation contract
- [docs/LANGUAGE.md](docs/LANGUAGE.md): FORGE language specification
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md): compiler and VM architecture

## Known traps

- `npm run verify` runs `prettier --check .` and `node scripts/verify-docs.mjs`. Any added or edited Markdown/YAML/JSON file must be Prettier-formatted (`npx prettier --write <file>`) and every local Markdown link and `#anchor` must exist.
- `scripts/verify-release.mjs --metadata-only` enforces exact version agreement across `package.json`, `package-lock.json`, `src/compiler/constants.js` (`FORGE_VERSION`), `docs/LANGUAGE.md`, and `CHANGELOG.md`. Keep `VERSION` and `CITATION.cff` in sync too.
- On Windows, 1 POSIX-specific test in `tests/cli.test.js` is skipped (387 passed, 1 skipped of 388 total); on Linux CI all 388 execute.

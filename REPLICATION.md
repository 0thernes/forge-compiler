# Replication protocol

How anyone can reproduce the verified build, test, coverage, mutation, and CLI-package checks of FORGE Compiler (`14.2.0`) on a clean clone. (Build Standard B43, B44.)

## Requirements

- Hardware: Any standard CPU, >= 1 GB RAM.
- OS: Linux or Windows (macOS untested).
- Toolchain: Node.js 24 LTS (`.nvmrc` pins `24.18.0`, npm `11.18.0`; verified locally on Windows Node `v25.8.2` / npm `11.11.1` with `EBADDEVENGINES` warning only).

## Steps

```bash
git clone https://github.com/0thernes/forge-compiler.git
cd forge-compiler
npm ci --ignore-scripts --no-audit --no-fund
npm run verify
```

To exercise the CLI directly after cloning (requires only Node.js, no `npm ci`):

```bash
node ./bin/forge.mjs capabilities --json --pretty
printf 'print(40 + 2);' | node ./bin/forge.mjs run
```

## Expected results

| Check                                     | Expected outcome                                                                                    | Tolerance | Typical runtime |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------- | --------- | --------------- |
| `npm run format:check`                    | Exit 0, all files Prettier-formatted                                                                | Exact     | ~2 s            |
| `npm run lint`                            | Exit 0, 0 ESLint warnings/errors                                                                    | Exact     | ~2 s            |
| `npm run check:docs`                      | Exit 0, all local Markdown links and anchors valid                                                  | Exact     | < 1 s           |
| `npm run verify:metadata`                 | Prints `Project metadata verified for v14.2.0`, exit 0                                              | Exact     | < 1 s           |
| `npm run check:package`                   | Clean-install CLI tarball smoke test passes, exit 0                                                 | Exact     | ~10 s           |
| `npm run test:coverage`                   | 13 test files pass (388 tests on Linux; 387 passed / 1 skipped on Windows), coverage thresholds met | Exact     | ~10 s           |
| `npm run verify:mutation`                 | All 4/4 injected compiler mutants caught, exit 0                                                    | Exact     | ~2 s            |
| `npm run build && npm run check:artifact` | Vite production build in `dist/` passes artifact checks                                             | Exact     | ~4 s            |

## Reporting

Open a GitHub issue describing your OS, Node/npm versions, and full output of `npm run verify`, classified as `bug`, `error`, or `problem`.

## Replication log

| Date       | Who (person or independent agent) | Machine and OS                         | Version | Outcome                                                                                                                                     | Link                                                      |
| ---------- | --------------------------------- | -------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| 2026-11-27 | Automated hardening audit agent   | Windows x64, Node v25.8.2, npm 11.11.1 | 14.2.0  | Pass: `npm run verify` exit 0 (13/13 Vitest files, 387 passed / 1 skipped of 388, 4/4 mutants killed, CLI package & dist artifact verified) | `package.json`, `scripts/verify-mutation-sensitivity.mjs` |

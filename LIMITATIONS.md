# Limitations

Honest limits of FORGE Compiler (`14.2.0`). Overclaiming costs more credibility than any limitation. (Build Standard B41.)

## Not tested / bounded

- **Cross-browser E2E matrix:** UI tests run in Vitest + `jsdom` rather than real Chromium/Firefox/WebKit browser automation; older or embedded browsers outside the ES2022 + Module Web Worker baseline are best effort.
- **Not a formal security sandbox:** Resource bounds (step limit, stack depth, memory/string/array caps, Web Worker isolation) mitigate accidental DoS, not hostile multi-tenant workloads. See [SECURITY.md](SECURITY.md).
- **Differential oracle recursion cap:** The AST tree-walk oracle uses a conservative 256-frame operational cap in differential testing; deep recursion (up to 20,000 frames) is tested directly against the iterative production stack VM, not the tree-walk oracle.
- **No native machine code, WebAssembly backend, or module/package loader yet:** Those items live on the future roadmap in [docs/ROADMAP.md](docs/ROADMAP.md), not in v14.2.0.
- **Platform-specific CLI test skip:** One test in `tests/cli.test.js` is skipped on Windows (`387 passed | 1 skipped (388)` locally on Windows Node v25.8.2); all 388 run on Linux CI.

## Platforms

| OS      | Status                                                                                                             |
| ------- | ------------------------------------------------------------------------------------------------------------------ |
| Linux   | Tested in GitHub Actions CI (`ubuntu-latest`, pinned Node 24.18.0 / npm 11.18.0)                                   |
| Windows | Tested locally on Windows x64 (Node v25.8.2; `npm run verify` exit 0, 1 POSIX test skipped in `tests/cli.test.js`) |
| macOS   | Untested in CI                                                                                                     |

## Sample sizes and statistics

No statistical claims. Performance timing is excluded from deterministic CLI JSON output unless explicitly requested via `--timings`.

## Literal versus metaphor

| Term used                                                                      | Literal meaning in shipped v14.2.0 code                                                                                        | Metaphor or boundary?                                                                      |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| "Compiler"                                                                     | Lexer → parser → semantic analyzer → stack-VM bytecode codegen → linker → iterative VM                                         | Compiles to FORGE stack-machine instructions in JS, not native x86/ARM binaries or Wasm    |
| "Deterministic stack VM"                                                       | Repeatable execution of bounded bytecode with no host clock/IO/network/RNG opcodes                                             | Deterministic for FORGE semantics; optional wall-clock `--timings` are machine-dependent   |
| "Zero-dependency CLI"                                                          | The packed `forge-compiler-cli` tarball (`bin/forge.mjs` + `src/compiler/` + `src/cli/`) uses Node built-ins only              | Development, testing, and the React/Vite browser workbench require npm devDependencies     |
| "Retro console eras" (`Atomic 1958`, `Orbit 1966`, `Analog 1977`, `Neon 1984`) | CSS color palettes and layout styling in the React workbench                                                                   | Visual theming only; compiler semantics are identical across themes                        |
| "Mutation sensitivity"                                                         | Four hand-crafted codegen defect injections checked against the differential suite (`scripts/verify-mutation-sensitivity.mjs`) | Targeted 4-mutant regression check, not exhaustive whole-codebase Stryker mutation testing |

## Known concerns

- `npm audit --audit-level=moderate` currently flags a moderate advisory in dev-only transitive dependency `@vitest/mocker` (`vitest@4.1.10`, `GHSA-82fw-gwwq-j7x9` / `GHSA-qxg6-89mg-rqv8`). It does not ship in the browser bundle or zero-dependency CLI package; CI reports `npm audit` informatively (`continue-on-error: true` per R1/B35).

## Corrections to past claims

- **2026-11-27:** Removed R4-banned `.github/dependabot.yml` and updated `README.md` to remove the stale "dependency updates" mention; made `npm audit` in `.github/workflows/ci.yml` report-only (`continue-on-error: true`) per Build Standard R1/B35.

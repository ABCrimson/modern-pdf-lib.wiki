# Contributing

Thank you for your interest in contributing to **modern-pdf-lib**. This guide covers everything you need to get a working development environment, understand the test suite, and follow the project's conventions before opening a pull request.

---

## Development Setup

**Prerequisites:** Node.js >=26.4, npm 10+. Rust and `wasm-pack` are only required if you intend to work on the WASM modules.

```sh
git clone https://github.com/ABCrimson/modern-pdf-lib.git
cd modern-pdf-lib
npm install
```

After installation, run the full test suite to verify your environment:

```sh
npm test
```

All 6,969 tests should pass before you begin making changes.

---

## Available Scripts

| Script | Purpose |
|---|---|
| `npm test` | Run 6,969 unit + integration tests (Vitest) |
| `npm run typecheck` | TypeScript 7.0 strict checking |
| `npm run build` | Build ESM + CJS bundles (tsdown) + dist smoke test |
| `npm run build:wasm` | Build Rust WASM modules (requires Rust + wasm-pack) |
| `npm run lint` | oxlint (type-aware) |
| `npm run format` | Prettier |
| `npm run docs:dev` | VitePress dev server |
| `npm run docs:api` | Regenerate TypeDoc API reference |
| `npm run test:e2e` | Playwright browser tests (requires Chromium) |
| `npm run test:bench` | Vitest benchmarks |

---

## Testing

The project has three distinct test layers. All are expected to pass on every pull request.

### TypeScript Unit Tests

- **6,969 tests** across **323 suites**, written in TypeScript and run via [Vitest](https://vitest.dev/).
- Tests live under `tests/unit/` and are co-organized with the source structure.

```sh
npm test
```

To run a specific suite or file:

```sh
npx vitest run tests/unit/core/pdfDocument.test.ts
```

### Rust WASM Unit Tests

There are **61 Rust unit tests** covering the six WASM modules:

| Module | Location | Tests |
|---|---|---|
| JBIG2 | `src/wasm/jbig2/` | 15 |
| JPEG | `src/wasm/jpeg/` | 14 |
| TTF font subsetting | `src/wasm/ttf/` | 10 |
| Text shaping | `src/wasm/shaping/` | 9 |
| PNG image decoding | `src/wasm/png/` | 8 |
| libdeflate | `src/wasm/libdeflate/` | 5 |

To run Rust tests, `cd` into each module directory and run:

```sh
cargo test
```

Rust and `wasm-pack` must be installed. If you are not modifying WASM modules, you can skip this step entirely — all WASM features have pure-JS fallbacks and the TypeScript suite covers those paths.

### End-to-End Browser Tests

E2E tests run the library inside a real Chromium browser via [Playwright](https://playwright.dev/) and live under `tests/e2e/`.

```sh
# Install Chromium (first time only)
npx playwright install chromium

npm run test:e2e
```

---

## Project Conventions

Adhering to these conventions keeps the codebase consistent and avoids common review feedback.

### ESM-Only, No Buffer

The library targets every modern JS runtime: Node, Deno, Bun, Cloudflare Workers, and browsers. `Buffer` is a Node-only API and must never appear in library code.

- Use `Uint8Array` for all binary data.
- Use the `TextEncoder` / `TextDecoder` Web APIs for string encoding.

### TypeScript 7.0 Strict — No `any`

The entire codebase compiles under `strict: true` with no `any` types. Run `npm run typecheck` before pushing; the CI gate will catch violations.

- Prefer precise union types or generics over casting.
- If a third-party type is incomplete, extend it via declaration merging or a local type helper — do not reach for `any`.

### One Runtime Dependency

The library has exactly **one runtime dependency**: [fflate](https://github.com/101arrowz/fflate) for deflate compression/decompression. New runtime dependencies will not be accepted. If you need an algorithm, implement it or adapt a license-compatible snippet inline.

### WASM is Always Optional

Every WASM-accelerated feature (font subsetting, text shaping, PNG encoding) must have a working pure-JS fallback. The library must be fully functional in environments where WASM cannot be loaded.

### Formatting and Linting

The project uses **oxlint** (type-aware) and **Prettier**. Run `npm run lint` and `npm run format:check` before submitting. If your editor supports it, enable format-on-save so diffs stay clean.

---

## Pull Request Checklist

Before marking a PR ready for review, confirm:

- [ ] `npm test` passes with no failures or skipped tests.
- [ ] `npm run typecheck` reports zero errors.
- [ ] `npm run lint` reports zero errors.
- [ ] New public APIs have JSDoc comments.
- [ ] New features include corresponding unit tests.
- [ ] No new runtime dependencies have been introduced.
- [ ] If WASM was modified, `cargo test` passes in the affected module directory.

---

## Architecture Quick Reference

For a detailed walkthrough of the module structure, parsing pipeline, rendering model, and WASM integration strategy, see the [[Architecture]] wiki page.

---

## Reporting Issues

When filing a bug, please include:

- The version of modern-pdf-lib (`v0.40.2` or the commit SHA).
- A minimal reproducible script or PDF file.
- The runtime and version (e.g. Node 26.4.0, Chrome 132, Cloudflare Workers).
- The full error message and stack trace if applicable.

Feature requests are welcome as GitHub Discussions before a formal issue or PR is opened, so the design can be validated early.

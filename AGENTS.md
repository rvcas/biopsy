# Biopsy

Miette-inspired pretty diagnostic reporting library for [Blood](https://blood-lang.org), including a compile-time `@derive(biopsy.Diagnostic)` deriver.

## Layout

- `package.blood` — Pure, zero-dependency, `caps: []` Blood library (`namespace biopsy`).
- `src/span.blood` — `SourceSpan`, `SourceLine`, `NamedSource`, `SourceMap` (with precomputed line-offset index for O(log n) line/column lookup).
- `src/report.blood` — `Severity`, `LabeledSpan`, `Report` (fluent builder), `Diagnostic` trait (with `@deriver(biopsy.internal.derive_diagnostic, ...)`), `Highlighter` trait, and `HighlightSpan`.
- `src/theme.blood` — `AnsiStyle`, `ThemeCharacters` (Unicode / ASCII), `ThemeStyles` (ANSI color / plain), `GraphicalTheme`, and color helpers (including OSC-8 hyperlinks).
- `src/graphical.blood` — `GraphicalHandler` (single-line, overlapping, and multi-line span layout, context lines, elision, wrapping, cause chains, related diagnostics, syntax highlighting).
- `src/handlers.blood` — `NarratableHandler`, `JsonHandler`, `CompactHandler`, and convenience top-level `render` / `render_plain` / `render_json` / `render_compact` functions.
- `src/derive.blood` — `biopsy.internal.DiagnosticAttrs`, runtime derive helpers, and the `@derive(biopsy.Diagnostic)` compile-time deriver for structs and enums.
- `src/biopsy_tests.blood` — Unit, graphical snapshot, multi-file, handler, and `@derive(biopsy.Diagnostic)` tests.

## Workflow

```sh
blood check
blood lint src/
blood test
```

## Conventions

- Keep `biopsy` pure (`caps: []`, zero external dependencies) so any Blood package or WASM build can depend on it without capability grants.
- Write `pub` on exported items/fields and `priv` on internal helpers; keep `blood check` and `blood lint src/` clean with zero warnings.

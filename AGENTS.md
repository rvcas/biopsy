# Biopsy

Miette-inspired pretty diagnostic reporting library for [Blood](https://blood-lang.org), including a compile-time `@derive(biopsy.Diagnostic)` deriver and idiomatic Blood services/layers.

## Workspace Layout

- `workspace.blood` — Groups `packages/biopsy` (`caps: []`) and optional `packages/stdio` (`caps: [.Env, .Stdio]`).
- `packages/biopsy/` — Pure, zero-dependency, `caps: []` Blood library (`namespace biopsy`):
  - `src/span.blood` — `SourceSpan`, `LineCol`, `NamedSource`, `SourceMap` (precomputed line-offset index for O(log n) line/column lookup).
  - `src/report.blood` — `Severity`, `LabeledSpan`, `Report` (fluent builder), `Diagnostic` trait (with `@deriver(biopsy.internal.derive_diagnostic, ...)`), `Highlighter` trait, and `HighlightSpan`.
  - `src/theme.blood` — `Color`, `Style`, `ThemeCharacters` (Unicode / ASCII), `ThemeStyles` (ANSI / RGB / plain), `GraphicalTheme`, and OSC-8 hyperlinks.
  - `src/graphical.blood` — `GraphicalHandler` (single-line, overlapping, and multi-line span layout, context lines, elision, wrapping, cause chains, related diagnostics, ambient `Highlight` service & explicit `Highlighter` trait).
  - `src/handlers.blood` — `NarratableHandler`, `JsonHandler`, `CompactHandler`, and top-level `render*` helpers.
  - `src/services.blood` — Pure shareable Blood services & layers: `Highlight` (`Highlight.None`), `Reporter` (`Graphical`, `Rgb`, `Plain`, `Ascii`, `AsciiColor`, `Narratable`, `Json`, `Compact`, `With`), and `Sink` (`Drop`, `Buffer`, `Collect`, `Tee`, `Filter`, `DenyWarnings`, `WithSources`, `WithSource`).
  - `src/derive.blood` — `biopsy.internal.DiagnosticAttrs`, runtime derive helpers, and `@derive(biopsy.Diagnostic)` for structs and enums.
  - `src/biopsy_tests.blood` — Unit, graphical snapshot, multi-file, handler, service/layer, and `@derive(biopsy.Diagnostic)` tests.
- `packages/stdio/` — Optional host package `biopsy.stdio` (`caps: [.Env, .Stdio]`):
  - `src/stdio.blood` — `@derive(cli.Value)` `Format`, `should_color`, `Format.resolve`, `AutoReporter`, `FormatReporter`, `StderrSink`, `write_stderr`, and `eprint`.
  - `src/stdio_tests.blood` — CLI format parsing and reporter layer tests.

## Workflow

```sh
blood check
blood lint packages/biopsy/src/
blood lint packages/stdio/src/
blood test
```

## Conventions

- Keep root `biopsy` pure (`caps: []`, zero external dependencies) so libraries and WASM builds never require host capability grants; host terminal/stderr layers live in `biopsy.stdio`.
- Write `pub` on exported items/fields and `priv` on internal helpers; keep `blood check` and `blood lint` clean with zero warnings.

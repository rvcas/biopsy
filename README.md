# biopsy

[![BloodPkg](https://bloodpkg.org/badge/rvcas/biopsy.svg)](https://bloodpkg.org/pkg/rvcas/biopsy/)

Miette-inspired pretty diagnostic reporting for [Blood](https://blood-lang.org), complete with a compile-time `@derive(biopsy.Diagnostic)` deriver and composable Blood services & layers.

- **Pure & zero-dependency core (`caps: []`)** — works in CLIs, libraries, tests, and WASM without host capability grants.
- **`@derive(biopsy.Diagnostic)`** — derive rich diagnostics on structs and enums with `{field}` template interpolation, primary/secondary labels, source code, severities, error codes, help text, URLs, causes, related diagnostics, and `transparent` delegation.
- **Idiomatic Blood services & layers** — replaces global mutable hooks (`miette::set_hook`) with lexically scoped, `shareable` services: `biopsy.Highlight`, `biopsy.Reporter`, and `biopsy.Sink` (`Collect`, `Filter`, `DenyWarnings`, `WithSources`, `WithSource`, `Tee`).
- **Optional `biopsy.stdio` host package (`caps: [.Env, .Stdio]`)** — TTY/`NO_COLOR`/`CLICOLOR_FORCE` auto-detection, `@derive(cli.Value)` `Format` flag, `AutoReporter`, `FormatReporter`, and `StderrSink`.
- **Multiple report handlers** — `GraphicalHandler` (Unicode/ASCII, ANSI 16-color / 24-bit RGB / plain, multi-label connectors, multi-line gutter rails, elision, OSC-8 hyperlinks, cause chains, multi-file `SourceMap`), `NarratableHandler`, `JsonHandler`, and `CompactHandler`.

## Install

Pure core (`caps: []`):

```sh
blood pkg add github:rvcas/biopsy@v0.2.1 --path packages/biopsy
```

Optional host terminal/stderr layers (`caps: [.Env, .Stdio]`):

```sh
blood pkg add github:rvcas/biopsy@v0.2.1 --path packages/stdio --caps Env,Stdio
```

## Idiomatic Blood Usage (Services & Layers)

Wire your highlighter, reporter format, and diagnostic sink once at the CLI boundary — no global hooks and no threading `mut diags: Vec<Diag>` through compiler passes:

```blood
// Define a syntax highlighter layer for your language once:
pub layer MyHighlighter: biopsy.Highlight {
    fn highlight_line(language: str, line: str) -> Vec<biopsy.HighlightSpan> { ... }
}

// Anywhere in your CLI (`main`):
let fmt = cli_format.resolve() // honors CLICOLOR_FORCE, NO_COLOR, CLICOLOR, and TTY
provide {
    MyHighlighter,
    biopsy.stdio.FormatReporter(fmt),
    biopsy.stdio.StderrSink,
    biopsy.Sink.WithSources(move source_map),
    biopsy.Sink.Filter(.Warning),
} {
    // Deep inside your parser / typechecker:
    biopsy.emit(my_diagnostic)
}
```

And in unit tests, swap `StderrSink` for an in-memory `Sink.Buffer` with zero I/O:

```blood
let buf = biopsy.Sink.Buffer.new()
defer { biopsy.Sink.Buffer.close(move buf) }
provide { biopsy.Sink.Collect(buf), biopsy.Sink.WithSources(move sm) } {
    run_pass()
}
assert(buf.has_errors())
```

## Quick Start with `@derive(biopsy.Diagnostic)`

```blood
@derive(biopsy.Diagnostic)
pub enum CompileError {
    @biopsy.Diagnostic(
        code: "nash::type::mismatch",
        message: "type mismatch: expected `{expected}`, found `{found}`",
        help: "convert the value to `{expected}` or change the annotation",
    )
    TypeMismatch {
        expected: str,
        found: str,
        @biopsy.Diagnostic(source_code: true)
        src: biopsy.NamedSource,
        @biopsy.Diagnostic(label: "expected `{expected}` here", primary: true)
        at: biopsy.SourceSpan,
        @biopsy.Diagnostic(label: "type `{found}` inferred here")
        origin: Option<biopsy.SourceSpan>,
    },

    @biopsy.Diagnostic(
        code: "nash::lint::unused",
        severity: .Warning,
        message: "unused binding `{name}`",
        help: "prefix with `_{name}` to silence this warning",
    )
    UnusedBinding {
        name: str,
        @biopsy.Diagnostic(source_code: true)
        src: biopsy.NamedSource,
        @biopsy.Diagnostic(label: "never read", primary: true)
        span: biopsy.SourceSpan,
    },
}

let rendered = biopsy.render(err)
```

Rendered output:

```text
  nash::type::mismatch
  × type mismatch: expected `Int`, found `Str`
   ╭─[vault.nash:2:18]
 1 │ fn add(a: Int, b: Int) -> Int
 2 │     let x: Int = "hello"
   │            ─┬─   ───┬───
   │             │       ╰── expected `Int` here
   │             ╰── type `Str` inferred here
 3 │     a + b
   ╰────
  help: convert the value to `Int` or change the annotation
```

## Fluent `Report` Builder (Including Multi-File Diagnostics)

```blood
let sm = biopsy.SourceMap.new()
let types_id = sm.add_str("types.nash", "pub type Asset = Bytes\n")
let vault_id = sm.add_str("vault.nash", "let a: Asset = 42\n")

let report = biopsy.Report.error("type mismatch across modules")
    .with_code("nash::type::mismatch")
    .with_source_map(sm)
    .with_label(biopsy.LabeledSpan.primary(biopsy.SourceSpan.new(15u64, 2u64), "expected `Asset`, found `Int`").in_source(vault_id))
    .with_label(biopsy.LabeledSpan.at(biopsy.SourceSpan.new(9u64, 5u64), "`Asset` defined here").in_source(types_id))
    .with_help("use a `Bytes` literal such as `#deadbeef`")

let pretty = biopsy.render(report)        // Unicode + ANSI color
let plain = biopsy.render_plain(report)   // Unicode, no color
let ascii = biopsy.render_ascii(report)   // ASCII, no color
let narr = biopsy.render_narratable(report)
let json = biopsy.render_json(report)
let compact = biopsy.render_compact(report)
```

## Services & Layers Reference

| Service | Default Layer | Built-in Layers |
| --- | --- | --- |
| `biopsy.Highlight` | `Highlight.None` | `Highlight.None` (plus your own `layer MyLang: biopsy.Highlight`) |
| `biopsy.Reporter` | `Reporter.Graphical` | `Graphical`, `Rgb`, `Plain`, `Ascii`, `AsciiColor`, `Narratable`, `Json`, `Compact`, `With(handler)`, plus `biopsy.stdio.AutoReporter` & `biopsy.stdio.FormatReporter(fmt)` |
| `biopsy.Sink` | `Sink.Drop` | `Drop`, `Collect(buf)`, `Tee(buf)`, `Filter(min_severity)`, `DenyWarnings`, `WithSources(sm)`, `WithSource(src)`, plus `biopsy.stdio.StderrSink` |

## `@biopsy.Diagnostic(...)` Attribute Reference

| Scope | Attribute | Type | Purpose |
| --- | --- | --- | --- |
| Type / Variant | `message` | `str` | Headline with `{field}` interpolation (defaults to first doc line or name) |
| Type / Variant | `code` | `str` | Diagnostic code with `{field}` interpolation |
| Type / Variant | `severity` | `biopsy.Severity` | `.Error`, `.Warning`, or `.Advice` |
| Type / Variant | `help` | `str` | Help footer with `{field}` interpolation |
| Type / Variant | `url` | `str` | Documentation URL (OSC-8 hyperlink when enabled) |
| Type / Variant | `transparent` | `bool` | Delegate directly to the single inner `Diagnostic` field |
| Field | `label` | `str` | Label text (`SourceSpan`, `Option<SourceSpan>`, `LabeledSpan`, `Option<LabeledSpan>`) |
| Field | `primary` | `bool` | Mark span as primary |
| Field | `labels` | `bool` | Append all items from a `Vec<LabeledSpan>` field |
| Field | `source_code` | `bool` | Attach `NamedSource`, `Option<NamedSource>`, `SourceMap`, or `str` |
| Field | `cause` | `bool` | Append a `T: Diagnostic` or `Option<T>` cause |
| Field | `related` | `bool` | Append `Vec<T>` (`T: Diagnostic`) related diagnostics |
| Field | `code_field` / `help_field` / `url_field` | `bool` | Dynamic `str` or `Option<str>` metadata |
| Field | `severity_field` | `bool` | Dynamic `biopsy.Severity` |

## Development

```sh
blood check
blood lint packages/biopsy/src/
blood lint packages/stdio/src/
blood test
```

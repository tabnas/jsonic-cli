# @tabnas/jsonic-cli

<!-- tabnas-badges -->
[![npm](https://tabnas.github.io/status/badges/jsonic-cli-npm.svg)](https://www.npmjs.com/package/@tabnas/jsonic-cli)
[![CI](https://github.com/tabnas/jsonic-cli/actions/workflows/ci.yml/badge.svg)](https://github.com/tabnas/jsonic-cli/actions/workflows/ci.yml)
[![go](https://tabnas.github.io/status/badges/jsonic-cli-go.svg)](https://pkg.go.dev/github.com/tabnas/jsonic-cli/go)
[![crates.io](https://tabnas.github.io/status/badges/jsonic-cli-crate.svg)](https://crates.io/crates/tabnas-jsonic-cli)
[![tabnas standard](https://tabnas.github.io/status/badges/jsonic-cli-standard.svg)](https://tabnas.github.io/status/)
<!-- /tabnas-badges -->

Command-line interface for [`@tabnas/jsonic`](https://github.com/tabnas/jsonic),
a JSON parser that isn't strict. Installs the `jsonic` command, which parses
relaxed-JSON source (from arguments, files, or STDIN) and prints standard
JSON.

Docs, guides, the error reference and the playground: **[tabnas.dev](https://tabnas.dev)**.

This repo has **no grammar of its own**: it is a thin wrapper that delegates
all parsing to `@tabnas/jsonic` and adds argument parsing, source merging,
and serialization.

```bash
jsonic a:1
# => {"a":1}
```

## Implementations

| Path | Description |
|---|---|
| [`ts/`](ts/) | TypeScript / JavaScript implementation (`@tabnas/jsonic-cli`), the `jsonic` command. **Canonical.** |
| [`go/`](go/) | Go port (module `github.com/tabnas/jsonic-cli/go`, command `cmd/jsonic`). Tracks the TS behaviour. |
| [`rs/`](rs/) | Rust port (crate `tabnas-jsonic-cli`, binary `jsonic`). Tracks the TS behaviour. |

## Documentation

Four-quadrant [Diátaxis](https://diataxis.fr) docs, per implementation:

**TypeScript**: [tutorial](ts/doc/tutorial.md) ·
[how-to guide](ts/doc/guide.md) · [reference](ts/doc/reference.md) ·
[concepts](ts/doc/concepts.md)

**Go**: [tutorial](go/doc/tutorial.md) · [how-to guide](go/doc/guide.md) ·
[reference](go/doc/reference.md) · [concepts](go/doc/concepts.md)

**Rust**: [`rs/README.md`](rs/README.md), which covers the command, the
library, the compiled-in plugin registry and the output contract.

Start with [`ts/README.md`](ts/README.md) for install and usage. Where a
port produces a different result for the same input, it is recorded in
[`DIVERGENCE.md`](DIVERGENCE.md) and, where a fixture cell can express
it, in `test/divergent.tsv`.

> There is no railroad diagram here; this CLI has no grammar.
> The ABNF / grammar-conversion CLI lives in
> [`@tabnas/abnf`](https://github.com/tabnas/abnf) as the `tabnas-abnf`
> command.

## Quick start

```bash
npm install -g @tabnas/jsonic-cli
jsonic a:1
# => {"a":1}
```

## License

MIT. Copyright (c) Richard Rodger.

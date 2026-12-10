# jsonic-cli (Go)

The Go port of the `jsonic` command, a command-line interface for the Go
relaxed-JSON parser engine (`github.com/tabnas/jsonic/go`). It reads
relaxed-JSON source (from arguments, `--file`, or STDIN), parses it, merges
the results, and prints standard JSON.

Module path: `github.com/tabnas/jsonic-cli/go`. Command: `cmd/jsonic`, a
thin wrapper around the `cli` library package. The TypeScript package in
[`../ts`](../ts) is canonical; this port tracks its behaviour.

`-p`/`--plugin` resolves against a compiled-in plugin registry (Go has no
runtime `require`): `debug`, `jsonic`, and `json` are built in, and custom
binaries can register more via `cli.RegisterPlugin` before calling
`cli.Run`; see [doc/reference.md](doc/reference.md#plugins).

## Build & run

[`go.mod`](go.mod) requires the `@tabnas` Go modules (`jsonic`, `parser`,
`debug`, `json`) at published versions, which `go build` fetches from the
module proxy, as CI does; a `go.work` one level up, written by
`scripts/link.sh` for local work, points them at local checkouts instead,
and no commit carries one. Then:

```bash
cd go
go build ./...
go run ./cmd/jsonic a:1
# => {"a":1}
```

Install a binary onto your `PATH`:

```bash
go install github.com/tabnas/jsonic-cli/go/cmd/jsonic@latest
```

## Documentation

Four-quadrant [Diátaxis](https://diataxis.fr) docs:

- [tutorial.md](doc/tutorial.md). Build it and parse your first input.
- [guide.md](doc/guide.md). Task recipes.
- [reference.md](doc/reference.md). Every flag, exit code, and contract.
- [concepts.md](doc/concepts.md). How it relates to the engine, plus a
  **Differences from the TS version** section (notably: plugins must be
  compiled in, because Go has no runtime `require`; `debug`, `jsonic`, and `json`
  are built in).

> No railroad diagram; this CLI has no grammar. ABNF / grammar conversion
> lives in [`@tabnas/abnf`](https://github.com/tabnas/abnf) (the
> `tabnas-abnf` command).

## Test

```bash
cd go
go test ./...
```

`cli/run_test.go` ports `../ts/test/cli.test.js` one-for-one, and
`cli/parity_test.go` runs the shared `../test/spec/*.tsv` fixtures that the
TypeScript and Rust suites also run, so the implementations cannot drift
without one of them going red.

## License

MIT. Copyright (c) Richard Rodger.

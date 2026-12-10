# Agents Guide — jsonic-cli

## Core principle: dependencies change only on explicit instruction

**Dependencies may only be changed by explicit instruction from the
maintainer.** This covers every dependency this repository declares, in
every runtime and every manifest:

- `package.json` `dependencies`, `peerDependencies` and `devDependencies`,
  and their lockfiles;
- `go.mod` `require` and `replace` lines, their versions, and `go.sum`;
- `Cargo.toml` dependency tables and `Cargo.lock`;
- any other manifest here, nested test modules included.

Adding, removing, re-pointing or re-versioning any of them is a
dependency change.

- **A dependency never arrives as a side effect.** Watch for an import,
  `go mod tidy`, `npm install`, `cargo update`, a stamped template, or a
  fix for something else. If a change would alter a dependency, stop and
  ask before making it. Do not make it and explain afterwards.
- **An explicit instruction names the change**, for example "bump the
  parser requirement in X to 0.12" or "cascade the parser release". A
  goal is not an instruction for its means. "Make CI green", "ship the C
  library" or "fix the build" does not authorise a dependency change,
  however direct the route through one looks.
- **This repository's own version sites are not dependencies.** They
  include the root entry of its own lockfile. A release bump moves them.
- **Versions track the latest release.** Every dependency is kept at
  its latest published version, and none is held on an older one. That
  is the maintainer's standing instruction, so moving a dependency to
  its latest version needs no further one. Holding a dependency back,
  or adding, removing or re-pointing one, still does.

## Core principle: transient tasks report progress

**Every transient task produces status output at least every 30 seconds,
with an estimate of how far through it is, as a percentage, where one can
be made.** This is the maintainer's instruction. A transient task is any
work that runs for a while and then ends: a build, a test or conformance
sweep, an install or a fetch, a release, a wait on CI, a benchmark, a
script or loop you write, and anything sent to the background.

- **Minimal is enough.** One line with the step and a count, such as
  `conformance: 412 of 1500 (27%)`, meets it. When no total is known, print
  what is known (the step, the current item, the elapsed time) and say the
  percentage is unknown rather than inventing one.
- **Build it into what you write.** A script or loop prints a line per
  item or per interval. A quiet tool gets its progress or verbose flag, or
  a wrapper that prints a heartbeat, so that nothing runs silent for more
  than 30 seconds.
- **Silence reads as a hang.** Whoever is watching, a person or an agent,
  cannot tell a slow task from a stuck one without it, and so cannot
  decide whether to wait or to stop it.

A quick command that finishes within 30 seconds needs nothing extra.

## Core principle: every port depends on published releases

**Every port depends only on published releases of its dependencies.**
This is the maintainer's instruction: "for all ports, ts,go,rs, each
repo MUST use public published versions of deps". It covers TypeScript,
Go and Rust alike, and every manifest this repository commits:

- **A committed manifest names a published version**: an npm range that
  the npm registry resolves, a Go module version on the module proxy, a
  crates.io version. Never a `file:`, `link:` or `portal:` specifier or
  a bare path, a `replace` that leaves this repository, a committed
  `go.work`, or a Cargo `path` that leaves this repository. A path inside
  this repository, to a harness or a benchmark of its own, names no
  other repository and stays.
- **CI resolves what a consumer resolves.** Every workflow builds and
  tests this repository against the registries, at the versions its
  manifests and lockfiles name. None clones, links or builds another
  repository in place of a dependency.
- **A change in another repository arrives by its release.** It is
  published there first, and this repository's manifest then moves to
  that release, its latest, as the first core principle has it. A
  sibling checkout linked for local work is never committed, and a test
  passed against one says nothing of what a consumer installs.

## What this project is

`@tabnas/jsonic-cli` is the **command-line interface for
[`@tabnas/jsonic`](https://github.com/tabnas/jsonic)** — a JSON parser that
isn't strict. It installs the `jsonic` command, which reads relaxed-JSON
source (from arguments, `--file`, or STDIN), parses it with jsonic, merges
the results, and prints standard JSON via `JSON.stringify`.

It is a **thin wrapper, not a grammar**: this repo has **no grammar of its
own**, no engine code, and no parsing rules — all parsing is delegated to
`@tabnas/jsonic`. The CLI's job is argument parsing, option/meta/plugin
wiring, source merging, and serialization. It is the relaxed-JSON
counterpart to the strict-JSON `tabnas-json` CLI that ships inside the
`@tabnas/json` package.

ts/ is canonical; a **Go port** in `go/` (the `jsonic` command, module
`github.com/tabnas/jsonic-cli/go`) and a **Rust port** in `rs/` (the
`jsonic` binary, crate `tabnas-jsonic-cli`) track it. There is no grammar
here and no railroad diagram; the contract between the three is the **CLI
behavior** — same flags, same stdout for the same inputs. It is pinned by
the shared `test/spec/*.tsv` fixtures, one row per argv (see
[`test/AGENTS.md`](test/AGENTS.md)), with the plugin-loading and
filesystem cases left in the in-language suites. The
repo was created on 2026-06-16; the Go port was added on 2026-06-18, and
the Rust port on 2026-09-21.

Where a port produces a different result for the same input it is
recorded in [`DIVERGENCE.md`](DIVERGENCE.md) and, where a fixture cell
can express it, in `test/divergent.tsv`, whose every runtime column is
run by that runtime's suite.

> The ABNF / grammar-conversion CLI is **not here.** It lives in the
> [`abnf`](https://github.com/tabnas/abnf) repo as the `tabnas-abnf` command
> (the `@tabnas/abnf` package). This repo ships only the `jsonic` bin, and
> `ts/package.json` says so — the old `jsonic-bnf` mention in its
> `description`/`keywords` is gone.

## Repository map

| Path | What it is |
|---|---|
| [`ts/`](ts/) | The canonical implementation — the `@tabnas/jsonic-cli` package. |
| [`ts/src/jsonic-cli.ts`](ts/src/jsonic-cli.ts) | The whole CLI: arg parsing, `run()`, `help()`, plugin/option/meta handling. Builds to `dist/jsonic-cli.js`. |
| [`ts/bin/jsonic`](ts/bin/jsonic) | The `jsonic` bin (the only one in `package.json`). `require`s `../dist/jsonic-cli` and calls `run(process.argv, console)`, printing `e.message` on rejection. |
| [`ts/test/cli.test.js`](ts/test/cli.test.js) | The in-language suite — plain committed JS (not compiled), run by `node --test`. Calls `run()` in-process with a fake `console`. |
| [`ts/test/parity.test.js`](ts/test/parity.test.js) | Runs every shared `test/spec/*.tsv` fixture (auto-discovered) through `run()`. |
| `ts/test/divergent.test.js` | Runs `test/divergent.tsv` and asserts its `ts` column, the canonical one every other column is measured against. |
| `ts/test/doc-examples.test.ts` | Extracts ```` ```js ```` blocks with `// =>` assertions from the repo's Markdown and runs them (shared harness, identical in every tabnas repo). |
| `ts/test/p0.js`, `p1.js`, `p2.js`, `pa-qa.js` | Plugin fixtures exercising the four export shapes `handle_plugins` accepts (bare fn, `.default`, named `[name]`, CamelCased `PaQa`). |
| `ts/test/foo.jsonic`, `bar.jsonic` | `--file` source fixtures (`bar:1` / `qaz: 2`). |
| [`ts/doc/`](ts/doc/) | Diátaxis docs (tutorial / guide / reference / concepts). No `grammar.*` — there is no grammar. |
| [`test/spec/`](test/spec/) | The shared TSV fixtures every runtime runs — see [`test/AGENTS.md`](test/AGENTS.md). |
| [`go/`](go/) | The Go port (module `github.com/tabnas/jsonic-cli/go`). |
| [`go/cmd/jsonic/main.go`](go/cmd/jsonic/main.go) | Thin entry: `cli.Run(os.Args[1:], cli.ReadStdin(), os.Stdout, nil)`. Holds `const VERSION` (injected by `make publish-go`). |
| [`go/cli/run.go`](go/cli/run.go) | The library package: `Run`/`runLog` (plugin/option/meta wiring, source merge, serialization) + `ReadStdin`. |
| `go/cli/args.go` | Arg parsing, dotted-path prop bags, plugin registry lookup. |
| `go/cli/registry.go` | The compiled-in plugin registry + `RegisterPlugin`/`Plugins`. |
| `go/cli/stringify.go` | A `JSON.stringify(value, replacer, space)` port (replacer whitelist, space indent, insertion-ordered keys). |
| `go/cli/help.go` | The `--help` text (mirrors the TS `help()`). |
| `go/cli/run_test.go` | Port of `ts/test/cli.test.js`. |
| `go/cli/parity_test.go` | `TestSpec` — globs and runs the shared `test/spec/*.tsv`. |
| `go/cli/stringify_test.go` | The output contract of `go/cli/stringify.go`: the ECMA-262 number table and the UTF-16 cut of a string `JSON.space`, both measured under Node. |
| `go/cli/divergence_test.go` | Runs `test/divergent.tsv` and asserts its `go` column. |
| `go/cli/testdata/foo.jsonic`, `bar.jsonic` | Go `--file` fixtures (same contents as the TS ones). |
| [`go/doc/`](go/doc/) | Diátaxis docs for the port. |
| [`rs/`](rs/) | The Rust port (crate `tabnas-jsonic-cli`, library `tabnas_jsonic_cli`, binary `jsonic`). See [`rs/AGENTS.md`](rs/AGENTS.md). |
| [`rs/src/cli.rs`](rs/src/cli.rs) | `run` / `run_with_plugins` / `capture`: the port of `run()`. The other modules are `args.rs`, `merge.rs`, `stringify.rs`, `registry.rs` and `help.rs`. |
| [`rs/src/bin/jsonic.rs`](rs/src/bin/jsonic.rs) | Thin entry: `std::env::args`, a terminal check on STDIN, `std::process::exit`. |
| [`rs/README.md`](rs/README.md) | Reader-facing docs for the port. Gated prose, and every `rust` fence is a doctest. |
| [`ci/rust/run.sh`](ci/rust/run.sh) | The Rust gate: fmt, build, tests, doctests, clippy, and a lockfile comparison. |
| [`DIVERGENCE.md`](DIVERGENCE.md) | Where a port differs from ts/, with the measurements behind each claim. |
| `test/divergent.tsv` | The executable half of that record, one column per runtime, each run by that runtime's suite. |

There is **no `ts/doc/grammar.*` and no railroad diagram** — there is no
grammar.

> **Go and Rust plugin loading differ from TS.** The TS CLI loads `-p`/`--plugin`
> modules by `require(<reference>)`; Go cannot load a module by name at
> runtime, so the Go CLI resolves plugins from a compiled-in registry
> (`go/cli/registry.go`). The standard binary pre-registers the three
> plugins already in its dependency graph — `debug`, `jsonic`, `json` —
> and custom binaries add more with `cli.RegisterPlugin` before `cli.Run`;
> the plugin tests inject the four fixture plugins as native functions.
> The `-d`/`--debug` flag uses the first-party `@tabnas/debug` Go plugin
> (`debug.Debug` + `debug.Describe`). Rust makes the same adaptation in
> `rs/src/registry.rs`, with `tabnas_jsonic_cli::register_plugin` in
> place of `cli.RegisterPlugin` and `tabnas_debug::describe` in place of
> `debug.Describe`.

## The tabnas engine dependency

Every port installs this package's `@tabnas` dependencies as published
releases, at the versions its manifests and lockfiles name: TypeScript
from the npm registry, Go from the module proxy and Rust from crates.io.
A sibling checkout is local wiring for work across repositories, never
committed. It is **not** the usual all-dev-only arrangement, because the
CLI uses tabnas packages at runtime beyond jsonic:

- `@tabnas/jsonic` is the engine wrapper the CLI parses with — a **runtime
  peer dependency** (`">=0"`).
- `@tabnas/debug` is **also a real runtime peer dependency** (`">=0"`),
  not a dev-only test dep as in the grammar repos. `src/jsonic-cli.ts`
  `import`s `Debug` at the top level and installs it when the user passes
  `--debug` / `-d`. So debug must resolve at runtime for that flag to work;
  npm 7+ installs it automatically alongside the CLI.
- `@tabnas/parser` is a devDependency only, there so the `@tabnas/jsonic`
  type imports (`import type { Plugin } from '@tabnas/jsonic'`) resolve at
  build time. The CLI never imports `@tabnas/parser` directly; at run time
  it arrives as jsonic's own peer.

jsonic and debug are declared both as peers and as devDependencies, and
parser as a devDependency alone:

```json
"peerDependencies": {
  "@tabnas/jsonic": ">=0", "@tabnas/debug": ">=0"
}
"devDependencies": {
  "@tabnas/jsonic": "*", "@tabnas/debug": "*", "@tabnas/parser": "*"
}
```

`engines.node` is `">=24"`; npm >=7 / Node >=24 auto-installs peers.
`npm install` puts the registry copies of
`@tabnas/{jsonic,debug,parser,json}` in `node_modules`, as CI does.
Where admin's `scripts/link.sh` has wired local checkouts for local work
they are symlinks into those instead, and `npm ci` or deleting
`node_modules` drops the links until `link.sh` runs again. To work against
unreleased siblings, clone `https://github.com/tabnas/{jsonic,debug,parser}`
(plus their own transitive closure) beside this repo, build their TS and
run `link.sh`. Never commit that wiring: a test passed against it says
nothing of what a consumer installs, and CI links nothing (see below).

The Go module's dependencies (`jsonic/go`, `parser/go`, `debug/go`,
`json/go`) are required at published versions in [`go/go.mod`](go/go.mod)
and fetched from the module proxy, each at its latest release. A
`go.work` one level up, written by `link.sh` for local work, points them
at local checkouts instead; it is never committed, and CI writes none.

The Rust crate takes `tabnas-parser`, `tabnas-jsonic`, `tabnas-json` and
`tabnas-debug`, and for the tests `tabnas-support`, from crates.io, each
at its latest release, in [`rs/Cargo.toml`](rs/Cargo.toml). `rs/Cargo.lock`
is committed, and `ci/rust/run.sh` runs every cargo command `--locked`.
Until 10 December 2026 the manifest took these crates by path from sibling
checkouts, which the maintainer ruled wrong that day.

There is **no `@tabnas/railroad` dependency** — there is no grammar to
diagram.

## CLI behaviour (the non-obvious bits)

`run(argv, console)` is written to be **testable in-process**: it takes
`argv` and a `console` as parameters (the bin passes `process.argv` and the
real `console`; tests pass a fake whose `log` calls are captured). Two
console hooks make the suite work without real I/O — keep them:

- **`console.test$`** — if `read_stdin` sees a **string** `console.test$`,
  it returns it as the STDIN body instead of reading `process.stdin`. Both
  fakes (`cli.test.js`'s `make_cn`, `parity.test.js`'s `runCli`) default it
  to the **empty string** — "nothing piped in", which is what the real CLI
  sees at a terminal and what the Go tests pass as their `stdin` argument.
  Keep it a string: a truthy non-string falls through to the real
  `process.stdin`, which under `node --test` never ends, so any case with
  no positional source (`--file` only, or no source at all) hangs the run
  instead of failing.
- The fake `console.log` pushes each call's args; assertions read
  `cn.d.log[0][0]`.

Other behaviour an agent should know before touching `jsonic-cli.ts`:

- **Sources merge, last-wins by precedence.** `--file` results, then
  STDIN, then positional `<source-text>` args are each `util.deep`-merged
  into `data.val`. Unknown `-`-prefixed args (e.g. `--not-an-arg`) fall
  through to `args.sources` and are parsed as source text, not errors.
- **STDIN is read whenever there are no positional sources** — including
  when `--file` supplied all the input. At a terminal that is harmless
  (`isTTY` reads as `''`), but in a non-TTY context with nothing piped in
  it blocks. Go behaves the same (`cmd/jsonic` calls `cli.ReadStdin()`
  before `cli.Run`).
- **A value-taking flag in the last position consumes nothing.**
  `jsonic a:1 -o` is a no-op, not a crash: the arg loop only takes a value
  when one follows (`aI + 1 < argv.length`), mirroring Go's
  `if i+1 < len(argv)`. Pinned by `test/spec/bad-args.tsv`.
- **`-o` / `-m` values are parsed by vanilla `Jsonic(...)`**, so
  `-o JSON.space=2` and `-o JSON.replacer=[b]` set real typed values via
  `util.prop` on dotted paths. (The code comment flags that this couples
  arg parsing to core jsonic working.)
- **`--nice` / `-n`** is sugar for `-o JSON.space=2`.
- **`--debug` / `-d`** installs `Debug` (cast `as unknown as Plugin`
  because debug is typed against the bare engine, not the jsonic wrapper),
  adds `--meta log=-1`, and prints `jsonic.debug.describe()` before the
  parse. `options.debug.get_console` is wired to the injected `console` so
  debug output is captured in tests.
- **`--plugin` / `-p`** loads a plugin by `require`. `handle_plugins`
  retries `@tabnas/<name>` for bare names, then normalizes four export
  shapes (bare function, `module.exports.default`, a named export matching
  the file basename, and the CamelCased form). The four `test/p*.js` /
  `pa-qa.js` fixtures each cover one shape — keep them in sync with that
  logic. Plugin options come from `-o plugin.<name>.<opt>=<val>`.

## What the suites pin (the conformance bar)

There is no external language spec to conform to — the bar is the CLI
contract above, and it is covered like this:

| Behaviour | Pinned by |
|---|---|
| Basic parse, multi-source merge, dotted-key merge, unknown flag as source, empty source, number formatting, source key order | `test/spec/basic.tsv` |
| `--`, `--option`/`--nice`/`--meta` long forms, `-m`, `-d` describe header | `test/spec/args.tsv` |
| `JSON.space` (number, clamped, string), `JSON.replacer` (array, scalar, numeric, nested) | `test/spec/stringify.tsv` |
| STDIN alone, `-` alias, `-` plus arguments, no source at all | `test/spec/stdin.tsv` |
| Empty/malformed `-o`, empty `-f`, value-less trailing flag | `test/spec/bad-args.tsv` |
| `-h` / `--help` | `test/spec/help.tsv` |
| `--file` (real filesystem), the four plugin export shapes, unresolvable `-p`, `-d` trace tail | `ts/test/cli.test.js`, `go/cli/run_test.go` and `rs/tests/cli_test.rs` (each in its own idiom) |
| Registry-resolved built-in plugins, `RegisterPlugin`, exit codes | `go/cli/run_test.go` and `rs/tests/cli_test.rs` |
| `JSON.stringify` parity (numbers, escaping, key order, replacer, space), measured against Node | `rs/tests/stringify_test.rs` |
| Untrusted input: deep nesting, long input, unterminated constructs, control characters, non-UTF-8 bytes | `rs/tests/untrusted_test.rs` |
| `JSON.stringify` parity in Go (ECMA-262 numbers, a `JSON.space` cut at ten UTF-16 code units), measured against Node | `go/cli/stringify_test.go` |
| The recorded divergences, and that a fixed one goes red | `ts/test/divergent.test.js`, `go/cli/divergence_test.go` and `rs/tests/divergence_test.rs`, each over its own column of `test/divergent.tsv` |
| The `ts/doc/guide.md` "Verified examples" block | `ts/test/doc-examples.test.ts` |

Anything expressible as argv (+ stdin) → first printed line belongs in
`test/spec/`, so every runtime checks it. Keep it that way.

## Build & test

From the repo root, `make build` (= `build-ts` + `build-go` + `build-rs`)
and `make test` (= `test-ts` + `test-go` + `test-rs`) do everything. Per
runtime:

```bash
(
  cd ts
  npm install            # peers auto-install; @tabnas packages come from the registry
  npm run build          # tsc --build src   (NOT "src test")
  npm test               # node --enable-source-maps --test 'test/**/*.test.js' 'test/**/*.test.ts'
  cd ../go
  go build ./... && go test ./...
  cd ../rs
  cargo test --all-targets && cargo test --doc
  cargo clippy --all-targets --all-features -- -D warnings
)
```

The Rust crate takes the engine, both grammars, the debug plugin and the
fixture runner from crates.io, at the versions the committed
`rs/Cargo.lock` records, so no other repository has to be cloned.
`bash ci/rust/run.sh` is the whole Rust gate, fmt and the MSRV pin
included, and it runs every cargo command `--locked`: it tests the
resolution the lock records, and fails rather than rewrite it.

The key difference from the grammar repos: **`build` compiles `src` only.**
The tests are **committed plain `.js`** in `test/` (plus the one shared
`doc-examples.test.ts`, which Node 24 runs directly by type-stripping) and
are executed by `node --test` — they are not compiled, so there is **no
`dist-test/`** here. `npm test` runs them against the already-built
`dist/jsonic-cli.js`, so build first. `npm run reset` does the full
`clean && npm i && build && test` cycle.

The repo-root [`Makefile`](Makefile) also carries the Go targets
(`build-go`, `test-go`, `clean-go`, `publish-go`, `tags-go`) and the Rust
ones (`build-rs`, `test-rs`, `clean-rs`, `version-rs`), all wired into
`build`, `test` and `clean`. `make clean`
is a direct `rm -rf ts/dist ts/dist-test` plus `go clean` (it does *not*
run the npm `clean` script, which would also wipe `node_modules` and the
lockfile). `make publish-ts` runs the tests then `npm publish --access
public` at the `package.json` version;
`make publish-go V=x.y.z` injects `V` into the `const VERSION` in
`go/cmd/jsonic/main.go`, commits, and tags `go/vX.Y.Z`. `make reset`
delegates to the `ts/` `reset` script and rebuilds/retests Go.

## CI

The workflows are org-standard (the old per-repo `build.yml` is gone):
`ci.yml`, `release.yml`, `github-release.yml`, `crates-release.yml`,
`rust.yml`, `docs.yml`, `notify-status.yml`, `scorecard.yml` and
`deps-gate.yml`. To change one, edit it in a reviewed pull request: session
credentials push `.github/workflows/*` (admin `DECISIONS.md` ADR-8, as
amended 2026-09-24). They still cannot push tags, so a maintainer pushes
any tag that a tag-triggered workflow needs. Mirror the change in admin
where admin keeps a copy: if admin's `rollout/workflows/` holds a
`jsonic-cli__<file>` template for it, make the same edit there, or
admin `scripts/verify.sh` reports drift and a maintainer's
`rollout/apply-workflows.sh --apply` pushes the older text back. The
two that gate and ship the package:

- [`ci.yml`](.github/workflows/ci.yml) — a thin caller of the shared
  `tabnas/.github` `polyglot-ci.yml`, with no `deps`: that reusable
  workflow clones and links no other repository, and builds and tests
  both the TS and Go sides here against the published `@tabnas` packages
  and Go modules, at the versions the manifests name, as a consumer
  installs them. Until 10 December 2026 it passed
  `deps: "parser support debug json jsonic"` and built each of those
  from its `main`.
- [`release.yml`](.github/workflows/release.yml) — publishes the npm
  package via GitHub OIDC trusted publishing, on a `workflow_dispatch`
  from `main` (the normal path; see "Releasing") or on a `ts/v*` tag that
  `admin/publish.sh` pushes. It builds against already-published
  dependency versions and does **not** re-run the suite; the gate is a
  green `ci.yml`, `deps-gate.yml` and `rust.yml` on the bump commit, which
  test against the same published versions, and which "Releasing" step 4
  has you wait for. `admin/publish.sh` checks `ci`
  only after it has published, so its check cannot stop a bad release.
  The Go module needs no publish step — the proxy serves it from the
  `go/v*` tag.

The Rust gate runs in CI: `.github/workflows/rust.yml` runs
`ci/rust/run.sh` on the MSRV toolchain, with every crate from crates.io
and no other repository cloned. A change to it goes in a reviewed pull
request like any other workflow change.

## Releasing

Publishing is **dispatch-driven and runs in CI**, never locally:
[`.github/workflows/release.yml`](.github/workflows/release.yml) publishes
`@tabnas/jsonic-cli` to npm over GitHub OIDC trusted publishing (no token,
provenance attached), and a `go/v*` tag is the Go module release —
proxy.golang.org serves it straight from the tag. A local `npm publish` goes
out over a token and bypasses OIDC entirely — do not use it for a release.

### Dispatch it; do not push the tag

**Run the workflow with `workflow_dispatch` on `main`, with the `go` input
true.** That is the path the workflow's own header calls normal, and it is
the only one an agent can take: **a session's credentials cannot push tag
refs — `git push origin ts/v…` fails with HTTP 403**, while branch pushes
from the same credentials succeed. It is a ref-type boundary, not a broken
token or a network fault. Nothing is lost by never touching a tag, because
the workflow creates both tags itself, in one atomic push, *after* npm
accepts the publish. Pushing a tag by hand is the orchestrator's path
(`admin/publish.sh`), not yours.

The steps, in order:

1. Bump all **five** version sites together — `ts/package.json`, `VERSION`
   in `ts/src/jsonic-cli.ts`, `const VERSION` in `go/cmd/jsonic/main.go`,
   `version` in `rs/Cargo.toml` (and so this crate's entry in
   `rs/Cargo.lock`) and `VERSION` in `rs/src/lib.rs`. Drift is caught by
   `ts/test/version.test.js`, `go/cmd/jsonic/version_test.go` and
   `rs/tests/version_test.rs`. `make version-rs V=x.y.z` moves the two
   Rust sites and refreshes the lock.
2. Verify against the **published** dependencies rather than your checkout.
   The release runner installs fresh from the registry; a working tree
   usually does not, so reproduce that before believing anything:

   ```bash
   (
     cd ts
     rm -f package-lock.json      # gitignored here; pins the old versions
     rm -rf node_modules
     npm install
     npm run build && npm test
   )
   ```

   **Removing the lockfile is not enough on its own.** It does not touch
   `node_modules`, and a sibling symlinked there for local work
   (`ts/node_modules/@tabnas/…` pointing at a checkout) survives it — the
   suite then passes against unreleased code while appearing to verify the
   published one. Reinstalling is the part that matters.

   A clean install covers the doc examples too.
   `ts/test/doc-examples.test.*` resolves a doc example's `require` through
   `node_modules` first, and the only tested block here, the "Verified
   examples" in `ts/doc/guide.md`, requires `@tabnas/jsonic-cli` itself,
   which resolves to this repository's `ts/`. Only a `@tabnas/*` package
   that is not installed falls back to the sibling checkout `../<x>/ts`
   (`const TABNAS = path.join(REPO, '..')`), and no example here needs one.

   **Build first.** This package's `npm test` neither has a `pretest` build
   nor builds in its `test` script, so it runs whatever is already in
   `dist/` — stale output, or nothing at all on a fresh checkout.

   On the Go side, `GOWORK=off` is necessary and **not sufficient** — it
   disables the workspace and nothing else. A `replace` carrying no version
   on the left applies to every version, so the `require` still resolves to
   the sibling directory. Assert its absence first:

   ```bash
   (
     cd go
     go mod edit -json | jq -e '.Replace == null' >/dev/null || { echo 'go.mod has a replace'; exit 1; }
     GOWORK=off go test -count=1 ./...
   )
   ```

   `-count=1` because shared fixtures live outside the Go module, so a
   changed corpus does not invalidate the test cache. The check asks `jq`,
   not `grep`: current Go leaves the `Replace` key out when there is no
   replace, where older Go printed `"Replace": null`, and `jq` reads a
   missing key as null, so the check passes on a clean `go.mod` and fails
   on a replace either way.
3. **Merge the bump through a reviewed PR.** That is the house convention —
   `CONTRIBUTING.md` squash-merges PRs and takes the title as the commit
   message — and what `release.yml`'s own header describes. A direct push to
   `main` is a recovery path, not the normal one: CI still gates it, but
   nothing reviews it, and step 5 then publishes that unreviewed commit
   immutably. If you take it, say so.
4. **Wait for `main` CI to go green on the bump commit.** The release
   workflow **has no test step** — it reads `main`, builds against
   already-published dependencies, publishes and tags. `ci.yml`,
   `deps-gate.yml` and `rust.yml` on the bump commit are the only gates
   there are: the bump touches `rs/`, so the Rust gate runs on it too. An
   npm version is immutable, and a Go module tag is worse: proxy.golang.org
   caches module versions permanently, so a `go/vX.Y.Z` naming the wrong
   commit cannot be moved, only superseded.
5. **Record the release commit, then dispatch.** The confirmation
   below compares each tag against the commit you released, and a run
   that publishes and then fails to tag can be followed by `main`
   moving — so capture it *before* the dispatch, and read it from the
   remote rather than a local ref that may be stale:

   ```bash
   REL=$(git ls-remote origin refs/heads/main | cut -f1)
   ```

   Then dispatch `release.yml` on `main` with `go: true`.

   Keep that SHA. If a later run has to repair this release, the comparison
   must still be against the commit npm actually served — re-reading `main`
   at repair time gives you whatever it has become, which is exactly the
   value the faulty anchor would also produce, so the check would agree with
   itself and pass. If you no longer have it, recover it from the original
   run: the `head_sha` of that `release.yml` run is the commit it published.
6. Confirm — and make the check **fail**, not merely print:

   ```bash
   V=x.y.z
   npm view @tabnas/jsonic-cli@$V version
   GH=$(npm view @tabnas/jsonic-cli@$V gitHead)
   [ -n "$GH" ] || { echo "npm records no gitHead for $V"; exit 1; }
   for T in "ts/v$V" "go/v$V"; do
     S=$(git ls-remote origin "refs/tags/$T" | cut -f1)
     [ -n "$S" ] || { echo "missing tag $T"; exit 1; }
     [ "$S" = "$GH" ] || { echo "$T is $S, but npm shipped $GH"; exit 1; }
   done
   [ "$GH" = "$REL" ] || { echo "shipped $GH, not the $REL you cleared"; exit 1; }
   ```

   Counting the refs is not enough either. `grep v$V` exits 0 when *either*
   ref matches; a bare `wc -l` prints the count and exits 0 regardless; and
   even `[ "$n" = 2 ]` passes in the case this section warns about, because an
   anchor fallback writes *both* tags on a commit npm never served — and two
   wrong tags count as two. Comparing each tag against the commit you
   released is what catches that.

   The refs carry the commit directly: `release.yml` creates them with
   `git tag "$T" "$ANCHOR"`, so they are lightweight and there is no `^{}`
   to peel.

   `$REL` is deliberately not what the tags are measured against. It is
   your record of what you meant to release, and a repair can make the
   tags agree with it while npm serves something else: publish from A,
   lose the atomic tag push, re-capture `main` at B, and the repair tags
   B — so a `$REL`-only loop passes while the registry still serves A.
   `gitHead` is npm's own record of the commit the tarball was built from,
   so that is what the tags are checked against, and `$REL` is checked
   separately, as the CI question it actually is.

   When the script exits nonzero, the line that failed says what to do. A
   tag that is not `$GH` is wrong, and the two are not equally
   recoverable. A wrong `ts/v$V` simply moves: npm resolves from the
   registry, so the tag is a signpost and nothing reads it. A wrong
   `go/v$V` does not. `proxy.golang.org` caches a module version's content
   immutably, so once anything has fetched `v$V` that content is what
   consumers get for good, and a corrected tag only makes Git and the
   proxy disagree — and you cannot find out whether it has been fetched
   without causing it, because asking the proxy is itself a fetch. Leave
   that tag where it is and release the next patch from the right commit,
   carrying `retract v$V` in its `go/go.mod`: the cached content stays,
   but `go get` stops selecting the bad version and reports it as
   retracted.

   The last line is a different failure. The tags are honest and `$REL` is
   the stale capture — `main` moved before the run checked out — but what
   shipped is then a commit you never cleared CI on, and `release.yml`
   runs no tests of its own. Confirm `$GH` is green on `main` before
   calling the release good.

   **The dispatch also creates the GitHub Release (admin ADR-19).** Once
   the tags are on the remote, `release.yml` calls
   `.github/workflows/github-release.yml`, which creates a notes-only
   Release on `go/v$V` (on `ts/v$V` where there is no Go module). The release
   is done when that Release is published. If the `github-release` job
   failed after npm and Go had shipped, fix the cause, then dispatch
   `github-release.yml` on `main` with the tag: it creates the Release if it
   is missing and leaves an existing one alone. `release.yml` itself cannot
   do this, because it refuses a re-dispatch once every tag exists.

### When a dispatch dies half-way

The workflow fails closed on a dispatch from any ref but `main`, and when
every tag it would create already exists (the "you forgot to bump" signal).
It fails *open* on an already-published npm version, so a run that published
and then died before tagging can be re-dispatched — **but only while `main`
still points at the release commit.**

That caveat is the sharp edge. The repair logic anchors new tags to an
*existing* tag. If the run published to npm and died before the atomic push,
neither tag exists to supply that anchor — so if `main` has moved on, the
anchor falls back to the new `HEAD` while the publish step skips the version
already on npm. Both tags then land on a commit that is not the one npm
serves, and for the Go module that is permanent. In that state, recover the
original SHA and tag it by hand, or bump to the next patch. Do not just
re-dispatch.

### Never commit the local wiring

Testing against unreleased siblings means symlinked `node_modules`,
`replace` directives, a workspace and a Cargo `path`. None of it may reach
a commit, and `git add -A` is how it does:

- `go mod edit -replace …=/abs/path` — CI reports it as `replacement
  directory /… does not exist`.
- **`go.sum`, after the replace comes out.** A `replace` makes the sibling's
  sums unused, so `go mod tidy` drops them; reverting `go.mod` alone then
  leaves `missing go.sum entry` — a *different* error on the commit meant to
  fix the first one. Revert both, and diff them against the last release
  commit.
- **A `go.work` belongs outside every repo**, one level up. Be precise about
  what it does and does not check: it still consults the `go.sum` files of
  its member modules and writes any missing sums to `go.work.sum`. What it
  skips is validating the *declared version* of a module it replaces with a
  local one — which is exactly the part that hides a bad dependency bump,
  and why the `GOWORK=off` run above exists.
- Scratch files — anything written to measure something.

Stage deliberately (`git add <path>`) and read `git status --short` before
every commit. This bites hardest on a PR whose CI is *expected* red for a
known dependency: a fresh breakage hides inside the expected failure.

### `make publish-ts` and `make publish-go` are not the release path

They predate `release.yml`. Read what each actually does before using
either:

- `publish-ts` runs a local `npm publish`, which goes out over a token and
  bypasses the OIDC trusted publishing the workflow uses.
- `publish-go V=x.y.z` breaks the version invariant: it `sed`s and stages
  **only** `go/cmd/jsonic/main.go`, leaving `ts/package.json` and `VERSION`
  in `ts/src/jsonic-cli.ts` on the previous version — the exact state the
  version tests exist to reject. Its `test-go` prerequisite also runs
  *before* the `sed`, so what it verifies is not what it tags.

They stay in the Makefile because removing them is a separate change.

## Agent tooling

An agent working in this repository does not have to drive it by hand. The
org ships two things that already understand these grammars:

- **[`@tabnas/mcp`](https://github.com/tabnas/mcp)** — an MCP server (stdio)
  and the unified `tabnas` CLI: parse, validate and inspect any tabnas
  format, this one included.
- **[`tabnas/skills`](https://github.com/tabnas/skills)** — Agent Skills for
  working on tabnas grammars and plugins.

Prefer them over ad-hoc scripts when exploring a grammar or checking a parse
result.

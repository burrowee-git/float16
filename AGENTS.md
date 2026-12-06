# AGENTS.md - float16 (Burrowee fork)

## What this is

`github.com/burrowee-git/float16` is a public fork of
[`x448/float16`](https://github.com/x448/float16) at v0.8.4. It exists so the
Burrowee cbor fork can depend on a module under the `burrowee-git` path. The
only change from upstream is the module path (in `go.mod`, the two `_test.go`
imports and the README's install and import lines), a README line naming the
fork, and this manual.

- gh.account: `burrowee-git` (never bare `gh`; use the account-scoped wrapper).
- Branches: `main` (cut origin) and `dev` (integration); project branches cut
  from `dev`.

## Fork rules

- **Upstream comments and `LICENSE` stay.** Registry `Comments: keep`: the
  comment strip never runs here, and no new comments are added to Go source.
- **Keep the diff against upstream minimal.** Anything beyond the path rename
  needs a project that names it.
- **Tags:** upstream tags are never imported. The fork's series is
  `v0.8.4-burrowee.N`, from `.1`, cut by the main session on the land's merge
  commit. A newer upstream base starts a new series named for it.
- **Never force-push a pushed project branch:** downstream modules pin its
  head's pseudo-version before the land.

## Tests

Upstream's own tests in `float16_test.go` (package `float16`); benchmarks are
not run. Never `go test` on the macOS workstation: run them on the dev box with
`dev-test run --feature <feature dir>`, and on the CI box with `ci-test` (no
`ci/run-tests.sh` ships here). Short mode covers a 229-input subset; the full
run checks all 2^32 float32 inputs and takes minutes.

## Files

- `float16.go`: the `Float16` type and conversions.
- `float16_test.go`: upstream unit tests.
- `float16_bench_test.go`: upstream benchmarks.

# Contributing to GoCake

Thank you for helping improve GoCake. All repositories under `gocake-dev` follow an issue-first, test-verified engineering workflow.

## Two-Repo Boundary Rule

Before opening a PR, make sure your change belongs in the right repository:

- **`gocake-dev/gocake`** (core framework): Keep core lean, domain-agnostic, and free of SaaS or business-vertical bloat. Changes here should provide general-purpose framework primitives (`orm`, `scaffold`, `authentication`, `authorization`, `jobs`, `mailer`, `realtime`, `cakehttp`, `deploy`, CLI tooling).
- **`gocake-dev/gocake-saas`** (downstream starter & plugin reference): Put multi-tenant SaaS flows, product kits, and extractable `core.Plugin` verticals (`auth`, `tenancy`, `billing`, `activity`, `admin`) here or in separate downstream Go modules that import `github.com/gocake-dev/gocake`.

## Issue-First PR Workflow

1. **Start with an issue**: For bugs, feature proposals, or non-trivial changes, open or claim an issue first so design and scope align before code is written.
2. **Keep changes focused**: One coherent change per pull request, linking the issue with `Closes #<number>`.
3. **Avoid re-inventing primitives**: Reuse existing GoCake abstractions (`*scaffold.Scaffold[E]`, `authentication` presets, `jobs`, `mailer`, `realtime.Hub`, `core.BasePlugin`) rather than introducing duplicate plumbing.
4. **Update docs when public APIs change**: Update the relevant guide/compiled sample in `gocake/docs/` and verify `docscheck` + `llms.txt`.

## Required Verification Gates

Pull requests must pass the repository CI checks cleanly before merge:

```bash
# Formatting, build, vet, lint & vulnerability scan
gofmt -l .
go build ./...
go vet ./...
golangci-lint run ./...
go run golang.org/x/vuln/cmd/govulncheck@latest ./...

# Race-enabled tests across supported dialects (SQLite, PostgreSQL, MySQL/MariaDB)
go test -race -count=1 ./...
```

Repository-specific checks:

- **`gocake-dev/gocake`**: Run acceptance tests (`go -C acceptance test -count=1 ./...`) and, when public APIs or docs change, run `docscheck` (`samples`, `packages`, `pages`, `llms`, `links`) and `hugo -s docs`. Set `GOCAKE_TEST_POSTGRES_URL` and `GOCAKE_TEST_MYSQL_URL` to verify all 3 SQL dialects locally.
- **`gocake-dev/gocake-saas`**: Run `./scripts/check-boundaries.sh` to enforce vendored JS SHA-256 checksums and zero cross-plugin/internal imports.

## Security & Code of Conduct

- Never file security vulnerabilities as public issues; follow [`SECURITY.md`](SECURITY.md).
- Participation in all `gocake-dev` repositories is governed by [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

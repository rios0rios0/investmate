# Copilot Instructions for InvestMate

## Project Overview

InvestMate is a Go CLI application that fetches, processes, and displays ETF (Exchange-Traded Fund)
financial data. It retrieves dividend cash amounts and average closing prices from external sources,
calculates dividend yields per year, and renders the results as a colour-coded ASCII table in the
terminal.

## Repository Structure

```
investmate/
├── cmd/
│   ├── main.go              # Entry point: orchestrates ETF processing and table rendering
│   └── main_test.go         # Tests for main-package functions
├── internal/
│   ├── domain/
│   │   ├── entities/
│   │   │   ├── etf.go       # ETF struct and all calculation/formatting methods
│   │   │   └── etf_test.go  # Unit tests for entity logic
│   │   └── repositories/    # Port interfaces (DividendsRepository, PricesRepository)
│   └── infrastructure/
│       └── repositories/
│           ├── nasdaq/      # NASDAQ REST API adapters (shared APIClient, dividends + closing prices)
│           ├── statusinvest/# StatusInvest web-crawler adapter (dividends, currently unused)
│           └── historyorg/  # History.org crawler adapter (currently unused)
├── .github/
│   └── workflows/
│       └── default.yaml     # CI/CD pipeline (delegates to shared reusable workflow)
├── go.mod / go.sum          # Go module definition and checksums
├── CHANGELOG.md             # Keep a Changelog format with semantic versioning
├── CONTRIBUTING.md          # Development prerequisites and workflow
└── README.md                # Project description and feature overview
```

## Technology Stack & Dependencies

| Dependency | Purpose |
|---|---|
| `github.com/gocolly/colly/v2` | HTML scraping framework |
| `github.com/olekukonko/tablewriter` | Renders ASCII tables with colour support |
| `github.com/sirupsen/logrus` | Structured, levelled logging |
| `github.com/stretchr/testify` | Test assertions (`assert`) and test suites (`suite`) |

Go version: the `go` directive in `go.mod`.

## Architecture & Design Patterns

- **Clean Architecture** with a domain layer (`internal/domain`) and infrastructure layer
  (`internal/infrastructure`). Domain entities have no external dependencies.
- **Repository pattern** — each data source is encapsulated behind its own repository struct. New
  sources can be added under `internal/infrastructure/repositories/` without touching domain code.
- The `cmd/main.go` orchestration layer wires repositories to domain entities and drives rendering.

## Build, Test, Lint & Run Commands

```bash
# Install / tidy dependencies
go mod download
go mod tidy

# Run the application (fetches live data from NASDAQ)
go run ./cmd/main.go

# Build a binary
go build -o bin/investmate ./cmd/main.go

# Run all tests
go test ./...

# Run tests with race detector
go test -race ./...

# Run tests with coverage report
go test -coverprofile=coverage.out ./...
go tool cover -func coverage.out

# Lint (shared pipelines target; do not call golangci-lint directly)
make lint
```

`make lint` and `make sast` are pulled in from the
[rios0rios0/pipelines](https://github.com/rios0rios0/pipelines) checkout at
`$(HOME)/Development/github.com/rios0rios0/pipelines`; set `SCRIPTS_DIR=<path>` if it lives
elsewhere.

> **Timings:** `go test ./...` runs offline (adapter tests use `httptest` servers) and completes in
> under 30 seconds on a standard machine. `go build` completes in under 10 seconds.

## CI/CD Pipeline

CI is defined in `.github/workflows/default.yaml` and delegates entirely to the shared reusable
workflow at `rios0rios0/pipelines/.github/workflows/go-binary.yaml@main`. The pipeline runs on:

- every push to `main`
- every tag push
- every pull request targeting `main`
- manual `workflow_dispatch`

The pipeline produces a binary named `investmate` and publishes releases automatically on tagged
commits. SonarCloud is used for static analysis and coverage reporting.

## Coding Conventions

- Package names are lowercase, single words (e.g. `nasdaq`, `entities`).
- Exported identifiers use PascalCase; unexported identifiers use camelCase.
- Error wrapping: use `fmt.Errorf("context: %w", err)`.
- Logging: use `logrus` with structured fields (`logger.WithError(err).Errorf(...)`).
- Tests follow **Arrange / Act / Assert** (`// given`, `// when`, `// then` comments) and use
  `t.Parallel()` at both the parent and sub-test levels. Exception: `TestETFTestSuite` subtests
  run sequentially because `SetupTest` resets shared suite state.
- Test functions are named `Test<Type>_<Method>` (`TestAPIClient_FetchJSON`), or
  `Test<Package>_<Function>` for package-level functions (`TestMain_ProcessETF`), with
  descriptive sub-test names in the form `"should … when …"`.
- Exported constants use PascalCase (e.g. `YearsToFetch`, `PercentageMultiplier`); unexported use camelCase (e.g. `targetYieldPercentage`).
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/) and the project's
  [Git Flow guide](https://github.com/rios0rios0/guide/wiki/Git-Flow).

## Configuration

Two compile-time constants in `cmd/main.go` control behaviour:

```go
const (
    YearsToFetch          = 5 // How many years of historical data to display (table columns)
    targetYieldPercentage = 9 // Minimum dividend yield coloured green; below is coloured red
)
```

The NASDAQ price fetch window is a separate constant, `YearsToFetch` in
`internal/infrastructure/repositories/nasdaq/api_prices_repository.go`; keep the two in step.

The list of ETFs to process is defined as a slice in `main()`:

```go
etfNames := []string{
    "SPY", "QQQ", "SCHD", "YYY", "GLD",
    "HYGW", "RIET", "SDIV", "SVOL", "XYLD",
}
```

## Development Workflow

1. Fork the repository and create a feature branch: `git checkout -b feat/my-change`
2. Install dependencies: `go mod download`
3. Make changes; add or update tests under the same package as the code being changed.
4. Run `go test ./...` to verify all tests pass.
5. Run `make lint` to check for lint issues.
6. Commit using Conventional Commits and open a pull request against `main`.

## Common Tasks

| Task | Command |
|---|---|
| Add a new ETF source | Create a new package under `internal/infrastructure/repositories/`, implement `ListDividendsByETF` and/or `ListClosingPricesByETF`, then wire it in `cmd/main.go` |
| Add a new ETF ticker | Append its symbol to `etfNames` in `cmd/main.go` |
| Increase historical range | Change `YearsToFetch` in both `cmd/main.go` (table columns) and `internal/infrastructure/repositories/nasdaq/api_prices_repository.go` (price fetch window) |
| Check SAST findings | Run `make sast` (delegates to the shared pipelines repo) |

## Troubleshooting

- **Empty data for an ETF** — the NASDAQ API blocks requests without a browser-like `User-Agent`.
  The repository sets one explicitly; verify it has not changed upstream.
- **Build errors after `go mod tidy`** — ensure your local Go toolchain is at least the `go` directive
  in `go.mod`.
- **Table colours not showing** — some terminals do not support ANSI colour codes; run in a
  terminal that does (e.g. `bash`, `zsh`, Windows Terminal).

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->

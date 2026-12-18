# Turso Dependency Upgrades

## Module layout and current release

- The root library and `example/` are separate Go modules. Root `go test ./...` does not cover the example module.
- Both modules now pin `turso.tech/database/tursogo v0.8.4` and `github.com/tursodatabase/turso-go-platform-libs v0.8.4`. Dependabot bumps only the root module, so every Turso PR also needs `go mod tidy` in `example/`; without it, building the example fails with `go: updates to go.mod needed`.
- `go list -m -json <module>@latest` verified v0.8.4 as the latest published SDK release on 2026-12-17. Recheck rather than assuming this remains the latest.
- The example's `replace github.com/sectionco/activeso/v2 => ..` uses the parent working tree, regardless of the ActiveSo version in its require directive. Updating Turso does not require publishing or incrementing ActiveSo's version.

## Verified compatibility

`activeso.OpenSync` (see `../turso-sync/SKILL.md`) builds against v0.8.4 with its sync API (`NewTursoSyncDb`, `Connect`, `Pull`, `Push`, `Stats`); recheck those signatures on every SDK upgrade. No application API migration was necessary. The root library keeps its Go 1.24.0 directive and the example keeps Go 1.25.0; this dependency upgrade did not require changing either.

Root coverage lives in `model_test.go` (lifecycle, timestamps, unique-violation mapping, `Verify`, structural checks). See `../timestamp-replay/SKILL.md` and `../schema-verification/SKILL.md`. In the example module, `TestExampleDatabaseLifecycle` uses a temporary local Turso database to verify the example's own DDL, `Verify`, Create, Find, bound Save/Delete, and timestamp population/preservation. Rendering tests cover the user-management page.

These checks verify local engine compatibility, not a remote Push/Pull cycle or every supported native platform.

## CI

`.github/workflows/go.yml` runs on every pull request and push to `main`, as a matrix of both modules (`.` and `example/`) on `ubuntu-latest` and `macos-latest`. Each job installs the Go version from that module's own `go.mod` (`go-version-file`), then runs `gofmt -l .`, `go mod tidy -diff`, `go mod verify`, `go vet ./...`, and `go test ./...`; the example job also runs `go build -o /dev/null .` without starting the server. `go mod tidy -diff` exits non-zero and prints the needed change without modifying files, so a Dependabot tursogo bump that leaves `example/go.mod` stale fails the `example` jobs with an explicit "not tidy" error. The workflow uses no secrets, so `TestSyncAgainstTursoCloud` skips there; local in-process Turso tests run on both Linux (amd64) and macOS (arm64) runners via the platform libs.

## Upgrade workflow

1. Verify the published SDK release with `go list -m -json turso.tech/database/tursogo@latest` and inspect its required native platform-library version. Keep the platform binaries aligned with the SDK, rather than independently upgrading mismatched versions.
2. Run `go get turso.tech/database/tursogo@<verified-version>` and `go mod tidy` in the root module first, then separately in `example/`.
3. Review both modules' `go.mod` and `go.sum` changes for unrelated upgrades.
4. Run `go test ./...`, `go vet ./...`, and `go mod verify` in each module; build the example without launching its server (for example `go -C example build -o /dev/null .` on macOS).
5. Push and let CI confirm (see below); a red `go mod tidy` step on a Dependabot PR means step 2 was skipped for `example/`.
6. Use temporary test databases. Do not run the example against its existing database files merely to check an SDK upgrade. Never open a live synced replica with a plain non-sync connection or SQLite.

No protected `types` files, shell scripts, or `AGENTS.md` files need modification for this workflow.

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

wAthena rebuilds rAthena (a Ragnarok Online server) as Go services, Lua scripting, a TypeScript browser client, mods and procedurally generated worlds. The plan and the decisions already made are in `docs/strategy.md` and `docs/decisions/`.

## Commands

The repository has no CI (decision 0026). `scripts/check.sh` is the check.

```text
scripts/check.sh quick           vet, unit and lint: before each commit
scripts/check.sh quick client    the same, plus the client's checks
scripts/check.sh                 the default steps: before a push or a review
scripts/check.sh lint unit       only the steps named
```

The header of `scripts/check.sh` lists every step and the tool versions.

- One Go test: `go test ./server/zone -run TestName`. Add `-tags procedural` for code in `shared/gen` or code that imports it.
- Integration tests of `server/store`, `server/account` and `server/admin` need `WATHENA_TEST_DATABASE_URL` pointing at PostgreSQL 18. Without it they skip. `check.sh` starts a `postgres:18` container when Docker runs.
- This machine has 8 GB of RAM. `server/zone`, `tools/modkit` and `tools/convert` each load the full game data, so run Go tests with `-p 1 -parallel 2`, as `check.sh` does by default. With Go's defaults they swap or get killed.
- Client (in `client/`, pnpm): `pnpm check` (tsc), `pnpm lint` (oxlint), `pnpm format` (oxfmt), `pnpm test` (vitest), `pnpm build`. One test: `pnpm vitest run src/path/file.test.ts`.
- Dev server: `go run ./server/cmd/waserver --assets /path/to/build --map prontera --dev`, and `WATHENA_ASSETS=http://127.0.0.1:8300/assets pnpm dev` in `client/`. See server/README.md, "Development server".
- The `waserver` build needs a C compiler, because Lua runs through cgo. With `CGO_ENABLED=0` it runs Lua in wazero, which is slower.

## Generated files

Commit generated code, and regenerate it after a rebase on main. `check.sh` fails when it differs.

- Protocol: `cd schema && go run github.com/bufbuild/buf/cmd/buf@<version> generate` writes `schema/gen` and `client/src/gen`. The version is `buf_version` in `scripts/check.sh`.
- SQL: add a numbered goose migration in `server/store/migrations`, queries in `server/store/queries`, then `cd server/store && go run github.com/sqlc-dev/sqlc/cmd/sqlc@v1.31.1 generate` into `server/store/db`. Game code runs only sqlc queries. `scripts/sqlcheck.sh` rejects `fmt.Sprintf` and raw query calls.
- `docs/generated/*.md` are converter coverage reports and the Lua API reference, checked by tests such as `TestReportsCurrent`. Write them with `wactl convert ... --report` (tools/convert/README.md).
- `go generate ./reference/rathena` makes the gzipped extracts.

## Architecture

- `server/` holds the Go services. `cmd/waserver` is the all-in-one binary: web client, assets, account pages, and a world of zones over WebSocket.
  - `gateway`: the WebSocket protocol (docs/proposals/0001-protocol.md), sessions, rate limits, and routing of commands to the player's zone.
  - `world`: runs many zones in one process, one goroutine per map, and moves characters between them.
  - `zone`: one map, simulated in 50 ms ticks. It owns that map's players, monsters, items on the ground, warps and visibility.
  - Game rules are ports of rAthena functions, named after them in comments and READMEs: `battle`, `status`, `statuschange`, `item`, `progression` and others.
  - `store`: PostgreSQL persistence through goose and sqlc, with save workers and transfer commits that write item and zeny logs.
- `shared/` is Go compiled to WebAssembly (TinyGo) for the client as well: pathfinding and the map generator (`shared/gen`, build tag `procedural`).
- `internal/` holds Go packages shared by the server and tools. `internal/script` is the Lua runtime. `internal/testrace` has `SkipUnderRace`.
- `mods/core/` is the core mod: rulesets, converted scripts and game data as YAML and Lua. Mods use only the public Lua API, documented in `docs/generated/lua-api.md`.
- `tools/convert` converts rAthena scripts and data into core's YAML and Lua. `tools/wactl` is the CLI for worlds, mods, maps and assets.
- `reference/rathena/` holds data recorded from rAthena per mode (`extracts/renewal`, `extracts/pre-renewal`). Parity tests check game formulas against it.
- `client/` is the TypeScript web client: Vite, three.js and protobuf-es.
- `e2e/` holds bot tests against a real server.

Each folder's README.md is the detailed reference. server/README.md documents every package and system.

## Rules

- Commits follow Conventional Commits and carry `Signed-off-by` (`git commit -s`).
- Changes to the protocol, the public Lua API, the map format, the seed specification or the database schema need a design proposal in `docs/proposals` first.
- Record what you build in a numbered decision record under `docs/decisions`. Do not add progress paragraphs to `docs/strategy.md`.
- Game formulas must match `reference/rathena` for the ruleset they implement, in both renewal and pre-renewal.
- A heavy test on one goroutine, such as a parity or golden test, calls `testrace.SkipUnderRace`. A test that starts goroutines must not call it (decision 0022).
- Roadmap work follows `docs/roadmaps/v0.2-parity/CLAUDE.md`. That folder is the only place that tracks status.
- Run one build or test worker at a time. Builds can use more than 20 GB of disk.

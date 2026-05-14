# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install        # install dependencies
npm run build      # compile TypeScript via tsup → dist/
npm test           # run all tests with vitest
npm run test:watch # vitest in watch mode
npm run dev        # tsup in watch mode (incremental rebuild)
```

Run a single test file:
```bash
npx vitest run test/core/project-loader.test.ts
```

Run tests matching a name pattern:
```bash
npx vitest run -t "snapshot"
```

The build produces three entry points (`dist/cli.js`, `dist/index.js`, `dist/mcp.js`) as ESM. TypeScript is compiled with `strict: true` and `noUncheckedIndexedAccess: true`.

## Architecture

Storybloq is a project-memory tool for AI coding sessions. It stores tickets, issues, notes, lessons, and handovers as JSON/markdown files under `.story/` inside a project repo, and exposes that data via a CLI, an MCP server, and a `/story` Claude Code skill.

### Source layout

```
src/
  models/       — Zod schemas and TypeScript types (Ticket, Issue, Note, Lesson, Roadmap, Config)
  core/         — pure business logic: loading, writing, querying, formatting
  cli/          — yargs CLI, one file per command group under cli/commands/
  mcp/          — MCP server (43 tools) that imports core/ directly (no subprocess)
  autonomous/   — autonomous workflow state machine, stages, review lenses, session health
  channel/      — Mac↔iOS companion protocol (WebSocket message types, permission relay)
  skill/        — markdown files shipped as the /story Claude Code skill
```

### Data flow

All reads go through `loadProject(root)` in `src/core/project-loader.ts`, which walks `.story/`, parses every file with Zod, assembles a `ProjectState`, and returns `{ state, warnings }`. Corrupt individual files produce warnings rather than errors (except `config.json` and `roadmap.json`, which are fatal).

All writes go through `withProjectLock` / `runTransaction` (backed by `proper-lockfile`). Every write is: Zod parse → `guardPath` (path traversal check) → `atomicWrite` (write to `.tmp`, then `rename`). Never write `.story/` files directly outside these primitives.

`ProjectState` (`src/core/project-state.ts`) is an immutable derived-data container built eagerly from the raw arrays. Key invariants:
- **Umbrella tickets** are detected dynamically: any ticket referenced as `parentTicket` by another is an umbrella. Umbrella status is never stored — it is always derived from descendant leaf tickets.
- **Phase status** is derived solely from leaf tickets. Never read a phase's stored status to determine completeness.
- Ticket IDs follow `T-\d+[a-z]?`, issue IDs `ISS-\d+`, note IDs `N-\d+`, lesson IDs `L-\d+`.

### Autonomous mode

`src/autonomous/` implements a workflow state machine that drives Claude through a ticket lifecycle. The pipeline is:

```
INIT → PICK_TICKET → PLAN → PLAN_REVIEW → WRITE_TESTS → IMPLEMENT → TEST →
CODE_REVIEW → VERIFY → BUILD → FINALIZE → COMPLETE → HANDOVER → SESSION_END
```

Allowed transitions are declared in `src/autonomous/stages/types.ts` (`TRANSITIONS` table). Each stage in `src/autonomous/stages/` implements `WorkflowStage` with `enter()` (returns instruction for Claude) and `report()` (returns next `StageAdvance`). The `guide.ts` tool is the MCP entrypoint — it dispatches `enter` or `report` calls to the active stage via `StageContext`.

`StageContext` is a class, not a plain object. `ctx.state` is a getter that always returns the latest state after any `writeState()` call; use it rather than capturing the state upfront to avoid stale snapshots.

Sessions are stored as directories under `.story/sessions/<id>/` with a `state.json` and an `events.log`. The liveness subsystem (`liveness.ts`, `orphan-detector.ts`) detects stalled sessions. The status writer (`status-writer.ts`) emits a `.story/status.json` watched by the Mac app.

### MCP server

`src/mcp/tools.ts` registers 43 tools against `@modelcontextprotocol/sdk`. Read tools share a pipeline: `loadProject(root) → build CommandContext → call handler → format result`. Write tools acquire the project lock via `runTransaction`. Project root is auto-discovered by walking up from `process.cwd()` to the nearest `.story/` ancestor.

MCP liveness uses a 30-second session cache to avoid O(n) directory scans on every call — cache is in module scope in `tools.ts`.

### CLI

`src/cli/index.ts` is the yargs entry point. Commands are registered via `src/cli/register.ts` and resolved from `src/cli/commands/`. The helpers in `src/cli/helpers.ts` provide `CliValidationError` and shared argument validation. All commands accept `--format json|md`.

### Testing

Tests mirror the source tree under `test/`. Test utilities:
- `test/helpers.ts` — `fixturesDir`, `readJson`
- `test/core/test-factories.ts` — `makeTicket`, `makeIssue`, `makeNote`, etc.
- `test/fixtures/valid/basic/` — a minimal well-formed `.story/` project for integration tests
- `test/fixtures/invalid/` — malformed JSON and schema-invalid fixtures

Autonomous-mode tests (`test/autonomous/`) frequently use temporary directories and real session state. The `_sidecar-cleanup.ts` helper tears down any leaked sidecars.

### Key conventions

- **JSON serialization**: use `serializeJSON` / `sortKeysDeep` from `project-loader.ts` to guarantee deterministic key order before writing any `.story/` file.
- **ID allocation**: use `nextTicketID`, `nextIssueID`, `nextNoteID` from `core/id-allocation.ts` — never hand-pick IDs.
- **Path safety**: all write paths must pass through `guardPath` to prevent traversal outside `.story/`.
- **Recipe system**: `src/autonomous/recipes/coding.json` defines the default pipeline and per-stage config. Projects can override values in `.story/config.json` under a `recipes` key.

# Architecture

Status: describes the implemented `0.1.0-m1` shadow gate (2026-11-27). The
target platform — exchange adapters, paper/live execution, OMS, agents, desktop,
web and mobile clients — is specified in [`spec/01-architecture.md`](spec/01-architecture.md)
and the ADRs under [`adr/`](adr/). This document separates what exists
from what is designed.

## 1. Purpose and scope

LV24 Vending is a local shadow gate for trading signals. It accepts an entry
signal, asks a decision model for a second opinion, records the verdict in a
hash-chained journal, labels the entry from closed candles, and reports whether
filtering the signal would have helped or hurt.

It does **not**:

- place, amend or cancel an order; there is no OMS and no exchange execution
  path in this release;
- run `live`; config validation rejects it. `paper` and `sandbox` are accepted
  by the config but have no execution engine behind them yet;
- run agents, strategies or backtests; those are target-platform features;
- ship desktop, web or mobile clients, or a TradingView webhook adapter.

The product claim is deliberately narrow: a shadow evaluation of the signals it
actually saw, with explicit G1 evidence and no profit forecast.

## 2. System context

![Gate flow](architecture/01-gate-flow.png)

*Source: [01-gate-flow.mmd](architecture/01-gate-flow.mmd).*

Actors:

- **Signal source** — an external bot (for example Freqtrade), a manual `curl`,
  or the optional built-in `signals.trend` source (EMA fast/slow on closed
  candles). All of them produce the same `gate.request`.
- **Decision provider** — `decision-drex` (Drex or Jev profile), called with the
  owner's key (BYOK) over HTTPS. It is advisory; the gate policy decides.
- **Candle provider** — `marketdata-binance` reads public Spot klines. It is
  used for labels, the trend source and `doctor`, never for execution.
- **Operator** — runs `vend serve`, watches `vend status` and reads
  `vend gate report`; the optional Telegram notifier sends sanitized events.

Trust boundaries: the HTTP API is loopback-only and bearer-token guarded; the
provider key is read from `VENDING_SECRET_*` and never persisted by the core;
the journal is local and append-only.

## 3. Runtime components

| Component | Responsibility | Entry file | Transport / store |
|---|---|---|---|
| `core/cmd/vend` | Composition root, version stamp, process wiring | `core/cmd/vend/main.go` | process |
| `core/internal/cli` | `version`, `init`, `demo`, `config`, `doctor`, `gate`, `journal`, `serve`, `outcomes`, `signals`, `status` | `core/internal/cli/cli.go` | stdout/stderr |
| `core/internal/api` | Loopback HTTP: `GET /healthz`, `POST /v1/gate`; bearer token, body cap, concurrency cap | `core/internal/api/api.go` | `127.0.0.1:8420` |
| `core/internal/app/gateflow` | One gated decision: validation, idempotency, provider call, journal events, optional arena | `core/internal/app/gateflow/flow.go` | journal |
| `core/internal/gate` | Deterministic gate-v1 policy over the four answers | `core/internal/gate/gate.go` | pure |
| `core/internal/app/shadow` | Background loop: label, scan for signals, evaluate, notify, status file | `core/internal/app/shadow/shadow.go` | `shadow-status.json` |
| `core/internal/app/outcome` | Labels entries from closed candles; no look-ahead | `core/internal/app/outcome/labeler.go` | journal |
| `core/internal/app/report` | Report builder, G1 progress, calibration and bootstrap | `core/internal/app/report/report.go` | journal (read) |
| `core/internal/journal` | Canonical JSON, `prevHash`, SHA-256 sealing and verification | `core/internal/journal/journal.go` | pure |
| `core/internal/store/sqlite` | Journal adapter and embedded migrations (`001`, `002`) | `core/internal/store/sqlite/store.go` | SQLite, WAL |
| `core/domain` | `Decimal`, gate models, events, outcomes, reports, errors | `core/domain/` | pure |
| `core/ports` | `Decision`, `CandleProvider`, `Journal`, `Notifier`, descriptors | `core/ports/ports.go` | interfaces |
| `providers/decision-drex` | Drex/Jev decision provider | `providers/decision-drex/provider.go` | HTTPS |
| `providers/marketdata-binance` | Public Spot klines | `providers/marketdata-binance/provider.go` | HTTPS |
| `providers/notify-telegram` | Sanitized Telegram notifications | `providers/notify-telegram/provider.go` | Telegram Bot API |
| `contracts/` + `core/contracts` | JSON Schema source and generated Go types | `Taskfile.yml` `gen` | codegen |
| `tools/` | `go-jsonschema`, import linter, e2e rehearsal | `tools/` | Go tooling |

The `core` module is the only module with business logic. Providers and the
`tools` module are separate Go modules in `go.work`; `contracts/` is shared
schema data consumed by the generator.

## 4. Key flows

### 4.1 Gate request

1. A client sends `POST /v1/gate` with a bearer token. The API caps the body at
   64 KiB and concurrency at 8 by default, and rejects the wrong method.
2. `gateflow` validates the request before any I/O: non-empty `signalId`,
   venue/symbol, a spot symbol (a `:` suffix is rejected because the M1 candle
   source cannot label futures), a parseable timeframe, `buy`/`sell`,
   `entry`/`exit`, a non-zero timestamp, a positive `Decimal` price, and a
   finite numeric `state`.
3. The request gets a SHA-256 fingerprint of its canonical JSON. In-process
   duplicates wait for the first call; a different body under the same
   `signalId` is a conflict (HTTP 409).
4. `gate.request` is appended **before** the provider is called. The partial
   unique index on `signal_id` makes this the cross-process idempotency marker:
   two processes cannot both pay for the same signal.
5. An `exit` intent skips the provider entirely and yields `SKIP`. An `entry`
   calls the decision provider with one 60 s attempt budget; fast failures
   (429/503) may retry under a total budget of three attempts plus capped
   `Retry-After` waits. A completed attempt timeout is final.
6. `gate.Evaluate` applies gate-v1 deterministically (thresholds `minPass =
   0.55`, `minBlock = 0.50`) in this order: invalid policy → `ABSTAIN`;
   `exit` → `SKIP`; provider error or malformed answers → `ABSTAIN`; high
   `data_quality.insufficient` → `ABSTAIN`; high `risk_check.block` →
   `REJECT`; `signal_alignment=conflict` and `market_regime=adverse` with both
   probabilities above `minBlock` → `REJECT`; `p(pass) < minPass` → `ABSTAIN`;
   otherwise `ALLOW`.
7. The flow appends `decision.response`, `decision.model_changed` when the
   actual model differs from the previous one for the same requested model, and
   `gate.verdict` with the policy hash and reasons. A replay returns the
   recorded verdict without calling the provider again.
8. The optional arena provider is **advisory and detached**: one call with a
   20 s budget, at most two in parallel, one `arena.decision` event. It never
   delays or changes the primary verdict.

A provider failure still produces an `ABSTAIN` verdict with a code
(`provider_auth`, `provider_misconfigured`, `provider_unavailable`,
`invalid_output`) so the decision stays explainable and auditable.

### 4.2 Labeling

The background loop labels on its interval (5 minutes by default). The labeler:

- replays entry signals from the journal and fetches only closed candles;
- uses the first bar that opens at or after the signal timestamp and closes
  after the anchor (the verdict time when present, otherwise the request
  receipt time); a bar that opened too early is shifted and flagged;
- computes the forward return over `horizonBars` intervals, subtracts fees
  twice (entry and exit) and stores a `Decimal` return;
- appends one `outcome.labeled` event per signal. A signal with no honest
  window after its deadline is recorded as `outcome.unlabelable` with a reason
  (`source_rejected`, `timeout`), never silently dropped.

There is no look-ahead: a future candle cannot label a past signal.

### 4.3 Report and G1

`vend gate report` walks the journal once and derives verdict counts, decision
cost and latency from the events. Comparisons unlock only with enough labeled
outcomes; below 100 the report says so instead of inventing a result.

- Calibration needs **30** prediction/outcome pairs; below that Brier, ECE, AUC,
  BSS and reliability print `n/a`, not zero.
- The bootstrap difference needs **30** observations in each group and at least
  **5** UTC entry days.
- G1 is `labels ≥ 100`, `activeDays ≥ 7`, `maxGapHours ≤ 36`. The gap is
  measured between consecutive verdict timestamps; `ABSTAIN` counts as work.
- A journal containing any `runId=demo` event is synthetic: G1 stays 0/100 and
  0/7, and `gate report --share` refuses it.
- `--share` is sanitized: no symbols, venues, prices, paths, state or ids.

## 5. Ports and adapters

![Ports and adapters](architecture/02-ports-and-adapters.png)

*Source: [02-ports-and-adapters.mmd](architecture/02-ports-and-adapters.mmd).*

The core is hexagonal: `core/domain` has no I/O, `core/ports` declares narrow
interfaces, `core/internal/app` holds use-cases, and adapters implement the
ports. The dependency direction in the M1 tree is:

```text
domain    -> stdlib
app       -> domain, ports, gate, journal, resilience
api       -> app (gateflow)
providers -> domain, ports
store     -> domain, ports, journal
cmd       -> everything (the only composition root)
```

`AGENTS.md` and `spec/01` also name `runtime`, `bus` and an `adapters` layer;
those belong to the target platform and do not exist in the M1 tree.

Enforced by `task lint:imports` (`go run ./tools/lintimports`), locally rather
than in CI because the project follows a zero-spend policy.

The M1 ports are deliberately small:

- `ports.Decision` — `Descriptor()` + `Decide(ctx, DecisionRequest)`.
- `ports.CandleProvider` — `Descriptor()` + `Candles(ctx, CandleRequest)`.
- `ports.Journal` — `Append`, `Query`, `Walk`, `Head`, `Verify`; the adapter
  owns `Seq`, ULID `EventID`, timestamp and hash fields.
- `ports.Notifier` — `Send(ctx, Notification)` with already-sanitized text.

Provider descriptors carry an ID, kind, version, capability strings, config
fields and declared degradations. The core never branches on a provider name;
selection happens in the composition root. M1 registers kinds `decision` and
`marketdata`; the Telegram notifier advertises `notifier`.

`contracts/jsonschema/` is the source of truth for the wire shapes
(`common`, `decision`, `gate`, `outcome`, `report`, `events`). `task gen`
regenerates `core/contracts/contracts.gen.go`; `task gen:check` fails on drift.
Generated code is never edited by hand. The OpenAPI, agent, proposal and risk
schemas in `spec/01` §5 are target-platform contracts, not M1.

## 6. Journal and data ownership

![Journal hash chain](architecture/03-journal-hash-chain.png)

*Source: [03-journal-hash-chain.mmd](architecture/03-journal-hash-chain.mmd).*

One SQLite database in the data directory holds the journal. The schema is
created by embedded migrations; `PRAGMA user_version` tracks the version.

```text
events(
  seq INTEGER PRIMARY KEY,
  event_id TEXT UNIQUE,
  kind TEXT,
  ts TEXT,
  schema_version INTEGER,
  payload BLOB,          -- canonical JSON
  code_version TEXT,
  prev_hash TEXT,
  hash TEXT,
  run_id, decision_id, policy_hash, snapshot_hash,
  signal_id              -- migration 002, filled for gate.request
)
```

- Append-only is enforced twice: triggers abort `UPDATE` and `DELETE`, and the
  adapter only inserts.
- The chain rule is `hash = sha256(prevHash + "\n" + canonicalJSON)`, with the
  first event using a zero hash. Canonical JSON sorts keys, removes whitespace,
  preserves numbers literally and rejects duplicate keys.
- `vend journal verify` streams events in `seq` order and reports the first
  break: a sequence gap, `prevHash` mismatch, non-canonical payload or hash
  mismatch. `gate report` verifies before reporting unless
  `--allow-broken-chain` is passed.
- SQLite runs in WAL mode with `synchronous=FULL`, a 10 s busy timeout and
  `foreign_keys=1`.
- Market ticks are not stored. The data directory holds the journal and the
  shadow status file; the config may sit next to it.
- `signal_id` is unique only for `gate.request` rows; older rows keep `NULL` on
  purpose, and the payload remains the readable source.

## 7. Deployment

There is no production service and no container image. The M1 deployment is a
local process:

```bash
go build -o vend ./core/cmd/vend
./vend init --quick
export VENDING_SECRET_CONN_LOCAL_APITOKEN='<token>'
export VENDING_SECRET_CONN_DREX_APIKEY='<token>'
./vend doctor --strict
./vend serve                      # 127.0.0.1:8420
```

- `vend serve` binds loopback only and refuses a non-loopback address; the API
  requires a bearer token and never starts without one.
- Config and data directory are explicit (`--config`, `--data-dir`) or resolved
  from `VENDING_CONFIG_FILE` / `VENDING_DATA_DIR`; `init` prints the resolved
  paths.
- Secrets come from `VENDING_SECRET_*`; config files hold references, never
  values.
- The only verified environment is Windows 11 for the offline end-to-end
  rehearsal. On Linux the binary was checked under WSL for `version`, `init`
  and `doctor`; the rest of the Linux path and macOS were not run. The live
  path with real decision, candle and Telegram providers has not been
  exercised on any platform yet.

## 8. Invariants and failure modes

Non-negotiables:

- **Money is `Decimal`.** No `float64` for prices, returns, fees or PnL; prices
  cross the JSON boundary as decimal strings.
- **The gate is the only decision path.** There is no order path in M1. Any
  future execution must pass `OrderIntent → RiskGate → Reserve → OMS`; the
  `RiskGate` mentioned in `AGENTS.md` and `spec/06` is not implemented yet.
- **No provider-name branching.** Capabilities and descriptors decide; an
  `if provider == "..."` in the core is a review blocker.
- **The journal is append-only and hash-chained.** A failed verification is an
  error, not a warning.
- **Generated code is off-limits.** Edit `contracts/`, run `task gen`.
- **No live execution in tests or CI.** Mock, sandbox or paper only.
- **No secrets** in code, config, database, logs or tests.

Failure behaviour:

| Failure | Behaviour |
|---|---|
| Decision provider timeout | One final attempt, then `ABSTAIN` with a typed code; the exit is journaled |
| Provider 429/503 | Bounded retry with `Retry-After`; then `ABSTAIN` |
| Malformed provider output | `ABSTAIN` with `invalid_output`; the adapter is at fault |
| Candle source down | Labels wait; after the deadline the signal becomes `outcome.unlabelable` |
| Duplicate `signalId` | Same body: replay the recorded verdict; different body: conflict |
| Crash between appends | The next call continues the same decision and appends only missing events |
| Broken journal chain | `journal verify` and `gate report` fail and name the first break |
| Arena failure | Logged by code; the primary verdict is unchanged |

## 9. G1 evidence

G1 is the first product gate: at least 20 installations × 7 days of continuous
work × 100 labeled decisions. One installation is eligible when the journal has
100 labeled decisions over 7 UTC days with no gap above 36 hours. `vend status`
and `vend gate report` print the current progress as
`g1: labels N/100, active days D/7, max gap Hh, eligible=yes/no`.

Evidence rules:

- The counter is built from the journal, not from `shadow-status.json`.
- `vend demo` and any journal with `runId=demo` are synthetic and never count.
- Offline checks cannot claim G1 readiness; signal volume is measured with
  `vend signals estimate --days 7` over the network.
- `--share` refuses a synthetic journal and strips identifiers, prices and
  paths.

## 10. Extension points

- **Provider** — new Go module under `providers/<kind>-<vendor>/`, implement the
  narrow port, `Descriptor()`, `conformance_test.go`, add it to `go.work` and
  to the composition root. In M1 `core/cmd/vend/main.go` constructs providers
  directly; the generated `providers/registry_gen.go` named in `AGENTS.md` is a
  target, not a file in this tree.
- **Signal source** — implement the `shadow.SignalSource` shape (`Scan`) and
  wire it in `core/cmd/vend`; the built-in trend source is the reference.
- **Notifier** — implement `ports.Notifier` with already-sanitized text; the
  Telegram provider is the reference.
- **Report metric** — extend `core/internal/app/report` and the `report/v1`
  schema; keep the "n/a below threshold" rule.
- **Contract** — edit `contracts/jsonschema/**`, run `task gen`, commit the
  generated file and the schema in one change.

## 11. Related decisions and documents

- Deep target design: [`spec/01-architecture.md`](spec/01-architecture.md).
- Product scope: [`spec/00-vision.md`](spec/00-vision.md), ADR-0008
  (wedge-first scope).
- Determinism: ADR-0003; provider model: ADR-0004; local-first: ADR-0005;
  decision models: ADR-0006 and ADR-0010; licensing: ADR-0007 and ADR-0012.
- Operations: [`quickstart.md`](quickstart.md), [`run-7-days.md`](run-7-days.md),
  [`runbook-live-smoke.md`](runbook-live-smoke.md),
  [`troubleshooting.md`](troubleshooting.md).
- Release: [`releases/0.1.0-m1.md`](releases/0.1.0-m1.md),
  [`release-checklist.md`](release-checklist.md).
- Agent rules: [`../AGENTS.md`](../AGENTS.md), with the `Start here` block.

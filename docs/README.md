# Documentation

Map of `docs/`. Start with the root `README.md` for the product and the quick
start, then read [`ARCHITECTURE.md`](ARCHITECTURE.md) for what `0.1.0-m1`
actually implements.

**Important:** documents `spec/01`–`spec/09` describe the target platform
(execution, OMS, agents, desktop/web/mobile). The M1 release is a shadow gate
with no order path. When a spec and the code disagree, the code and
[`ARCHITECTURE.md`](ARCHITECTURE.md) win; record the divergence in the plan
changelog.

## Start here

| Doc | Audience | What it answers |
|---|---|---|
| [`../README.md`](../README.md) | everyone | Product, status, quick start, licence |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | engineers, agents | Components, gate flow, ports, journal, G1, invariants |
| [`../AGENTS.md`](../AGENTS.md) | coding agents | Rules, layer boundaries, commands, DoD |
| [`quickstart.md`](quickstart.md) | new users | Demo, `init --quick`, full walkthrough |
| [`install.md`](install.md) | operators | Prebuilt binary or source build, checksums |

Russian counterparts exist for the user-facing pages: `README.ru.md`,
`quickstart.ru.md`, `install.ru.md`, `run-7-days.ru.md`,
`runbook-live-smoke.ru.md`, `troubleshooting.ru.md`, `SECURITY.ru.md`,
`recipes/freqtrade.ru.md`, `recipes/tradingview.ru.md`.

## Specification

The spec is the design record for the target platform.

| # | Document | What it covers |
|---|---|---|
| 00 | [`spec/00-vision.md`](spec/00-vision.md) | Product, roles, scope, non-goals, principles, terms |
| 01 | [`spec/01-architecture.md`](spec/01-architecture.md) | Target layers, ports, registry, runtime, contracts, security |
| 02 | [`spec/02-monorepo.md`](spec/02-monorepo.md) | Repository tree, tooling, codegen, CI, conventions |
| 03 | [`spec/03-core-cli.md`](spec/03-core-cli.md) | CLI commands, formats, exit codes, WASM strategies |
| 04 | [`spec/04-providers.md`](spec/04-providers.md) | Port contracts, capability model, degradations, conformance |
| 05 | [`spec/05-agents.md`](spec/05-agents.md) | Roles, manifests, runtime, calibration, evals, guardrails |
| 06 | [`spec/06-risk-execution.md`](spec/06-risk-execution.md) | `OrderIntent`, RiskGate, reservation, reconciliation, audit |
| 07 | [`spec/07-clients-desktop-web.md`](spec/07-clients-desktop-web.md) | Tauri shell, screens, realtime, web mode |
| 08 | [`spec/08-mobile.md`](spec/08-mobile.md) | Flutter, pairing, approve, push, offline |
| 09 | [`spec/09-research.md`](spec/09-research.md) | Open-source landscape and what was borrowed |
| 10 | [`spec/10-roadmap.md`](spec/10-roadmap.md) | Stages, acceptance criteria, risks |

The spec index is [`spec/README.md`](spec/README.md).

## Architecture decisions

| ADR | Decision | Status |
|---|---|---|
| [`adr/0001-go-core.md`](adr/0001-go-core.md) | Go as the core language | accepted |
| [`adr/0002-contract-first.md`](adr/0002-contract-first.md) | Contract-first with OpenAPI/JSON Schema codegen | accepted |
| [`adr/0003-deterministic-core.md`](adr/0003-deterministic-core.md) | Deterministic core, advisory AI | accepted |
| [`adr/0004-provider-registry.md`](adr/0004-provider-registry.md) | Provider registry and capability model | accepted |
| [`adr/0005-local-first.md`](adr/0005-local-first.md) | Local-first, Tauri shell with a sidecar core | accepted |
| [`adr/0006-decision-models.md`](adr/0006-decision-models.md) | Decision models are a first-class provider | accepted |
| [`adr/0007-license-and-stores.md`](adr/0007-license-and-stores.md) | Original licence decision (MIT) and store distribution | superseded by 0012 |
| [`adr/0008-wedge-first-scope.md`](adr/0008-wedge-first-scope.md) | Wedge first: shadow gate, narrow v1 | accepted |
| [`adr/0009-byok-and-what-we-sell.md`](adr/0009-byok-and-what-we-sell.md) | Two AI payment modes: BYOK and LV24 provider | accepted |
| [`adr/0010-decision-model-guardrails.md`](adr/0010-decision-model-guardrails.md) | Guardrails for decision-model use | accepted |
| [`adr/0011-geography-and-publisher.md`](adr/0011-geography-and-publisher.md) | Global geography, publisher based in Belarus | accepted |
| [`adr/0012-license-apache-2.md`](adr/0012-license-apache-2.md) | Apache-2.0 instead of MIT | accepted |

## Operating the M1 release

| Doc | What it covers |
|---|---|
| [`quickstart.md`](quickstart.md) | Three routes: `vend demo`, `init --quick`, full walkthrough |
| [`install.md`](install.md) | Prebuilt binary or source build; checksums and unsigned binaries |
| [`run-7-days.md`](run-7-days.md) | Multi-day shadow run, G1 progress, what counts as failure |
| [`runbook-live-smoke.md`](runbook-live-smoke.md) | 15-minute live check with `doctor --live`, one signal, one label |
| [`troubleshooting.md`](troubleshooting.md) | First-run messages, causes and fixes |
| [`release-checklist.md`](release-checklist.md) | Zero-spend release checklist for `0.1.0-m1` |
| [`releases/0.1.0-m1.md`](releases/0.1.0-m1.md) | Release notes, artefacts, checksum verification |

## Recipes

| Recipe | What it covers |
|---|---|
| [`recipes/freqtrade.md`](recipes/freqtrade.md) | Sending Freqtrade entries to the gate |
| [`recipes/tradingview.md`](recipes/tradingview.md) | Why M1 does not accept TradingView webhooks directly, and the constraints |

## Plans and reviews

| Doc | What it covers |
|---|---|
| [`plans/m0-wedge-core.md`](plans/m0-wedge-core.md) | M0 wedge core plan and acceptance |
| [`plans/m1-audit-hardening.md`](plans/m1-audit-hardening.md) | M1 Phase A: report trust, idempotency, hardening |
| [`plans/m1-phase-b-activation.md`](plans/m1-phase-b-activation.md) | M1 Phase B: demo, provenance, honest G1 |
| [`review/00-verdict.md`](review/00-verdict.md) | Skeptical review verdict |
| [`review/01-findings.md`](review/01-findings.md) | Findings |
| [`review/02-features.md`](review/02-features.md) | Feature assessment |
| [`review/03-plan-v2.md`](review/03-plan-v2.md) | Plan v0.2 |

## Repository documents

| Doc | What it covers |
|---|---|
| [`../CHANGELOG.md`](../CHANGELOG.md) | Change history |
| [`../CONTRIBUTING.md`](../CONTRIBUTING.md) | Contribution rules and checks |
| [`../SECURITY.md`](../SECURITY.md) | Security policy and secret handling |
| [`../NOTICE`](../NOTICE) | Attribution notice |
| [`../LICENSE`](../LICENSE) | Apache-2.0 for code, providers and SDKs |
| [`../LICENSE-docs`](../LICENSE-docs) | CC-BY-4.0 for documentation |

## Diagram assets

The diagrams in [`architecture/`](architecture/) are generated by
[`lv24-diagram`](https://github.com/LevapVeeskela/lv24-diagram) from the `.mmd`
sources. `.svg` and `.png` must not be hand-edited.

| Index | Diagram | Source |
|---|---|---|
| 01 | Gate flow | [`architecture/01-gate-flow.mmd`](architecture/01-gate-flow.mmd) |
| 02 | Ports and adapters | [`architecture/02-ports-and-adapters.mmd`](architecture/02-ports-and-adapters.mmd) |
| 03 | Journal hash chain | [`architecture/03-journal-hash-chain.mmd`](architecture/03-journal-hash-chain.mmd) |

The generated index is [`architecture/README.md`](architecture/README.md).

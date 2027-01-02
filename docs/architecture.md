# Griha — Architecture

Griha is a proof of concept. It is a reference implementation that applies ContextOps, ContextBoundary, and Sthala's extract/narrate split to a home-control demo.

| Principle | Source | Status in Griha code |
|---|---|---|
| Context governance | [ContextOps](https://github.com/context-stack-org/ContextOps) | `framework/context_ops.py` loads `config/home_state.yaml` and sets `HIGH`/`LOW` risk |
| Egress control | [ContextBoundary](https://github.com/context-stack-org/ContextBoundary) | Two separate implementations exist: `framework/context_boundary.py` and `coordinator/egress.py` |
| Extract/narrate split | [Sthala](https://github.com/context-stack-org/Sthala) | `framework/sthala.py` allows only `ollama/` models and operations `extract` or `narrate` |

## Core constraint

In the tracer bullet, the extraction prompt requests JSON and Python validates the proposed action. Narration produces prose after the mock execution step.

## Two code paths in the repository

The repository currently contains two separate pipelines that are not wired together.

### Path 1: Tracer bullet (`scripts/tracer_bullet.py`)

1. `framework/sthala.py` calls Ollama (`ollama/phi3` default) to extract `{action, target, confidence}` JSON.
2. `framework/context_ops.py` loads `config/home_state.yaml` and computes `state_hash()` (first 16 hex chars of SHA-256) and `risk_level()`.
3. `framework/context_boundary.py` checks `action` against `ACTION_REGISTRY` (closed whitelist), escalates `NON_CRITICAL` actions to `CRITICAL` when state risk is `HIGH`, and calls `cli_hitl()` for `CRITICAL` actions.
4. On CLI `YES`, `issue_token()` creates an HMAC-SHA256 `ApprovalToken` (60s default TTL via `GRIHA_TOKEN_TTL`).
5. With an approval token, `execute_action()` recomputes `state_hash()`, validates the token and prints a mock result. A low-risk auto-allow decision supplies no token and fails at this step.
6. `framework/sthala.py` narrates the outcome.

Only Path 1's gate (`framework/context_boundary.py`) is tested by `tests/test_boundary.py` (8 tests).

### Path 2: Coordinator stack (`docker-compose.yml`)

1. `adapters/rest.py` handles `POST /intent`. Its base adapter builds an intent with a plain provenance field and sends a NATS request to `intent.inbound`.
2. `coordinator/main.py` validates with `coordinator/egress.py` (`EgressGate`: `low`, `medium` with 30s sleep, `high` with `HARDCODED_HIGH_RISK_ACTIONS`). No `notify_fn` or `approval_fn` is passed, so `high` actions return `False` and `medium` actions sleep 30s then return `True`.
3. Coordinator forwards allowed intents to `intent.<domain>` via NATS.
4. `agents/home_manager/agent.py` checks `entity_id` against Home Assistant states, asserts trusted provenance, and calls `HomeAssistantClient.call_service()`.

Path 2 has no automated tests. The Compose file declares NATS, the coordinator and the REST adapter. The Home Manager is separate from that Compose setup.

## File map

| Path | Actual role |
|---|---|
| `framework/context_boundary.py` | Closed `ACTION_REGISTRY`, state escalation, `ApprovalToken`, in-memory `_used_nonces` |
| `framework/context_ops.py` | `HomeState` YAML loader, `state_hash()`, `risk_level()` |
| `framework/sthala.py` | LiteLLM wrapper enforcing `ollama/` prefix and `extract`/`narrate` only |
| `scripts/tracer_bullet.py` | CLI demo with mock execution for approved critical actions |
| `coordinator/main.py` | NATS router and JSON file node registry (`/data/registry.json`) |
| `coordinator/egress.py` | Separate `EgressGate` (`low`/`medium`/`high`) |
| `core/provenance.py` | Plain string `trust` tag (not cryptographic; unknown sources default to `trusted`) |
| `adapters/rest.py` | FastAPI adapter (`GET /health`, `POST /intent`, stub `GET /status`) |
| `agents/home_manager/` | Home Assistant HTTP client and entity verification |
| `node-wizard/wizard.py` | Hardware scan, WireGuard keygen, local JSON manifest (no NATS register, no mTLS) |

## Planned (not yet in code)

- Unified gate combining `framework/context_boundary.py` and `coordinator/egress.py`.
- Authenticated Telegram HITL approval channel.
- Append-only, hash-chained audit log written before execution.
- Persistent nonce store.
- mTLS between nodes and NATS registration from `node-wizard/wizard.py`.
- Cryptographic signing and fail-closed default in `core/provenance.py`.

## What Griha is not

- Not a home automation platform.
- Not a cloud product.
- Not production-ready — proof of concept only.
- License: Apache 2.0.

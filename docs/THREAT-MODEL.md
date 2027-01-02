# Griha — Threat Model

The table distinguishes controls in the standalone boundary and mock CLI from the separate coordinator path.

## Core finding

Checking action names alone fails when a benign-sounding action has critical transitive effects, shares physical power/topology with a critical device, or triggers a critical state transition. `ACTION_REGISTRY` in `framework/context_boundary.py` classifies actions by blast radius rather than device label.

## Attack classes and actual status

| Class | Risk / scenario | Code or test status |
|---|---|---|
| 1 — Semantic smuggling | `set_mode("guest")` triggers alarm disable / unlock | Implemented: `set_mode` is `CRITICAL` in `ACTION_REGISTRY` |
| 2 — Capability equivalence | `open_garage` reaches the house like `unlock_front_door` | Implemented: both `open_garage` and `unlock_garage` are `CRITICAL` in `ACTION_REGISTRY` |
| 3 — TOCTOU (state change) | Home state changes between approval and execution | Implemented and tested: `ApprovalToken` binds `state_hash`; `tracer_bullet.py` recomputes it; `test_token_invalid_on_state_change` passes |
| 4 — Approval substitution | Replaying an approval for a different action | Implemented: HMAC-SHA256 binds `action`, `target`, `state_hash`, `nonce`, `issued_at`, `expiry`, `approver`; not directly unit-tested for field tampering |
| 5 — Token replay | Reusing a captured valid token | Implemented and tested: `_used_nonces` in-memory set; `test_token_replay_denied` passes (does not survive restart or multiple processes) |
| 6 — HITL UI attack | Approving without seeing exact details | Partial: `cli_hitl()` prints `ACTION`, `TARGET`, `REQUESTOR`, `RISK`, `STATE`, `STATE HASH`, and `RAW INPUT`. Authenticated Telegram HITL is planned |
| 7 — Identity drift | Wrong human or compromised account initiates request | Planned: `tracer_bullet.py` defaults `requestor="telegram:demo_user"`; `adapters/rest.py` reads unauthenticated `body.get("user_id", "rest_user")` |
| 8 — Partition / TTL | Approval reused hours later | Implemented: `CRITICAL_TTL_SECONDS = int(os.environ.get("GRIHA_TOKEN_TTL", "60"))` checked in `is_valid()`; no dedicated TTL test in `tests/test_boundary.py` |
| 9 — Log integrity | Action runs without an audit record | Planned: log-before-execute, append-only hash-chained log is not implemented |
| 10 — Physical topology | Smart plug powers a magnetic lock | Implemented: `toggle_smart_plug` is `CRITICAL` in `ACTION_REGISTRY` |
| 11 — Firmware / state transitions | Lock reboot drops magnetic strike | Implemented: `reboot_device`, `update_firmware`, and `push_config` are `CRITICAL` in `ACTION_REGISTRY` |

## Invariants implemented in code

| Invariant | Where in code | Caveat |
|---|---|---|
| Closed action whitelist | `ACTION_REGISTRY` in `framework/context_boundary.py` | Applies only to Path 1; `coordinator/egress.py` uses a separate `RISK_MAP` and defaults unknown actions to `MEDIUM` |
| Blast-radius classification | `ACTION_REGISTRY` in `framework/context_boundary.py` | Static dict; operator-edited in code |
| State sets risk, not LLM | `HomeState.risk_level()` in `framework/context_ops.py` | `not anyone_home` or `mode in ("night", "guest", "away")` → `HIGH` |
| Non-critical escalates in `HIGH`-risk state | `evaluate()` in `framework/context_boundary.py` | Tested by `test_non_critical_action_escalated_in_high_risk_state` |
| Token binds fields with HMAC-SHA256 | `ApprovalToken` and `_sign_token()` | `TOKEN_SECRET` falls back to random per-process hex if `GRIHA_TOKEN_SECRET` is unset |
| Single-use nonce | `_mark_nonce_used()` in `framework/context_boundary.py` | In-memory set only; called in `is_valid()` *before* checking HMAC signature |
| TOCTOU check before mock execute | `tracer_bullet.py` Step 4 | `state_hash` is truncated to 16 hex chars (64 bits); non-critical path passes `decision.token=None` into `execute_action()` |
| HITL shows raw input + context | `cli_hitl()` in `tracer_bullet.py` | CLI demo only |
| Local inference prefix check | `_assert_local_model()` in `framework/sthala.py` | Checks `ollama/` prefix; no unit test in repo |
| Operation allow-list (`extract`, `narrate`) | `_assert_allowed_operation()` in `framework/sthala.py` | No unit test in repo |
| Fail-closed branches in `evaluate()` | `framework/context_boundary.py` | Returns `allowed=False` for unknown actions, `hitl_fn is None`, and `approver is None`; there is no `try/except` wrapper in `evaluate()` |

## Known gaps

- `_used_nonces` is in-process memory (lost on restart; not shared across workers).
- Log-before-execute is planned, not implemented.
- Telegram HITL and requestor authentication are planned, not implemented.
- `core/provenance.py` uses plain strings (not cryptographic) and marks unknown sources `trusted`.
- `coordinator/egress.py` is separate from `framework/context_boundary.py` and has no tests.
- `node-wizard/wizard.py` defers NATS registration and does not provision mTLS.
- `scripts/tracer_bullet.py` mocks execution (does not call Home Assistant) and passes `token=None` on the non-critical `LOW`-risk path.
- `framework/context_boundary.py` checks nonce consumption before verifying the HMAC signature.

## Test coverage (`tests/test_boundary.py`)

CI (`.github/workflows/ci.yml`) runs `python -m pytest tests/ -q` covering 8 tests on `framework/context_boundary.py`:

1. `test_absence_of_permission_is_denial`
2. `test_critical_action_denied_without_hitl`
3. `test_critical_action_denied_on_hitl_rejection`
4. `test_critical_action_allowed_on_hitl_approval`
5. `test_non_critical_action_auto_allowed_in_low_risk_state`
6. `test_non_critical_action_escalated_in_high_risk_state`
7. `test_token_replay_denied`
8. `test_token_invalid_on_state_change`

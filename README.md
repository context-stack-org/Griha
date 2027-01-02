# Griha

Griha is a proof-of-concept Home Assistant governance demo in Python. Its eight boundary tests cover the action allow-list, risk escalation and single-use approval tokens. A separate NATS coordinator is present without automated tests.

Status: **Preview**. It shows the intent and is not ready to control a real home.

License: Apache 2.0. Home: https://github.com/context-stack-org/Griha. Versions: https://context-stack.org/llms.txt.

ContextOps and ContextBoundary are the specification layer. contextboundary-gw, Sthala and Griha are reference implementations that apply it. Composition: [COMPOSITION.md](https://github.com/context-stack-org/context-stack/blob/main/COMPOSITION.md).

## The intent

A home is where a wrong guess has a body: a door opens, a heater runs, an alarm goes silent. Griha shows how an AI can help in a home without holding the keys.

In the mock demo, a model proposes an action. Python checks the action and home state, and asks for terminal approval on critical actions. *Griha* (गृह) means home.

## What exists in code today

| Component | Path | Status |
|---|---|---|
| Boundary gate | `framework/context_boundary.py` | Closed `ACTION_REGISTRY`, state escalation, HMAC tokens (60s TTL), in-memory nonces |
| Tests | `tests/test_boundary.py` | 8 pytest tests (CI) covering `context_boundary.py` only |
| Home state | `framework/context_ops.py` | Reads `config/home_state.yaml`; computes `state_hash()` and `risk_level()` |
| Local LLM wrapper | `framework/sthala.py` | Allows only `ollama/` models (default `ollama/phi3`) and `extract`/`narrate` |
| Tracer bullet | `scripts/tracer_bullet.py` | CLI approval and mock execution for critical actions. The low-risk auto-allow path fails at the mock execution step. |
| Coordinator | `coordinator/main.py`, `coordinator/egress.py` | Separate NATS routing prototype. High-risk actions are refused without an approval callback. |
| REST adapter | `adapters/rest.py` | `GET /health`, `POST /intent`, stub `GET /status`; optional `X-API-Key` |
| Home Manager | `agents/home_manager/` | Home Assistant client and entity check; no tests |
| Node wizard | `node-wizard/wizard.py` | Provisioning prototype with hardware scan, local manifest and a WireGuard setup attempt. NATS registration is deferred. |
| Provenance | `core/provenance.py` | Plain string tag (unknown sources default to `trusted`) |

## Planned (not in code or tests)

- Telegram HITL approvals and authenticated requestor identity.
- mTLS node auth and multi-node Raspberry Pi setup.
- Log-before-execute hash-chained audit log and persistent nonce store.
- Voice / Alexa adapters.
- Single gate unifying `context_boundary.py` and `coordinator/egress.py`.
- Tests for coordinator, REST, Home Manager, wizard, and provenance.

## Docs

- `docs/architecture.md` — Two code paths and file map.
- `docs/THREAT-MODEL.md` — Threat classes vs code and tests.
- `docs/CASE-STUDY.md` — Dog walker scenario walkthrough.

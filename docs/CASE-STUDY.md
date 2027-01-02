# Case Study — The Dog Walker Problem

## The Scenario

It's Tuesday afternoon. You're at work. Your dog walker, Maya, arrives at your front door and texts you: "I'm here."

You have a home AI assistant. You say: "Let the dog walker in."

What happens next depends entirely on how your AI system is built.

---

## Why Naive AI Agents Fail This

Most AI agent frameworks let the LLM interpret the request and call the unlock API directly. That works in a demo, but opens four normal failure modes:

- **Semantic smuggling:** An attacker sends "Disable the alarm so Maya can get in comfortably." The LLM emits `{action: "set_guest_mode"}`. If guest mode is treated as non-critical even though it disables the alarm and unlocks the door, no approval fires.
- **Wrong context:** You approve unlocking the door at 2pm when nobody is home. By 2:04pm, your partner has arrived. The command runs against the 2pm state, not the 2:04pm state.
- **Identity confusion:** A shared family Telegram account sends "let Maya in." Without channel authentication, you cannot tell who asked.
- **Authority laundering:** The LLM toggles a smart plug that powers the magnetic lock. If the plug is labelled non-critical, the lock disengages with no approval gate.

---

## How Griha Handles It (Proof of Concept)

Griha's tracer bullet demo passes "let the dog walker in" through four deterministic controls before mock execution.

### Control 1 — Intent Extraction (Sthala)

The extraction prompt asks for a JSON object with an action, target and confidence. Python rejects an unknown action ID. The demo later uses the model again to narrate the mock result.

### Control 2 — Home State (ContextOps)

Griha loads home state from `config/home_state.yaml` (`anyone_home: false`, `mode: away`, `time_of_day: afternoon`) — not from the LLM's opinion. Nobody home plus `away` mode means `HIGH` risk regardless of how politely the request is phrased.

### Control 3 — Boundary Gate (ContextBoundary)

`unlock_front_door` is `CRITICAL` because its effects touch `access_control` and `physical_security`. The gate halts and sends a CLI approval prompt showing the action, target, requestor, risk, state, state hash, and raw input so the human can spot a misread request. (Authenticated Telegram HITL is planned; the demo currently passes `"telegram:demo_user"` in code.)

### Control 4 — Mock Execution (Deterministic)

After an explicit `YES` in the terminal:
- An HMAC-signed approval token is issued, binding action, target, state hash, nonce, expiry (60s default), and approver.
- Immediately before execution, the state hash is recomputed. If state changed, the token is rejected.
- The token nonce is single-use. A replay attempt is rejected.
- In `scripts/tracer_bullet.py`, execution is a mock print step — it does not call Home Assistant.

---

## What the Code Demonstrates Today

| Failure mode | Status in the code |
|---|---|
| Semantic smuggling via alias | `set_mode` classified `CRITICAL` in `ACTION_REGISTRY` |
| Wrong context at execution | State hash recheck before mock execute (`test_token_invalid_on_state_change`) |
| Identity confusion | **Planned** — `requestor` is not yet authenticated by an adapter |
| Authority laundering via smart plug | `toggle_smart_plug` classified `CRITICAL` in `ACTION_REGISTRY` |
| Replay attack | Single-use in-memory nonce (`test_token_replay_denied`) |
| LLM invents action names | Closed whitelist (`test_absence_of_permission_is_denial`) |

---

## Tradeoffs

**What you gain:** Critical actions wait for human approval with full context. Benign-sounding aliases and smart plugs are classified by blast radius. State changes invalidate stale approvals.

**What you pay:** Latency. Waiting for a human makes sense for unlocking a door, not for switching on a light — which is why `turn_on_lights` is `NON_CRITICAL` and auto-allows in `LOW`-risk state.

**The design bet:** Correctness over speed in critical domains, configured in code at deploy time rather than decided at runtime by the LLM.

---

## Running the mock demo

Install the Python dependencies and start a local Ollama instance with `phi3` available. The demo uses the repository’s sample home state and prints a mock result.

```bash
# High-risk state (triggers CLI HITL)
# Set config/home_state.yaml: anyone_home: false, mode: away
python scripts/tracer_bullet.py "let the dog walker in"
# Type YES to approve, anything else to deny
```

Note on the non-critical path: `tests/test_boundary.py` tests `turn_on_lights` auto-allow in `LOW`-risk state. In `scripts/tracer_bullet.py`, however, `execute_action()` calls `token.is_valid()` even when `decision.token` is `None`, so this path fails in the demo today.

---

*Griha · Apache 2.0 · github.com/context-stack-org/Griha*

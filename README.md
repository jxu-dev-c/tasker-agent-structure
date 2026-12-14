# Tasker Agent Structure

*A ticket-driven, low-noise multi-agent architecture for long, complex engineering tasks.*

## The Idea in 30 Seconds

1. Drop a messy feature request at 9:00 AM. 
2. An Orchestrator spins up a board ticket and replies in 13 plain words to make sure it understood you. You say "yes"—and walk away. 
3. The Orchestrator writes the spec, tags `@worker`, launches a lightweight watchdog, and **goes to sleep**. Only the Worker can touch code. If it stalls or drifts, the Monitor logs a brief note and tags `@orchestrator` to course-correct—or escalate a real decision to the Supervisor. 
4. When the code is ready, `@qa` verifies it independently and either bounces back a one-command repro or clears the ticket. 
5. You never wade through hidden agent DMs or 800-word status essays; every handoff lives in one ticket, and every ping to you is hard-capped at 20 words.

## Architecture & Flow

```mermaid
flowchart TD
    H["Human"]
    S["Supervisor (Board Watch)"]
    O["Orchestrator (Sleeps After Handoff)"]
    M["Monitor (Periodic Watchdog)"]
    W["Worker (Only Coding Tools)"]
    Q["QA (Independent Verifier)"]
    T[("Ticket (The Only Message Bus)")]

    H -->|"1. Submit goal"| O
    O <-->|"2. Plain-language confirm"| H
    O -->|"3. Write spec and @worker"| T
    O -.->|"Spawn, then sleep"| M

    T -->|"@worker"| W
    M -->|"Inspect progress"| W
    M -->|"Status or @orchestrator if stuck"| T
    T -.->|"Wake on @orchestrator"| O
    O -->|"Steer @worker or escalate @supervisor"| T

    W -->|"Done, hand off @qa"| T
    T -->|"@qa"| Q
    Q -->|"Repro bug → @worker"| T
    Q -->|"Verified → @supervisor"| T

    S <-->|"Watch board and inspect any ticket"| T
    S -->|"Escalations and wrap-up (max 20 words)"| H
```

## Roles & Model Routing

Long-lived agents should run on models with **high prompt-cache hit rates and long cache TTLs**. Beyond that, match the model to the job—not the hype:

| Role | Scope | Tools | Model Profile |
| :--- | :--- | :--- | :--- |
| **Supervisor** | Watches the whole board, inspects any ticket on demand, single voice to the human | Read-only board & ticket | Crisp, natural communicator ("speaks human") |
| **Orchestrator** | One per ticket; aligns with human, writes spec, spawns Monitor, sleeps until tagged | Ticket & spawn only | Strong planner + clear communicator |
| **Worker** | One per ticket; implements the ticket end-to-end and hands off to QA | **Only role with coding tools & skills** + new-ticket tool | Persistent, high-cache coding model |
| **Monitor** | One per ticket; periodically checks Worker progress, summarizes anomalies, and wakes Orchestrator | Read-only status & ticket | Cheap, fast, high-reasoning model |
| **QA** | One per ticket; independently tests deliverables, files minimal repro bugs, or approves completion | Verification & ticket | Cheap, high-reasoning model (no bedside manner needed) |

## Design Principles

- **The ticket is the only message bus.** Disable built-in agent-to-agent private messaging. Every agent subscribes to the ticket; every handoff is a public comment that wakes the target via `@mention`. Humans get 100% observability for free.
- **Starve tools, delete prompts ruthlessly.** Only the Worker gets coding tools and skills. Keep every other role's toolset and system prompt as small as possible—don't be afraid to cut lines aggressively.
- **Hooks over prompts for deterministic rules.** Never ask an LLM to "please be concise" in a system prompt. Enforce hard rules with harness hooks and sandboxes:
  - Messages to humans: **≤ 20 words**
  - Agent ticket comments: **≤ 200 words**
- **Sleep by default, wake on `@mention`.** The Orchestrator doesn't burn tokens polling the Worker. A cheap Monitor watches the run and only wakes the Orchestrator when intervention is actually needed.
- **Isolate agents to ticket scope.** Never reuse the same agent or context across two separate tickets—each ticket runs its own isolated Orchestrator, Worker, Monitor, and QA (only the read-only Supervisor spans the board).
- **Log unrelated issues—never fix them.** When a Worker discovers a bug outside its assigned ticket, it must never make extra code changes. Give every Worker a tool to file new tickets instead, backed by a very short prompt in its context—preventing concurrent agents from racing to fix the same issue and colliding on already-solved work.
- **Build nothing the harness already provides.** Lean on native agent spawning, hooks, sandboxes, and board triggers instead of writing custom orchestration glue.

## Examples

### 1. A Ticket Timeline (`#42 — Add Webhook Retry Queue`)

> **Orchestrator → Human** *(13 words)*
> Retry failed webhooks with exponential backoff, dead-letter logging, and a replay button. Correct?
>
> **Human**
> Yes, max 5 retries.
>
> **Ticket `#42` — `@orchestrator`**
> Spec locked: exponential backoff (max 5 attempts), dead-letter table, admin replay endpoint. Spawning Monitor and sleeping. `@worker` please implement.
>
> **Ticket `#42` — `@monitor`**
> Worker has retried the migration test 3 times on a SQLite lock error without changing strategy. `@orchestrator` please check.
>
> **Ticket `#42` — `@orchestrator`**
> `@worker` switch the test harness to WAL mode with a temp DB per test, then continue. Returning to sleep.
>
> **Ticket `#42` — `@worker`**
> Implemented retry worker, dead-letter store, and replay endpoint. All 18 tests green. `@qa` ready for verification.
>
> **Ticket `#42` — `@qa`**
> `@worker`
>
> **Issue Description:** Replay endpoint returns `200` but does not reset `attempt_count`, so replayed events fail immediately.
> **Command/Script to recreate issue:** `pytest tests/test_webhook_replay.py -k test_replay_resets_attempts`
>
> **Ticket `#42` — `@worker`**
> Reset `attempt_count` to `0` on replay and added regression test. `@qa` please re-verify.
>
> **Ticket `#42` — `@qa`**
> Verified—repro passes and full suite is green. `@supervisor` ready to close.
>
> **Supervisor → Human** *(11 words)*
> Ticket `#42` done and QA-verified: webhook retries and replay are live.

### 2. Hook-Enforced Guardrails (Zero Prompt Bloat)

Instead of cluttering prompts with formatting rules, deterministic harness hooks intercept violations before they post:

> **Agent attempts to send to Human (30 words):**
> *"I have completed reviewing Ticket `#42` after the Worker addressed the QA feedback regarding attempt counts on the webhook replay endpoint, and all automated verification checks have now passed cleanly."*
>
> **Harness hook blocks & replies:**
> `Rejected: human-facing messages must be 20 words or fewer. Rewrite concisely.`
>
> **Agent retries (11 words):**
> *"Ticket `#42` done and QA-verified: webhook retries and replay are live."* ✅

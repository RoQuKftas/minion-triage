# Draft GitHub issues for openminion/openminion

**Status 2026-12-06: verified against the live tracker — both drafts duplicate
open issues, so neither was filed.**

- Issue 1 (retry / `Retry-After`) → already open as **#717** (2026-11-10) and
  **#759**.
- Issue 2 (closure judge discards a finished turn) → already open as **#720**
  (2026-11-10) and **#905**.
- The `sessctl` / `web3` crash named as a smaller report is **#966**, confirmed
  in scope by a maintainer on 2026-12-03 with fix PR **#970** open.

The hackathon bonus needs an *original* report that maintainers acknowledge,
followed by a substantive fix PR, so posting these again would not qualify.
They are kept below as the evidence record of what this build found, and as
material for a comment on the existing issues instead.

Written as maintainer-grade reports: version, environment,
repro, expected/actual, impact, logs.

---

## Issue 1 — Provider retries ignore `Retry-After` and overshoot `provider_retry_max_attempts`

**Version:** openminion 0.1.25 (installed from `main` at 2026-12-04), Python
3.12.16, Linux, provider `custom-openai-compatible` (`tool_call_strategy: native`).

**Steps to reproduce**

1. Point `providers.openai.base_url` at an OpenAI-compatible endpoint that
   answers `429`/`402` with a JSON body containing `"retry_after": 33` (the free
   gateway `https://text.pollinations.ai/openai` does this:
   `{"error":{"code":"FREE_LIMIT","message":"Free limit reached: 1 reply every
   45 seconds per IP. Retry after 33s", "retry_after": 33}}`).
2. Keep `runtime.provider_retry_max_attempts: 3` (the generated default).
3. Run one tool-using SDK turn, or simply `openminion run "hello"`.

**Expected:** at most 3 attempts, spaced by a backoff seeded from the
`Retry-After` value, or one `ProviderError` that carries the wait.

**Actual:** nine identical requests in 12 seconds, then `ProviderError`. A `413`
(the request was 16,293 characters against a 16,000-character limit) was retried
three times unchanged, with no adjustment and no hint in the error that the
request itself is too large.

```
21:53:02 GET /v1/chat/completions 13,659 chars -> 402
21:53:02 ... -> 402
21:53:03 ... -> 402
21:53:04 ... -> 402   (x6 more, identical body)
21:53:08 ... -> 402   ProviderError raised
```

**Impact:** against any rate-limited or shared endpoint this turns one slow
request into a burst that looks like abuse, and the failure lands far from its
cause. It also makes a self-hosted Portal deployment unpleasant for the node
that receives the retries.

**Suggested fix:** parse `Retry-After` (header or JSON field), sleep that long,
cap attempts at `provider_retry_max_attempts`, and never retry a 4xx that cannot
succeed on replay (`400`, `401`, `403`, `413`, `422`). Log one line per attempt.

Evidence: `runs/retry-storm-proxy.jsonl` in the submission repository.

---

## Issue 2 — A failed closure judge discards a completed tool-using turn after its side effects ran

**Version:** openminion 0.1.25, Python 3.12.16.

**Steps to reproduce**

1. Register two application tools: one `@tool(min_scope="READ_ONLY",
   idempotent=True)` and one `@tool(idempotent=False)` that appends to a list.
2. Pass an `approval_callback` that allows the write tool.
3. Run a turn whose model calls both tools and then produces an answer (any
   provider that returns slightly off-schema output for the internal
   `judge`/`finalize` calls reproduces it deterministically).

**Expected:** the turn returns the model's answer, or raises a typed error that
names the closure failure and says which tools already executed.

**Actual:** `AgentRunResult.text` is replaced with
`"openminion: [act] closure judgment unavailable; turn marked unverified and
stopped. Inspect the closure judge before retrying; earlier tool side effects may
exist."` while the write tool has already run (the callback's allowance was
consumed). With `output_type=` set, `Agent._coerce_output` then raises
`AgentOutputValidationError` whose message shows a 40-character slice of that
sentence, so the caller sees a JSON validation error rather than the real cause.

**Impact:** an application cannot tell success from a lost answer, and retrying
repeats a side effect. This is the failure mode most likely to hit a builder on a
small or quantized model, which the hackathon explicitly encourages.

**Suggested fix:** on closure failure, keep the last final answer and set
`run_state="unverified"` plus `metadata["executed_tools"]`; raise a typed
`ClosureError` instead of returning prose in `body`; include the full raw reply
in `AgentOutputValidationError`.

Evidence: `tests/probe_approval.py` and `runs/approval-probe.txt` in the
submission repository.

---

## Smaller reports (one paragraph each, ready to file)

- **`sessctl list` fails on a default install** — `ModuleNotFoundError: No module
  named 'web3'` from `openminion/tools/blockchain/resolution.py:10`, imported by
  `openminion/modules/session/cli.py`. Install works, `openminion --version`
  works, only the console script crashes.
- **`memctl --scope session`** answers `Error: invalid scope: 'session'` without
  naming valid values; `memctl list` without a namespace id answers
  `--scope or at least one namespace id is required`. The eight option names
  exist only in `docs/memory-namespace-queries.md`.
- **Tool schema block leaks `metadata_warnings`** to the model:
  `"metadata_complete": false, "metadata_warnings": ["missing_capability_tags",
  "missing_feasibility_descriptors"]` for every application tool that does not
  declare them. Suggest sending `{name, description, parameters}` only.
- **`Agent.run()` has no `allowed_tools`** while `APIRuntime.submit_turn()`
  documents one; omitting `tools=` gives the agent the full 106-tool catalog
  (47.2 KB of schema in the first request).

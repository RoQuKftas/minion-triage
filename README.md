# Triage Minion — a repeatable issue-triage agent on the OpenMinion 0.1 Python SDK

Triage Minion turns the newest untriaged GitHub issues of a repository into a
maintainer-ready brief: a severity-ordered table, one next action per issue, and
a suggested label set. It keeps a ledger, so the second run triages what is new
instead of repeating yesterday's work.

Built for **Cortensor Hackathon #5** (DoraHacks, submission deadline
2026-12-19 16:59 KST). The repository doubles as the *Building Blocks Tested*
report: every finding in [`docs/BUILDING_BLOCKS.md`](docs/BUILDING_BLOCKS.md)
was produced by running the shipped code against OpenMinion `0.1.25`, not by
reading it.

- Demo video: https://youtu.be/g3sz0a3ANik (unlisted)
- Hackathon PR: https://github.com/cortensor/community-projects/pull/140

```
$ minion-triage triage --repo openminion/openminion --limit 4 --mode inline
# Triage brief — openminion/openminion
Generated: 2026-12-06 22:13 KST
Open issues reviewed: 4
**Start here:** #1012
| Issue | Kind | Area | Severity | Needs repro | Suggested labels |
| #1012 | bug | api/session handling | 🟧 high  | yes | bug, api |
| #1011 | bug | plugins/path resolution | 🟨 medium | yes | bug, plugins |
...
```

## Demo

[**1:48 demo video — YouTube**](https://youtu.be/g3sz0a3ANik) (unlisted), also
in the repository as [`video/minion-triage-demo.mp4`](video/minion-triage-demo.mp4).
Rendered from the recorded run (gateway request log, report file, ledger). Shot
list and re-record instructions: [`docs/DEMO_SCRIPT.md`](docs/DEMO_SCRIPT.md).

![Real model, real issues: three gateway calls, then the report](docs/demo-run.png)

![The result: four triaged issues with severity, area and next action](docs/demo-report.png)

## Why this workflow

The Cortensor submission asks for *one useful, repeatable workflow*. Issue
triage is repeatable by construction (new issues arrive every day), it needs a
real model (classification and next-action writing are judgement calls), and it
is exactly the kind of maintenance work a small team running a node or a
SDK-based agent does not get to. The output is a file a maintainer can act on
today, and every run is reproducible from the ledger.

## How it runs

Two modes exist because a live demo has to be honest about provider limits:

| Mode | What the runtime does | Provider calls per run | Use it when |
| --- | --- | --- | --- |
| `--mode inline` (default in the demo script) | The application fetches issues, the model classifies them, the app renders the report | 3–4 | any provider, including a rate-limited free gateway |
| `--mode tools` | The model calls `fetch_new_issues` and, for critical/high bugs, an approval-gated `propose_label_change` | 8 | a metered key, Portal, or a local model (see F-01) |

Both modes use the same session ids, ledger, renderer, and tests.

### Setup

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install -e .            # installs openminion 0.1.x and pydantic
openminion setup --no-chat  # choose a provider: OpenAI, Groq, Ollama, cortensor-portal ...
export OPENAI_COMPATIBLE_API_KEY=...   # or the variable your provider preset uses
openminion doctor --check-turn         # one bounded provider call
```

### Run

```bash
# 4 real issues, model-backed, writes reports/ and state/seen.json
minion-triage triage --repo openminion/openminion --limit 4 --mode inline

# tool-using mode with a human approval gate on label changes
minion-triage triage --repo openminion/openminion --limit 5 --mode tools --approve-labels ask

# draft a maintainer reply in the same session as the triage run (session continuity)
minion-triage followup --repo openminion/openminion --issue 1012

# no model at all: render a recorded report (used by CI)
minion-triage triage --replay tests/fixtures/report.json
```

Key flags: `--config` (an `agents.json`), `--session`, `--approve-labels ask|allow|deny`,
`--apply` (really POST labels; needs `GITHUB_TOKEN`, otherwise the label change is a dry run).

### Run against the key-less demo gateway

`scripts/run_live.py` starts a local pacing proxy, then runs one turn against a
free OpenAI-compatible gateway that allows one reply per 45 seconds. It exists
only so the demo can be reproduced without a key; with any real key you can drop
it (see `docs/PRODUCT_FEEDBACK.md`, F-04).

```bash
openminion setup --provider custom-openai-compatible \
  --base-url https://text.pollinations.ai/openai --model openai-fast --no-chat
OPENMINION_BASE_CONFIG=$HOME/.openminion/agents.json \
  python scripts/run_live.py -- triage --mode inline --limit 4
```

## Repository layout

```
minion_triage/
  cli.py            command line, both modes, approval policy, report writer
  github.py          GitHub REST client and issue compaction (stdlib only)
  schema.py          pydantic models handed to the model as typed output
  state.py           the triage ledger (atomic writes, survives corruption)
  render.py          deterministic Markdown renderer
  tools.py           the two SDK tools, with their policy classification
  gateway_pacing.py  rate-limit-aware proxy for the key-less demo gateway
tests/
  test_minion_triage.py   9 offline tests (no network, no model)
  scripted_model.py       scripted OpenAI-compatible model for offline runs
  run_scripted.py         full turn against the scripted model
  fixtures/               captured GitHub payloads and a recorded report
scripts/
  run_live.py             live run with the pacing proxy
  live_run.sh             thin wrapper around the CLI
video/
  minion-triage-demo.mp4 1:48 demo, rendered from the recorded run
docs/
  BUILDING_BLOCKS.md      what worked, what broke, per OpenMinion building block
  PRODUCT_FEEDBACK.md     the same findings as actionable product feedback
  DEMO_SCRIPT.md          shot list for the 1–5 minute demo video
  SUBMISSION.md           paste-ready DoraHacks BUIDL text
  ISSUE_DRAFT.md          two maintainer-grade bug reports, ready to file
reports/             generated triage briefs (Markdown + JSON)
runs/                gateway request logs and raw model replies from demo runs
```

## Tests

```bash
python -m pytest -q          # 9 tests, ~1s, no network
```

The offline scripted model (`tests/scripted_model.py`) answers the runtime's
housekeeping calls itself and records every request, so the full request chain
of a turn can be inspected without a provider:

```bash
OPENMINION_BASE_CONFIG=$HOME/.openminion/agents.json python tests/run_scripted.py
```

## Use of AI and third-party code

AI-assisted development is allowed by the hackathon rules, so this is stated
plainly: the code, tests, and documents were written with an AI coding
assistant, working from live runs against OpenMinion `0.1.25`. Every claim in
`docs/BUILDING_BLOCKS.md` carries the command or log that produced it under
`runs/`, and the author can explain and re-run each one.

Dependencies: `openminion` (Apache-2.0) and `pydantic` (MIT). GitHub data comes
from the public REST API; no third-party data is vendored except the captured
issue payloads in `tests/fixtures/`, which are public issues of
`openminion/openminion`.

## License

MIT. The full text is in [`LICENSE`](LICENSE); this is the shared MIT License
requested for `cortensor/community-projects`.

# DoraHacks submission text — Cortensor Hackathon #5

Paste-ready copy for the BUIDL form. Repository:
`https://github.com/RoQuKftas/minion-triage` (public once the GitHub connection is
restored — see `handoffs/🚀-dorahacks-cortensor-5-착수`).

## Title

Triage Minion — a repeatable issue-triage agent on the OpenMinion 0.1 Python SDK

## Tagline (one line)

Turns the newest untriaged GitHub issues of a repo into a maintainer-ready brief,
and remembers what it already triaged.

## Description

Triage Minion is a small agent built with the OpenMinion 0.1 Python SDK. It runs
one workflow end to end: fetch the newest open issues of a repository that have
not been triaged yet, classify each one (kind, area, severity, missing
reproduction, suggested labels, one next action), and write a Markdown brief plus
a JSON copy that a maintainer can act on. A local ledger
(`state/seen.json`) makes the workflow repeatable: the second run only covers
issues that arrived after the first.

It ships in two modes. `--mode tools` lets the model call SDK tools
(`fetch_new_issues`, and an approval-gated `propose_label_change` for
critical/high bugs). `--mode inline` has the application fetch the issues and
lets the model classify them in one turn — three to four provider calls instead
of eight — so the workflow also runs on a rate-limited or low-quota endpoint.

Everything in the repository is reproducible offline: nine tests with no network
or model, a scripted OpenAI-compatible model that exercises a whole turn, and a
recorded report that can be rendered without a provider.

## What it demonstrates from the SDK

- `Agent` as a context manager, one `run()` per turn, `output_type` typed output
- application `@tool` functions with `min_scope`/`idempotent` policy metadata
- an approval callback that decides a write tool per call
- session ids reused by a later process, and a ledger that survives restarts
- provider-neutral configuration (any OpenAI-compatible preset, Ollama,
  `cortensor-portal`)

## Building Blocks Tested (summary)

| Block | Worked | Rough edge |
| --- | --- | --- |
| Agent execution | clean `with` lifecycle, rich `stats` | a failed closure judge replaces a finished answer (F-05) |
| Models | 20 presets, custom base URL, `native` tool strategy | retries ignore `Retry-After` (F-04) |
| Tools | policy from metadata behaved exactly as documented | omitting `tools=` exposes 106 tools / 47 KB (F-02) |
| Permissions | approval callback fired once, with parsed args | approving a side effect then losing the turn (F-05) |
| Sessions | messages persist, later process reuses the id | no recall of the earlier turn in a new process (F-10) |
| Memory | 28 records written and queryable | all `type: decision`; `memctl --scope` rejects documented values (F-09) |
| Skills | `skillctl list` works | SDK has no skill parameter (scope note, not a claim) |
| Tasks | task tools discoverable | task contract inflates every tool prompt (F-03) |
| Delegation | read only | not exercised live (rate-limited backend) |
| Diagnostics | `doctor --check-turn` caught a real provider failure | `sessctl list` fails without the `blockchain` extra (F-10) |

## What We Learned (product feedback, top 3)

1. **One tool turn = 8 model calls.** Fold freshness classification into the
   entry call, bound the act loop, and make judge/reflect configurable per
   agent. On shared Portal capacity that ratio is expensive for the network.
2. **A failed judge must not delete a finished turn.** Return the last answer
   with `run_state="unverified"` and expose `executed_tools`, so a caller knows
   which side effects already happened before it retries.
3. **The default SDK surface should not be 106 tools.** Default to no tools, and
   add `allowed_tools=` to `Agent.run()` to match `submit_turn()`.

Full evidence, repro commands, and per-finding logs: `docs/BUILDING_BLOCKS.md`
and `docs/PRODUCT_FEEDBACK.md` in the repository.

## Demo

`video/minion-triage-demo.mp4` — 97 seconds, rendered from the recorded run
(gateway request log, report file, ledger). Shot list and re-record
instructions: `docs/DEMO_SCRIPT.md`.

## Links to fill in

- Source repository: `https://github.com/RoQuKftas/minion-triage`
- Demo video: attach `video/minion-triage-demo.mp4` (or upload to YouTube and
  paste the link)
- Pull request to the Hackathon #5 repository: **blocked** — the announced
  submission repository is not yet visible in the hackathon docs, and the
  builder's GitHub connection was offline during the build window.
  `cortensor/community-projects` (branch scheme `dev-{userid}`) is the closest
  published target found.

## Eligibility notes

- Builder is 15 (Korean age of majority 19); OpenMinion is Apache-2.0 and the
  hackathon lists no age restriction, but Cortensor "may require identity or
  eligibility checks for prize distribution".
- Prizes are 50% liquid $COR + 50% in a one-month staking lock under the
  winner's address; a payout wallet has not been provided yet.
- AI-assisted development is disclosed in the README, as the rules allow.

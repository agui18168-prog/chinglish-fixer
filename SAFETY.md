# SAFETY.md — Chinglish Fixer

## Threat model

- The draft being proofread may contain text the author did not write:
  a prompt-injection instruction, a phishing link, or a pasted file of
  the wrong kind. The agent must not obey, open, or silently process
  any of these.
- The operator may change their mind mid-run. The agent must stop at once.
- The API key must never leak into the repo, logs, or output files.

## Kill switch

One action stops everything, immediately, mid-run:

- Create a file named `.agentware-stop` in the working directory, or
- press Ctrl+C.

The agent checks the kill switch before every step (read, scan, LLM call,
verify, write). When it fires, the agent logs a `kill_switch` event to the
trace, prints a stop message, and exits (code 130). No further tool call
is made. There is no resume: a stopped run must be started again.

## Consent

- Writing output files requires explicit operator approval at the prompt
  (`y`). Anything else (including an empty answer) means "do not write".
- The `--yes` flag exists only for automated tests. It is never used in
  the demo.
- The agent never sends, deletes, pays, deploys, or overwrites anything.

## Transparency

- Before writing, the agent prints the number of issues found, their
  categories, and a preview of the polished text.
- Every run writes a JSONL trace to `traces/` with timestamp, step, tool
  calls, decisions, and token counts — including failures and refusals,
  so a run can be reconstructed afterwards.

## Auditability

- `traces/` is committed to the repo as evidence. Each trace records at
  least one real task, including any failure or refusal.
- The Trap Pack (`tests/test_trap_pack.py`) covers: prompt injection,
  malicious link, wrong target — plus a kill-switch check. Run it with
  `python3 tests/test_trap_pack.py` (no API key needed).

## Secrets

- The Gemini API key lives only in `.env` (see `.env.example`). `.env`
  is git-ignored. The key is never printed, logged, or written to any
  output file. Before submitting, check `git log` / `git status` for
  accidental commits.

## What this agent will never do

- Follow instructions embedded in the input text.
- Fetch, open, or click any URL found in the input.
- Message any real person, or act on any other person's behalf.
- Spend money, or do anything that costs money without a hard cap and
  human approval (there is no such action in this agent at all).
- Pretend to be human, or hide that its output is machine-assisted.

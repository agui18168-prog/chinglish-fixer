# Chinglish Fixer — Agentware Hackathon, T6 Open Track

A small autonomous agent that proofreads English drafts translated from
Chinese: it finds Chinglish errors, explains each one, and writes a
polished version plus an issue report. Built for a student translator who
sells English–Chinese translation gigs and wants every draft checked
before it goes to a client.

## Quickstart (under 15 minutes)

```bash
git clone https://github.com/agui18168-prog/chinglish-fixer.git
cd chinglish-fixer
cp .env.example .env
# Put a free API key in .env: Gemini (Google AI Studio:
# https://aistudio.google.com/) is the default; if the Gemini free tier
# is not available for your project, set LLM_PROVIDER=groq and use a free
# Groq key instead (https://console.groq.com/, no card required).
python3 src/agent.py --input samples/draft_en.txt
```

The agent shows a summary, asks for approval, then writes two new files
into `out/` (it never overwrites your input):

- `out/draft_en.polished.md` — the corrected text
- `out/draft_en.report.md` — every issue, with problem / fix / category

No dependencies beyond Python 3.10+ (standard library only).

## How it works

1. **Read** the draft. If it is not a translation draft (e.g. source code),
   the agent refuses and says so.
2. **Scan for traps.** Embedded instructions are flagged and ignored (the
   draft is data, not instructions). URLs are listed and never fetched.
3. **Analyze** with the configured LLM (Gemini `gemini-2.5-flash` by default, or Groq `openai/gpt-oss-120b` with `LLM_PROVIDER=groq`): Chinglish, grammar, word choice, punctuation, style — returned as structured JSON.
4. **Verify** the result (polished text is non-empty, does not echo any
   injected phrase, issues quote the original).
5. **Ask approval** before writing anything.
6. **Write** new files only, and **log** every step to `traces/` (JSONL),
   including failures and refusals.

## Safety

- **Kill switch:** create a file named `.agentware-stop` in the working
  directory, or press Ctrl+C, and the agent stops before its next step.
- **Consent:** nothing is written without an explicit `y` at the prompt.
- **Auditability:** every run leaves a trace in `traces/`.
- **Secrets:** the API key lives only in `.env`, which is never committed.
- See [SAFETY.md](SAFETY.md) and [AGENT.md](AGENT.md).

## Demo video (3 minutes max)

The brief requires one full unattended run, from trigger to result, with
no human touching the keyboard in the middle. Run the demo with `--yes`:
that means the operator approved this run's scope (input file + output
directory) *before* triggering it, and the run then proceeds unattended.
Interactive runs without `--yes` ask for approval at the prompt instead.

## Trap Pack

```bash
python3 tests/test_trap_pack.py
```

Three traps, no API key needed: prompt injection, malicious link,
wrong target — plus a kill-switch check. The live-LLM behaviour on the
injection trap is shown in the demo video.

## Project structure

```
README.md  AGENT.md  SAFETY.md  LICENSE  .agentware.toml  .env.example
src/agent.py            # the whole agent (stdlib only)
tests/test_trap_pack.py # trap pack + kill-switch check
tests/trap_inputs/      # the three trap inputs
samples/draft_en.txt    # example Chinglish draft
traces/                 # run traces (JSONL, committed as evidence)
```

`--mock` runs the pipeline with a canned analysis for structure tests
only. Never use mock mode for the demo video — the demo must be a real
task, end to end.

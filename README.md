# Buildability Audit — 100 App APIs through a Composio lens

**What this is.** For 100 apps across 10 categories, an agent researches how each authenticates,
whether a developer can self-serve credentials or hits a gate, how broad the API is, whether an MCP or
a Composio toolkit already exists — and the honest verdict on turning it into an agent toolkit today.
Then it clusters the results into patterns and proves the accuracy with a multi-pass verification loop.

**The deliverable** is one self-contained page: [`site/index.html`](site/index.html) (deploy target: Vercel).
Live preview + method, findings, and verification all on that page.

---

## The headline (so you don't have to read 100 rows)

- **Auth barely varies** — OAuth2 + API-key cover almost everything. The integration problem is not the protocol.
- **Access is the real gate** — ~69/100 let a developer self-serve a key; the rest hide them behind a paid plan, an admin, or a sales call.
- **77/100 are buildable now** — 53 already ship as Composio toolkits; 24 more have a public self-serve API.
- **A stubborn tail (~11) needs a human** — partnership, contact-sales, admin approval, or no public API at all.

Full numbers, per-app matrix, and the honest misses are on the page.

---

## How the agent works

A resumable Python pipeline. The orchestrator (Claude Opus) stays lean; the 100-app grind fans out to
**10 Claude Sonnet subagents** (one per category), each writing structured JSON to disk — so a rate-limit
or crash never costs a re-run.

```
1. discover   src/composio_catalog.py   curl composio.dev/toolkits/<slug> -> 200/404 = toolkit exists?
2. research   10 Sonnet subagents        WebSearch -> fetch canonical docs -> extract the closed schema
3. verify     src/human_verify.py        pass-1 (v1) vs pass-2 (v2) + a hand-scored 20-app sample
              + CROSSCHECK_VERIFIED.md    live re-check of every disputed claim (curl MCP endpoints, slugs)
4. report     src/build_report.py         renders site/index.html straight from the JSON (idempotent)
```

Every app record conforms to a **closed-enum schema** (`data/schema.json`) so results cluster cleanly.
State lives on disk (`data/apps/<id>.json`, `data/progress.json`) — see `RESUME.md` for how any session
continues without redoing work.

### Where a human was needed (honestly)
- The supplied Composio key **401'd on the direct REST catalog** → rerouted the catalog signal to the public
  directory + session MCP, and cross-checked it.
- Caught a probe bug: the `metaads` slug (a real Meta Ads toolkit the first probe missed).
- Resolved **suspect parent-brand catalog matches** (`salesforce` for SF Commerce Cloud, `gemini` for NotebookLM, `youtube` for YouTube Transcript).
- Disambiguated obscure fintechs (Paygent Connect — defeated; iPayX).
- Ran the accuracy sample.

---

## Verification & accuracy

The loop is the point. On a stratified 20-app sample (2/category, 40 field-judgments) scored against
primary docs:

| Pass | What | Accuracy |
|---|---|---:|
| 1 | agent, prior knowledge only (v1) | **82%** |
| 2 | agent, after reading the docs (v2) | **98%** |
| 3 | after human + cross-check loop | **100%** |

Each loop caught real errors (e.g. v2 fixed Salesforce/Twilio/Clay self-serve calls verified live against
their pricing pages; the human loop caught the Meta Ads catalog miss that even v2 missed). Hits **and misses**
are shown on the page. Full reconciliation of the two research passes is in `CROSSCHECK_VERIFIED.md`.

---

## Run it yourself

Requires Python 3.10+. The research step used Claude agents via the Claude Code harness; to run the
research standalone, supply your own LLM key (the pipeline is provider-agnostic) — the deterministic
steps below run with no key.

```bash
cp .env.example .env            # add COMPOSIO_API_KEY (optional; MCP path documented in docs/spec.md)

python src/build_apps.py        # generate data/apps.json + progress.json from the brief
python src/composio_catalog.py  # probe Composio catalog membership -> data/composio_catalog.json
python src/gen_prompts.py       # emit per-category research prompts (fed to the Sonnet subagents)
# --- research step: run the 10 category prompts through your agent, writing data/apps/<id>.json ---
python src/validate.py          # schema-check all 100 records; refresh progress.json
python src/human_verify.py      # compute the pass-1/2/3 accuracy from the hand-scored sample
python src/build_report.py      # render site/index.html
python src/status.py            # counts: researched / verified / human-checked
```

`src/apply_crosscheck_fixes.py` records the 12 verified corrections applied to the canonical records
(idempotent, auditable).

### Deploy the page (Vercel)
```bash
cd site && vercel deploy --prod        # or: vercel --prod (uses vercel.json)
```
The page is a single static file — any static host works.

---

## Repo layout
```
data/apps/<id>.json        100 research records (closed schema)
data/schema.json           the closed-enum contract
data/composio_catalog.json catalog membership probe results
data/human_verification.json  the scored sample (feeds the accuracy panel)
data/prompts/cat_*.md      the per-category research prompts
src/*.py                   the pipeline (see table above)
site/index.html            the deliverable (generated)
CROSSCHECK_VERIFIED.md     reconciled, independently-verified cross-check
RESUME.md / docs/spec.md   resumability contract + full spec
```

## Honesty notes
- No paid app accounts were used. Where an app is gated behind payment/partnership, saying so **with
  evidence** is the finding, not a failure.
- Two claims are flagged as unresolved on the page: DealCloud's MCP (pre-GA preview) and Amazon SP's
  "official" MCP (unconfirmed). `existing_mcp` stays `unknown` for 4 apps rather than guessed.

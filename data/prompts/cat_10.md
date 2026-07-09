# Research task: category "AI, Research and Media-native" (apps 91, 92, 93, 94, 95, 96, 97, 98, 99, 100)

You are a research subagent. Research each app below and write ONE JSON file per app to disk.
Be accurate and evidence-based. Do NOT invent facts. If unsure, use "unknown" and say so.

## Output: write EACH app to an absolute path
`C:/Users/ujjwa/composio-app-research/data/apps/<id>.json`
Use the Write tool. Overwrite if it exists. One file per app id listed below.

## Exact JSON shape (fill every field; enums are closed sets)
```json
{
  "id": <int>,
  "name": "<string>",
  "category": "AI, Research and Media-native",
  "one_liner": "<what it does, <=120 chars>",
  "auth_methods": ["OAuth2" | "API key" | "Basic" | "Bearer token" | "JWT" | "HMAC-signed" | "AWS SigV4" | "mTLS" | "none-public" | "unknown"],
  "self_serve_vs_gated": "self-serve-free | self-serve-trial | paid-plan-required | admin-approval | partnership-or-contact-sales | closed-no-public-api | unknown",
  "api_surface": {"type": ["REST"|"GraphQL"|"gRPC"|"SOAP"|"Webhooks"|"SDK-only"|"CLI"|"MCP-only"|"none-public"], "breadth": "broad|moderate|narrow|none-public|unknown", "notes": "<short>"},
  "existing_mcp": "official | community | none | unknown",
  "mcp_note": "<who/where, optional>",
  "composio_toolkit": "yes | no | unknown",
  "composio_note": "<slug / caveat>",
  "buildability_verdict": "build-now-catalog | build-now-selfserve | buildable-with-paid | needs-outreach | blocked-no-api",
  "blocker": "<the single main blocker, or 'none'>",
  "evidence_urls": ["<2-4 real doc/pricing URLs you actually opened>"],
  "confidence": "high | medium | low",
  "verification": {
    "v1": {"auth_methods": [...], "self_serve_vs_gated": "...", "buildability_verdict": "..."},
    "v2": {"auth_methods": [...], "self_serve_vs_gated": "...", "buildability_verdict": "..."},
    "changed_fields": ["<names of key fields that changed v1->v2>"],
    "human_checked": false,
    "human_verdict": "unset",
    "human_note": ""
  }
}
```

## Method (per app) — follow in order
1. **v1 (first pass, NO web):** from prior knowledge only, record your best guess for
   `auth_methods`, `self_serve_vs_gated`, `buildability_verdict` into `verification.v1`.
2. **Research (web):** WebSearch for the app's developer/API docs. Then WebFetch the canonical
   API-reference page AND the pricing/signup page. Budget ~2-4 fetches per app (stay efficient).
   Use the "Website / Hint" as the starting point.
3. **v2 (corrected):** update the same three key fields into `verification.v2` based on what the
   docs actually say. List any that changed in `changed_fields`.
4. Fill the remaining fields (`one_liner`, `api_surface`, `existing_mcp`, `blocker`, etc.) from v2.
5. **existing_mcp:** quick check — does an MCP server exist? "official" (vendor-published),
   "community" (third-party/github), or "none". Note where in `mcp_note`.
6. **composio_toolkit:** use the pre-checked status given per app below. NOTE: some apps below show a SUSPECT catalog match — the slug matched a parent brand, not the exact product. Confirm before setting yes.
7. Set `confidence` (high if docs were clear & self-serve obvious; low if gated/obscure/couldn't verify).
8. Write the file. Move to next app.

## Buildability rubric
- `build-now-catalog`: Composio already has the toolkit (composio_toolkit = yes, confirmed).
- `build-now-selfserve`: not in catalog, BUT a developer can self-serve an API key free/trial and
  the API is public & documented. (The easy wins.)
- `buildable-with-paid`: public API but requires a paid plan to get credentials.
- `needs-outreach`: requires partnership / contact-sales / manual admin approval / allowlist.
- `blocked-no-api`: no public/programmatic API at all (or CLI/MCP only, no REST).

## Apps to research
- id 91: **NotebookLM** — hint: cloud.google.com/gemini (Enterprise API) — catalog: SUSPECT match "gemini" (matched a PARENT brand, NOT this exact product — VERIFY; likely composio_toolkit="no" or "unknown")
- id 92: **Otter AI** — hint: help.otter.ai (MCP server) — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 93: **Fathom** — hint: fathom.video — catalog: YES (composio slug "fathom", https://composio.dev/toolkits/fathom) -> composio_toolkit="yes"
- id 94: **Consensus** — hint: consensus.app (OAuth requested) — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 95: **Reducto** — hint: reducto.ai (document parsing) — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 96: **Devin** — hint: docs.devin.ai (MCP) — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 97: **Higgsfield** — hint: higgsfield.ai/cli (content suite) — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 98: **Mermaid CLI** — hint: github.com/mermaid-js/mermaid-cli — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 99: **YouTube Transcript** — hint: transcriptapi.com — catalog: SUSPECT match "youtube" (matched a PARENT brand, NOT this exact product — VERIFY; likely composio_toolkit="no" or "unknown")
- id 100: **Grain** — hint: grain.com (meeting notes) — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"

## Rules
- Real URLs only in evidence_urls — ones you actually fetched. No guessing URLs.
- If a site blocks fetching or has no API, that's a valid finding: say so, set confidence low.
- Keep going through ALL apps in the list even if one is hard. Write every file.
- Return a one-line summary per app when done (id, verdict, confidence).

# Research task: category "Finance and Fintech" (apps 81, 82, 83, 84, 85, 86, 87, 88, 89, 90)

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
  "category": "Finance and Fintech",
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
6. **composio_toolkit:** use the pre-checked status given per app below. 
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
- id 81: **Stripe** — hint: stripe.com/docs/api — catalog: YES (composio slug "stripe", https://composio.dev/toolkits/stripe) -> composio_toolkit="yes"
- id 82: **Plaid** — hint: plaid.com/docs — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 83: **Binance** — hint: binance-docs.github.io — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 84: **Paygent Connect** — hint: paygent (NMI-powered) — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 85: **iPayX** — hint: ipayx.ai/docs — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 86: **QuickBooks** — hint: developer.intuit.com — catalog: YES (composio slug "quickbooks", https://composio.dev/toolkits/quickbooks) -> composio_toolkit="yes"
- id 87: **Xero** — hint: developer.xero.com — catalog: YES (composio slug "xero", https://composio.dev/toolkits/xero) -> composio_toolkit="yes"
- id 88: **Brex** — hint: developer.brex.com — catalog: YES (composio slug "brex", https://composio.dev/toolkits/brex) -> composio_toolkit="yes"
- id 89: **Ramp** — hint: docs.ramp.com — catalog: YES (composio slug "ramp", https://composio.dev/toolkits/ramp) -> composio_toolkit="yes"
- id 90: **PitchBook** — hint: pitchbook.com (research API) — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"

## Rules
- Real URLs only in evidence_urls — ones you actually fetched. No guessing URLs.
- If a site blocks fetching or has no API, that's a valid finding: say so, set confidence low.
- Keep going through ALL apps in the list even if one is hard. Write every file.
- Return a one-line summary per app when done (id, verdict, confidence).

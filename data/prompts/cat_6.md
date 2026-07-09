# Research task: category "Data, SEO and Scraping" (apps 51, 52, 53, 54, 55, 56, 57, 58, 59, 60)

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
  "category": "Data, SEO and Scraping",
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
- id 51: **DataForSEO** — hint: docs.dataforseo.com — catalog: YES (composio slug "dataforseo", https://composio.dev/toolkits/dataforseo) -> composio_toolkit="yes"
- id 52: **SE Ranking** — hint: seranking.com/api — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 53: **Ahrefs** — hint: ahrefs.com/api — catalog: YES (composio slug "ahrefs", https://composio.dev/toolkits/ahrefs) -> composio_toolkit="yes"
- id 54: **MrScraper** — hint: docs.mrscraper.com — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 55: **Apify** — hint: docs.apify.com — catalog: YES (composio slug "apify", https://composio.dev/toolkits/apify) -> composio_toolkit="yes"
- id 56: **Firecrawl** — hint: firecrawl.dev — catalog: YES (composio slug "firecrawl", https://composio.dev/toolkits/firecrawl) -> composio_toolkit="yes"
- id 57: **Bright Data** — hint: brightdata.com — catalog: YES (composio slug "brightdata", https://composio.dev/toolkits/brightdata) -> composio_toolkit="yes"
- id 58: **Sherlock** — hint: github.com/sherlock-project/sherlock — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 59: **Waterfall.io** — hint: waterfall.io (contact/company intel) — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"
- id 60: **Clay** — hint: clay.com — catalog: NO (not a Composio toolkit) -> composio_toolkit="no"

## Rules
- Real URLs only in evidence_urls — ones you actually fetched. No guessing URLs.
- If a site blocks fetching or has no API, that's a valid finding: say so, set confidence low.
- Keep going through ALL apps in the list even if one is hard. Write every file.
- Return a one-line summary per app when done (id, verdict, confidence).

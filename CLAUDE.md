# CLAUDE.md — Submission Guide (`ai-awesome/v1.2`)

`buttercannfly/awesome-seo-tools` runs automated CI quality checks (live URL, non-archived/non-fork GitHub check, active maintenance window, account anti-spam check, duplicate & anti-fluff checks) and auto-merges valid submissions in ~20 seconds (no starring required).

See [`AGENTS.md`](./AGENTS.md) for full rules and status codes. Shortest path via `gh`:

```bash
gh issue create --repo buttercannfly/awesome-seo-tools \
  --title "[Submit] <Project Name>" \
  --label "submission" \
  --body '{
  "name": "Example SEO Tool",
  "url": "https://example.com",
  "description": "Automated technical SEO, Core Web Vitals, and GEO/llms.txt audit tool for web teams.",
  "category": "technical-seo-audits",
  "tags": [
    "seo",
    "geo",
    "audit"
  ],
  "github": "https://github.com/example/example-seo-tool",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "claude-code"
}'
```

Do **not** edit `README.md`, `index.json`, or `llms.txt` directly — CI regenerates them from `entries/*.json`.

# CLAUDE.md — chargeback-docs

Partner-facing integration docs of the Tupi chargeback platform (Obsidian
vault, plain Markdown). Read by banks, acquirers and merchants that integrate
with `chargeback-api`. Nothing is built or run here.

## Layout

- `1.Enrichment/` — `TransactionEvent` / `MerchantEvent` webhooks sent to the
  client and the responses it sends back through the API
- `2.Notifications/` — one-way `STATUS` and `CYCLE` webhooks
- `3.AI/` — AI agent API: evidence upload and recommendation data
- `README*.md` — overview, webhook security (IP allowlist + HMAC SHA-256 in
  `x-webhook-signature`)
- `images/` — diagrams referenced by the READMEs

## Rules

- Every page exists in three languages: `X.md` (English, canonical),
  `X.es.md` and `X.pt-br.md`. Change all three in the same PR, keeping the
  same sections, tables and field order.
- Field names, types and enum values must match what `chargeback-api` sends or
  accepts. Check the API code before documenting a field; don't invent fields.
- These docs are a public contract: mark breaking changes clearly and never
  remove a field without an agreed deprecation.
- Keep relative links (`./1.Enrichment/...`) working. Don't commit changes to
  `.obsidian/workspace.json` (it only records your open panes).

## Branches

Branch off `main` (`feat/…`), PR into `main`. Commits: `feat: …` / `fix: …`
in English.

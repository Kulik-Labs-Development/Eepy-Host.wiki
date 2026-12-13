# Open WebUI

Eepy Host is **one** external tool server for your agent, not one per integration. Open WebUI speaks the older OpenAPI "tool server" format; Eepy serves a unified, public, secret-free OpenAPI 3.0 document that translates the entire connected surface into it.

## Setup (three steps)

1. **Create a key.** In the Eepy dashboard, open the **Open WebUI** section on the **Overview** page (it shows your live connection status at a glance) and generate a Tool API Key (`eekey_...`). The plaintext is shown **once**; only a SHA-256 hash is stored. A Fernet-encrypted copy exists so the owner can re-view the key later (password re-entry required). The key is user-scoped: it unlocks every integration *you* have connected.
2. **Copy the URL.** `https://<your-host>/api/mcp` is what you paste into Open WebUI. Leave it exactly as copied: Open WebUI appends `/openapi.json` itself. The spec it fetches describes the entire Eepy tool surface, with tools namespaced as `/{template}/{tool}`.
3. **Import in Open WebUI.** Settings → Tools → add an external Tool Server → paste the URL from step 2 → Bearer auth with your key. Done.

## What the unified spec means

- One connection covers everything you've connected, **now and in the future**. New integrations appear in your existing agent connection automatically: no re-import, no second connection, ever.
- A leaked key can only reach integrations its owner has an *active connection* to (anything else 404s).
- The key is accepted **only** on the MCP proxy and connection-test routes: it cannot touch account, billing, or admin endpoints.
- Revocable from the dashboard at any time; the next call with a revoked key fails with 401.

## CORS note

Open WebUI calls the API from *its* browser origin, so the backend answers preflights from **any origin by default** (the API is Bearer-token authenticated only, no cookie sessions, so a wildcard origin cannot leak cross-origin data). Set `CORS_ORIGINS` (comma-separated list) in the backend environment to pin exact origins instead.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| 401 on tool calls | key revoked or mistyped | regenerate the key and update Open WebUI |
| 404 on a specific tool | your account has no active connection to that integration | connect it in the dashboard first |
| tools not showing | URL pasted with a trailing `/openapi.json`, or imported as an LLM endpoint | re-paste the base URL exactly; import as an external **Tool Server** |
| forgot the key | plaintext was shown once | Overview → Open WebUI → key menu → reveal (password re-entry) |

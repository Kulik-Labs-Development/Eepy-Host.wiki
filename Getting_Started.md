# Getting Started

## What you get

An Eepy account, a dashboard, connected integrations, and a tool endpoint per integration (plus one unified Open WebUI connection that covers everything at once).

## 1. Sign up

One `/auth` flow for sign-in and sign-up, JWT sessions. Roles are `USER` / `SUPERUSER`, enforced at the API layer; superusers manage the organization hub (user directory, role changes, account purging).

## 2. Connect your first integration

1. Dashboard → integrations → pick a template. Templates are admin-approved and the connect wizard is schema-driven: every field carries its own help text with the exact steps (e.g. the Azure app registration for Outlook, the API key location for HappyFox).
2. Fill the card fields. Your values are encrypted server-side (Fernet) and are never returned to the client after save.
3. Run the **live connection test** (one click). It validates the stored credentials against the real upstream API, so a failing test tells you which step of the setup was wrong instead of failing at first use.

What each template takes and does: one page each under [Templates](Templates-Outlook.html).

## 3. Point an agent at it

Two client shapes:

1. **REST proxy, with your Eepy JWT** (per integration):
   `POST https://<host>/api/mcp/proxy/{template_id}/{tool}?params=...` with `Authorization: Bearer <your Eepy JWT>`.
   The dashboard returns the exact URL per integration (`GET /api/mcp/config/{template_id}/mcp-url`).
2. **MCP / OpenAPI tool server, with a Tool API Key (`eekey_...`)** (one connection for everything you've connected):
   base URL `https://<host>/api/mcp`. The canonical client is Open WebUI (see [Open WebUI](Open-WebUI.html)), but any client that imports an OpenAPI tool server works against the same base.

The auth flows underneath (per-user OAuth, device code, API keys, one-time codes, hosted MCP) are documented in [Auth Reference](Auth-Reference.html) (in progress); each template page documents the one its card actually uses.

## 4. First call

Tool names are namespaced `/{template}/{tool}` in the unified spec. Example with an Outlook (Personal) connection: `list-emails`, then `read-email` on a returned id, then `send-email`. The template page for that integration lists its full tool set with one-liners.

## Where things are

- **Dashboard:** connections, per-server observability (last used, live test), and the Open WebUI tool-server section on the Overview page.
- **API docs:** `https://<host>/api/docs` (Swagger) on a self-hosted stack.

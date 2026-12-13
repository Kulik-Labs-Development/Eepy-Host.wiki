# Concepts

The vocabulary Eepy Host uses, and how a tool call travels from your client to the tool. Read this after [Getting Started](Getting-Started.html) if you want the model, or skip it and come back when something surprises you.

## Templates

A template is one row in the backend's template registry: the description of one integration (Outlook, Spotify, Portainer, ...). It carries:

- the display name and description shown on the connect card
- the card fields: each field has a label, an env var name, and help text (the help text can be a multi-step guide, e.g. the Outlook Azure registration)
- `runtime_config`: how to run the thing (docker image or command, env mapping, per-request headers, endpoint and port, test tool, long-running tools)
- `tool_names`: the tool list the dashboard shows (admin discovery can overwrite the seed)
- rollout flags (`approved_by_admin`, `enabled_global`)

Two kinds of templates:

| Kind | What runs | Examples |
|------|-----------|----------|
| Sidecar template | a per-user process Eepy Host spawns on demand (docker in prod, subprocess in dev) | the 16 `integrations/` submodules: Outlook, Spotify, eBay, Portainer, ... |
| Hosted MCP template | a remote MCP server the user points Eepy Host at; Eepy Host stores the credential and proxies the calls | Zoho |

The registry seeds at startup from code; the database is the live copy. Updating an integration is a submodule bump, never a backend change: the seed row plus the `integrations/` submodule are the source, and CI builds each submodule into its own sidecar image on every push.

## Connections

A connection is a template bound to one user with that user's credential values.

- Credential values are entered in the connect wizard (schema-driven, from the template's card fields) and stored Fernet-encrypted at rest with `MCP_ENCRYPTION_KEY`. They are never returned to the client.
- Every connection has a live connection test (the template's `test_tool`), so the dashboard shows whether a connection actually works.
- Connections are per user and per template: two users on the same template get independent sidecars with independent credentials.

## Sidecars (the runtime)

A sidecar is a short-lived, per-user MCP server process, spawned when a tool call arrives and reaped when it goes idle.

- Backend choice: `EEPY_MCP_INSTANCE_BACKEND` = `docker` (prod) or `subprocess` (dev).
- A docker sidecar attaches to the backend's own network (`EEPY_MCP_SIDECAR_NETWORK`) and is dialed by container IP. No ports are published to the host.
- Idle reap: `EEPY_MCP_INSTANCE_IDLE_TIMEOUT` (default 300 s). Sidecar containers are labeled `eepy-host.sidecar=true` and auto-cleaned on every backend restart.
- Node-local lifecycle: the control plane is shared PostgreSQL, so any node can serve any user; the sidecar is spawned on the node that receives the request. There is no sticky session.
- Memory/CPU limits (`EEPY_MCP_SIDECAR_MEM_LIMIT` / `_CPU_LIMIT`) are OFF by default: hosts whose cgroup tree lacks the memory controller refuse limit-bearing containers. Opt-in.

### Credentials in flight

Decrypted credentials are injected into the spawned sidecar as environment variables. The plaintext exists only in the in-process env and the live stream to the sidecar. It never touches disk and never appears in logs.

Two extra mechanisms live in `runtime_config`:

- `headers`: per-request HTTP headers with `{{ENV_VAR}}` placeholders, resolved from the connection's credentials at call time. This is the class for upstream servers that gate on a bearer token.
- `generated_secrets`: a token minted fresh on every spawn. It is a per-sidecar gate: the value differs each time the sidecar comes up, so a leaked token dies with the process.

## Tool call flow

```
client (MCP client / Open WebUI / raw HTTP)
  -> POST /api/mcp/proxy/{template_id}/{tool}      (alias: /api/mcp/{template_id}/{tool})
  -> auth: account JWT, or an eekey_ tool API key
  -> template + connection lookup (owner lacks an active connection = 404, revoked key = 401)
  -> sidecar spawn if not already running (credentials decrypted into env)
  -> forward the tool call, stream the result back
```

The unified OpenAPI spec at `/api/mcp/openapi.json` is generated from the live templates and their tool lists, so one spec covers every integration connected now and any added later.

## The two key kinds

| Key | Shape | Works on | Notes |
|-----|-------|----------|-------|
| Account JWT | Bearer | everything | the normal login; USER and SUPERUSER roles are enforced at the API layer |
| Tool API key | `eekey_...` | MCP proxy routes + connection-test routes only | shown once; the SHA-256 hash is stored, with a Fernet copy for the password-gated reveal. Revocable; a revoked key 401s. |

The tool API key is what Open WebUI and other clients hold: it scopes a client to MCP calls and nothing else.

## Long-running tools

Some tools block for minutes (`authenticate` while you finish the device-code step). The template lists them in `long_running_tools`, the dashboard marks them, and a client should not treat a slow tool as a dead one.

## How the wiki stays current

The tool tables and card field tables on the template pages are generated from the live template seeds (`tool_names` in `backend/main.py`) and the live tool catalog. The prose around them is hand-written. When a template changes, the generated tables on its page are regenerated in the same change.

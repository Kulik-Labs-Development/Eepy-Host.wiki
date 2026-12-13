# Outlook (sidecar integration)

Integrator-facing: how Eepy Host wraps the upstream Microsoft Outlook MCP server. The user-facing connect guide is the [Outlook template page](Templates%20Outlook.html).

## Upstream

- Repo: github.com/Glitch3dPenguin/microsoft-outlook-mcp (Kulik Labs fork), license MIT.
- A cleanroom native-HTTP rebuild of ryaker/microsoft-outlook-mcp: the upstream is stdio-only, and this rebuild speaks streamable-HTTP directly, so Eepy Host runs it with no stdio-to-HTTP adapter.
- Pulled in as the git submodule `integrations/outlook-mcp`.

## Launch

- Image: `ghcr.io/kulik-labs-development/eepy-host-outlook:latest`, built by CI from `integrations/Dockerfile.outlook` on every push. Build context = repo root, so the submodule path resolves to the pinned commit.
- One image serves both cards; the mode comes from `OUTLOOK_MCP_MODE` (personal / business).
- Base `python:3.12-slim`, runs as non-root appuser uid 10001.
- Transport: stateless streamable-HTTP, `--transport http --host 0.0.0.0 --port 8080`, path `/mcp`.
- Static env: `OUTLOOK_MCP_CACHE_DIR=/home/appuser/.cache/microsoft-outlook-mcp`, mounted as a docker named volume (the bridge manages the volume). The MSAL token cache lives there, so a login survives sidecar respawns.
- The Dockerfile pre-creates and chowns the cache dir inside the image: an empty docker named volume inherits ownership from the image. A missing dir would be created root-owned by docker, and the uid-10001 startup chmod dies with EPERM (caught live, 12-08).

## Credential path

- No gateway OAuth, no per-request headers, no generated secrets for this sidecar.
- The card field `AZURE_CLIENT_ID` maps through `env_mapping` to `OUTLOOK_MCP_PERSONAL_CLIENT_ID` (Personal card) or `OUTLOOK_MCP_BUSINESS_CLIENT_ID` (Work or School card).
- The Microsoft login itself (MSAL device code) happens inside the sidecar. Eepy Host supplies the client ID and nothing more; the token cache persists in the named volume.
- At rest, the card field is Fernet-encrypted like every connection credential. It is decrypted into the sidecar env at spawn and never logged.

## Wrapper: what we wrote vs what runs as-is

Fork (changes against ryaker/microsoft-outlook-mcp):

- 838c422 (12-05): dropped `offline_access` from the MSAL scope list. Microsoft's device-code scope validation rejects the reserved scope, so first connects failed until it was dropped.
- 70a5efd (12-09): sse plus env-var transport support, and 9 tests. Fork main as of 12-13.

Eepy Host side:

- `integrations/Dockerfile.outlook` (repo-root build context, cache-dir chown, non-root).
- The `_outlook_spec` seed in `backend/main.py`: the two cards, the one required field with its 8-step Azure help text, the `runtime_config` (image, command, env mapping, `/mcp` on 8080, named-volume cache), `test_tool` = `check-auth-status`, `long_running_tools` = [authenticate], and the 36 `tool_names`.
- `tool_names` is a seed: admin discovery overwrites it with whatever the live sidecar reports.

## Pin + update strategy

- The submodule pin is the version of record. As of 12-13 the pin is 70a5efd (per the Dockerfile.outlook build header; the main.py seed comment is stale).
- Update path: bump the submodule to the new fork commit, CI rebuilds the image on push, deploy the new image. No backend change: the seed row only moves when a field or a tool actually changes.
- The card help text is hand-written Azure instructions in the seed. If the fork's auth requirements change (scope list, platform registration), re-verify the help text against a real registration.

## Gotchas

1. **Cache-dir ownership (12-08, live):** an empty named volume inherits ownership from the image. The missing cache dir was created root-owned by docker, and the uid-10001 startup chmod failed with EPERM. The image chowns the dir; any future cache path addition must do the same.
2. **Reserved-scope rejection (12-05, live):** `offline_access` in the MSAL scope list fails Microsoft's device-code scope validation (it is a reserved scope). Dropped at fork 838c422.
3. **Stale card help text (standing):** the Azure steps live in the seed as hand-written help. A fork auth change makes them wrong silently. Re-verify on any fork auth change.
4. **read-email 404 (12-08, observed, not a bug):** item IDs go stale between listing and reading. A 404 on a refetched ID with healthy auth is the stale-ID class: re-list and use the current ID.

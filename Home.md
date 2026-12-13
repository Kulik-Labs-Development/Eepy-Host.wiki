# Eepy Host

**The managed MCP gateway.** Eepy Host sits between AI agents and real-world SaaS: you connect integrations in a browser wizard, your credentials are stored Fernet-encrypted in PostgreSQL, and every agent tool call routes through one gateway with per-user isolation. No container per integration, no credential sprawl, no per-server agent wiring.

Production: `api.eepy.host` · Self-hosting: [Self-Hosting](Self-Hosting.html) (in progress)

## Start here by role

- **I'm connecting integrations / wiring up an agent**
  [Getting Started](Getting-Started.html) → [Open WebUI](Open-WebUI.html) → [Templates](Templates.html) (one page per integration) → [Auth Reference](Auth-Reference.html) (in progress)
- **I'm self-hosting Eepy Host**
  [Self-Hosting](Self-Hosting.html) (in progress: Docker Compose/Portainer + Arcane/Portainer)
- **I'm building on it** (adding integrations, running the platform)
  [Concepts](Concepts.html) → [Sidecar Integrations](Sidecar-Integrations.html) (how each upstream server was wrapped) → [Builders](Builders.html) (in progress) → [Reference](Reference.html) (in progress)

## Page map

| Section | Pages | Status |
|---------|-------|--------|
| 1 · Getting Started | Getting Started · Open WebUI | live |
| 2 · Concepts | Concepts | live |
| 3 · Templates (user-facing) | Outlook (exemplar) | 1 of 16, rest rolling out |
| 4 · Auth Reference | (per auth class) | in progress |
| 5 · Sidecar Integrations (integrator-facing) | Outlook (exemplar) | 1 of 16, rest rolling out |
| 6 · Self-Hosting | Compose/Portainer · Arcane/Portainer | in progress |
| 7 · Builders | (new sidecar pattern) | in progress |
| 8 · Reference | (wire, errors, logs) | in progress |

## How this wiki stays current

- **Tool tables and card field tables on template pages are generated** from the live tool catalog + the template seeds (`tool_names` in `backend/main.py`). The prose around them is hand-written.
- When a template changes, the generated tables for its page are regenerated in the same change.
- "Gotchas" on [Sidecar Integrations](Sidecar-Integrations.html) pages are hand-written from the build record and cite the date they were found, so a fix that makes a gotcha obsolete gets struck, not buried.

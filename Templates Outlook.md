# Outlook

The two Outlook cards give a per-user Microsoft account (personal, or work or school) access to mail, calendar, and OneDrive through a sidecar Eepy Host runs for that user. Auth is a one-time device-code login; after that, the login persists and the connection just works.

## Which card

| Card | Template | Account type | Client ID env var |
|------|----------|--------------|-------------------|
| Outlook (Personal) | `outlook_personal` | personal Microsoft accounts only | `OUTLOOK_MCP_PERSONAL_CLIENT_ID` |
| Outlook (Work or School) | `outlook_business` | work or school accounts (any org directory, plus personal) | `OUTLOOK_MCP_BUSINESS_CLIENT_ID` |

One image runs both; the card picks the mode. Pick the card whose account type matches your Microsoft account: the Azure registration must declare matching account types, and Microsoft checks them against the account you log in with.

## Connect

Both cards have ONE required field:

| Field | Env var | What it is |
|-------|---------|------------|
| Azure app client ID | `AZURE_CLIENT_ID` | the Application (client) ID of the Azure app registration you create |

The card's help text walks the registration. The steps:

1. Sign in at portal.azure.com with the account you will connect (the same account type the card declares: a personal account on the Personal card, a work or school account on the Work or School card).
2. Entra ID > App registrations > New registration.
3. Name it `eepy-outlook`. Account types must match the card: Personal card = personal accounts only; Work or School card = any org directory (personal accounts included).
4. Redirect URI: "Mobile and desktop applications" (the default `http://localhost` is fine).
5. API permissions: add these delegated Microsoft Graph permissions: `offline_access`, `User.Read`, `Mail.Read`, `Mail.ReadWrite`, `Mail.Send`, `Calendars.Read`, `Calendars.ReadWrite`, `Files.Read`, `Files.ReadWrite`.
6. Authentication > Platforms > Add a platform > Mobile and desktop (public client). A Web-only app registration is rejected by the device-code flow.
7. Copy the Application (client) ID from the Overview page. That is the value for the card field.
8. First connect: the sidecar presents a device code. Open https://microsoft.com/devicelogin, enter the code, and approve with the same account.

## Auth

- No Bearer token and no Eepy-side OAuth: the Microsoft login happens inside the sidecar via MSAL device code.
- The token cache persists on a named volume the sidecar mounts at `/home/appuser/.cache/microsoft-outlook-mcp`. A respawned sidecar (idle reap, backend restart) finds the cached login, so connects after the first are silent.
- The connection test calls `check-auth-status`. It reports the signed-in account, or a not-authenticated state, without blocking.

## Tools (36)

Generated from the live `tool_names` seed; if the seed changes, this table is regenerated.

**Auth (5):** about, authenticate, check-auth-status, connect-sharepoint-start, connect-sharepoint-complete

**Mail (16):** list-folders, create-folder, list-emails, search-emails, read-email, send-email, draft-email, mark-as-read, delete-email, move-emails, list-rules, create-rule, edit-rule-sequence, list-attachments, read-attachment, download-attachment

**Calendar (7):** list-events, create-event, update-event, delete-event, cancel-event, decline-event, check-availability

**OneDrive (8):** onedrive-list, onedrive-search, onedrive-download, onedrive-upload, onedrive-upload-large, onedrive-share, onedrive-create-folder, onedrive-delete

## Limits

- `authenticate` is a long-running tool: it blocks until you finish the device-code step, so it can take minutes. A client should not treat it as a timeout.
- SharePoint is opt-in: `connect-sharepoint-start` returns the approval link, `connect-sharepoint-complete` finishes the handoff.
- Mail and event IDs go stale between listing and use. A `read-email` 404 after a while is a stale ID, not broken auth: re-list and take the current ID.

## Integrator notes

How Eepy Host wraps the upstream server (fork, pin, Dockerfile, credential path, gotchas) lives on the [Outlook sidecar integration page](Sidecar%20Integrations%20Outlook.html).

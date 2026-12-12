---
name: google-mcp-oauth-client-stamp
description: Place a shared Google OAuth client for Gmail and Calendar MCP without putting the secret in the connector catalog or rewriting the login path. Use when the user asks which Data Access scopes to add, whether the connector app or Cometline must load a new client id and secret, or whether the release runner should package those credentials. Do not use for a signed-in connector that cannot refresh, for adding a non-Google catalog entry, or for starting a browser OAuth flow from the agent.
tags:
  - mcp
  - oauth
metadata:
  cometline:
    origin: self-improvement
---

# Google MCP OAuth client stamp

Google MCP hosts do not support dynamic client registration. One shared client id and secret is stamped into the cometmind sidecar at release. The connector catalog stores the URL only. Do not add a loader in the connector app, and do not put the secret in catalog JSON.

## 1. Confirm the stamp path before changing code

1. Read `cometmind/internal/mcp/oauth_login.go`. `StartOAuth` uses a per-server `cfg.OAuth.ClientID` when one is stored. Only when that is empty and `isGoogleMCPURL` matches does it fall back to `googleOAuthClientID` and `googleOAuthClientSecret`.
2. Read `cometmind/internal/mcp/google_oauth_client.go`. Those two vars start empty. `-ldflags` can set them. `init` fills a still-empty var from `COMETLINE_GOOGLE_OAUTH_CLIENT_ID` or `COMETLINE_GOOGLE_OAUTH_CLIENT_SECRET`.
3. Read `cometline/package.json` script `build:sidecar`. It already passes both `-X` flags into `go build`. `build:mac` runs `build:sidecar` first, so the values land in the cometmind binary, not in a sidecar file.
4. Read `.github/workflows/release.yml` on the "Build, sign, and notarize" step. It already maps `secrets.COMETLINE_GOOGLE_OAUTH_CLIENT_ID` and `secrets.COMETLINE_GOOGLE_OAUTH_CLIENT_SECRET` into that build. If those lines are present, do not add another secret injection.
5. Stop if the user asked to change the app. Name the missing GitHub Actions secret or the catalog availability flag instead.

## 2. Add the provider scopes, not app config

Data Access is on the Google OAuth client, not in Cometline. Take the lists from the provider MCP guide, not from a neighboring connector.

Gmail (`https://gmailmcp.googleapis.com/mcp/v1`):

- `https://www.googleapis.com/auth/gmail.readonly`
- `https://www.googleapis.com/auth/gmail.compose`
- `https://www.googleapis.com/auth/gmail.modify`
- `https://www.googleapis.com/auth/gmail.settings.basic` only when `create_filter` is required

Calendar (`https://calendarmcp.googleapis.com/mcp/v1`):

- `https://www.googleapis.com/auth/calendar.calendarlist.readonly`
- `https://www.googleapis.com/auth/calendar.events.freebusy`
- `https://www.googleapis.com/auth/calendar.events.readonly`
- `https://www.googleapis.com/auth/calendar.events`

Paste them under Google Auth Platform, Data Access, Add or Remove Scopes, Manually add scopes, then Add to Table, Update, and Save. A read-only client drops `gmail.compose`, `gmail.modify`, and `calendar.events`.

Personal-mode quick setup can skip this screen. Its wizard preselects `ws,wsmcp,tasksmcp`. Those are API enablement flags, not these Gmail and Calendar scopes. Do not treat a later 403 as proof the scopes were missing. A browser sign-in that already returned a token means Data Access was granted. Classify that 403 with the Google Workspace MCP connect diagnosis instead.

The loopback redirect registered on that client must match `OAuthCallbackPort` and `OAuthCallbackPath` in `oauth_login.go`: `http://localhost:1456/mcp/oauth/callback`. A secret stamped with a different redirect fails at the browser step, not at catalog load.

## 3. Publish the client through the existing release secret

1. Put the client id and secret in the repo Actions secrets named `COMETLINE_GOOGLE_OAUTH_CLIENT_ID` and `COMETLINE_GOOGLE_OAUTH_CLIENT_SECRET`. Do not commit them. Do not add a second copy to the connector catalog.
2. A local sidecar is not stamped unless those two env vars are set before `pnpm --dir cometline run build:sidecar`. An empty `-X` value leaves the vars empty, and `init` will not override a stamped empty string from the environment later.
3. CI's `make cometmind-build` does not stamp the client. Only the release `build:mac` path does. A green CI job is not proof the secret was packaged.

## 4. Flip catalog availability only after the endpoint is already listed

1. Fetch `https://raw.githubusercontent.com/Cometline/cometline-connector/main/connectors/catalog.json`. Gmail and Calendar are already entries. Their modes use the hosts `isGoogleMCPURL` checks. `connectorServerConfig` writes id, name, and url. It does not copy a client id.
2. `"available": false` with `unavailableReason` hides a connector that is otherwise complete. Remove that pair in the catalog checkout when the provider endpoint is live and the release secret exists. Do not invent a new connector id.
3. Write `connectors/catalog.json`, `connectors/{id}.json`, and `connectors/index.json` together, then run `python3 cometline-connector/scripts/verify_catalog.py` from the workspace root. Follow the catalog skill for icon and verifier rules. Do not put OAuth client fields in those JSON files.
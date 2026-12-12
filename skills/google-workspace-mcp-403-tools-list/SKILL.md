---
name: google-workspace-mcp-403-tools-list
description: Diagnose a Google Workspace MCP connector that finished OAuth but still fails to connect because tools/list returns HTTP 403 with a JSON-RPC tools array in the body. Use when Gmail, Calendar, Drive, Docs, Sheets, Slides, Chat, or Tasks MCP shows a protocol error after the browser sign-in succeeded, the stored grant already has an access token and a refresh token, and the log says Forbidden. Do not use for a missing refresh token, a fleet of unrelated servers failing together, placing the shared OAuth client secret, or starting a new browser OAuth flow from the agent.
tags:
  - mcp
  - oauth
metadata:
  cometline:
    origin: self-improvement
---

# Google Workspace MCP 403 tools/list

A successful Google sign-in does not mean the MCP server will accept `tools/list`. Google returns HTTP 403 with a complete `tools/list` JSON-RPC result when the Cloud project that owns the OAuth client has not enabled that product's MCP service. The client treats any non-200 as a transport failure, then classifies `Forbidden` as a generic protocol error because that string is not 401, unauthorized, or invalid_token.

Do not tell the user to sign in again. Do not add scopes. Do not treat a shared client id as proof the MCP API is enabled. Personal-mode onboarding enables `ws,wsmcp,tasksmcp`. It does not enable `gmailmcp.googleapis.com` or `calendarmcp.googleapis.com`.

## 1. Read the connect log, not the UI hint

1. Search `~/.cometmind/logs/cometline.log` for `mcp.connect_failed` and the server id (`connector-gmail`, `connector-google-calendar`).
2. The failing shape is `list tools: calling "tools/list": sending "tools/list": Forbidden`. A 401, `invalid_grant`, or `oauth token missing refresh_token` is a different skill. Stop.
3. If every enabled server, including no-auth servers, has the same protocol error, this is not a Google project problem. Stop.

## 2. Confirm the grant exists without printing it

Redact before printing. Never paste `access_token`, `refresh_token`, or `clientSecret`.

```bash
python3 - <<'PY'
import json
from pathlib import Path
p = Path.home() / ".cometmind/mcp-oauth"
for name in ("connector-gmail.json", "connector-gmail.client.json"):
    data = json.loads((p / name).read_text())
    def redact(obj):
        if isinstance(obj, dict):
            out = {}
            for k, v in obj.items():
                if any(s in k.lower() for s in ("secret", "token", "refresh", "access", "code")):
                    out[k] = f"<redacted len={len(str(v))}>"
                else:
                    out[k] = redact(v)
            return out
        if isinstance(obj, list):
            return [redact(x) for x in obj]
        return obj
    print(name, json.dumps(redact(data), indent=2)[:2000])
PY
```

A non-empty access token, a non-empty refresh token, and a future `expiry` mean the browser step finished. Record `clientId` and `serverUrl` only. The same client id on Gmail and Calendar means one Cloud project, not two.

## 3. Replay tools/list and keep the status and the body

Use the saved access token in the header. Do not print the token. Print status, content type, and whether the body is a JSON-RPC result with a `tools` array.

```bash
python3 - <<'PY'
import json, urllib.request, urllib.error
from pathlib import Path
tok = json.loads((Path.home()/".cometmind/mcp-oauth/connector-gmail.json").read_text())["access_token"]
url = "https://gmailmcp.googleapis.com/mcp/v1"
body = json.dumps({"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}).encode()
req = urllib.request.Request(url, data=body, headers={
  "Accept": "application/json, text/event-stream",
  "Content-Type": "application/json",
  "MCP-Protocol-Version": "2025-06-18",
  "Authorization": "Bearer " + tok,
})
try:
    with urllib.request.urlopen(req, timeout=20) as resp:
        raw = resp.read(400)
        print("tools", resp.status, resp.headers.get("Content-Type"), raw[:180])
except urllib.error.HTTPError as exc:
    raw = exc.read(400)
    print("tools HTTP", exc.code, exc.headers.get("Content-Type"))
    print("has_tools_result", b'"tools"' in raw and b'"result"' in raw)
    print(raw[:180])
PY
```

Repeat with the calendar token and `https://calendarmcp.googleapis.com/mcp/v1` when that connector failed too.

Classify the body:

- HTTP 403 and a JSON-RPC `result.tools` array: the MCP service for that host is not enabled on the OAuth client's Cloud project, or the project is not allowlisted. This is the project fix below.
- HTTP 403 and `The caller does not have permission` or another standard JSON error, with no `tools` array: missing scopes or resource permission. That is a re-consent, not this class.
- HTTP 200 with `result.tools`: the server accepted the list. The app bug is elsewhere. Do not tell the user to enable an API.

`initialize` returning 200 does not prove `tools/list` will. Google allows unauthenticated discovery and still answers an authenticated `tools/list` with 403 plus the schema dump.

## 4. Name the Cloud project fix, not a client change

The user enables the service on the Google Cloud project that owns the OAuth client id from the client file. For the hosts that failed:

- Gmail MCP: `gmailmcp.googleapis.com` plus the Gmail API
- Calendar MCP: `calendarmcp.googleapis.com` plus the Google Calendar API
- Drive, Docs, Sheets, Slides, Chat, and Tasks follow the same host pattern: `{product}mcp.googleapis.com` plus that product API

Personal mode at `console.cloud.google.com/auth/overview/personal` does not substitute for those product MCP services. After the APIs are enabled, one Reconnect is enough. Do not rotate the client secret and do not rebuild the app for this cause.

## 5. The app message is a separate bug

`classifyConnectErrorFor` in `cometmind/internal/mcp/errors.go` maps only 401, unauthorized, and invalid_token. `Forbidden` falls through to `CodeProtocol` and "The MCP server could not complete the connection." That line hides the body.

If the user asks to fix the message, say the 403 body contained a `tools/list` result and should be summarized as the MCP service not being enabled. Do not log the schema dump. Do not change that classifier as the fix for the connection. Enabling the API is the cause. The classifier only explains the symptom.
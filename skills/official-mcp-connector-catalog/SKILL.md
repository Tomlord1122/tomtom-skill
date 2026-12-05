---
name: official-mcp-connector-catalog
description: Add an official remote MCP server to the cometline-connector catalog from the provider's documented endpoint, not a proxy or community wrapper. Use when the user asks to add a vendor MCP to cometline-connector, the connector app, or the default catalog. Do not use for diagnosing a signed-in connector that cannot refresh, discovering which connected tool to call, or hosting an MCP App UI.
tags:
  - mcp
  - catalog
metadata:
  cometline:
    origin: self-improvement
---

# Add an official MCP connector to the catalog

The catalog stores verified metadata only. It does not implement OAuth, token storage, or the Settings page. Cometline reads `connectors/catalog.json` from `main`. Each connector also has `connectors/{id}.json`, and `connectors/index.json` lists those files.

A new shell starts at the workspace root, which may be the parent of the catalog checkout. Run the verifier as `python3 cometline-connector/scripts/verify_catalog.py`, or `cd` into the catalog checkout in the same command. A bare `python3 scripts/verify_catalog.py` looks for the script at the workspace root and fails before it checks anything.

## 1. Confirm this repo is the catalog, not the app

1. Read `cometline-connector/AGENTS.md` and one existing remote connector such as `connectors/linear.json` or `connectors/notion.json`.
2. Add only an official direct endpoint or the provider's documented local command. Do not add `api.cursor.com/rest-mcp/...` or another vendor proxy. Do not add a community server the provider did not publish.
3. If the provider documents both a current remote URL and a deprecated one, use the current URL. The Readwise docs replaced the older highlights-only server with `https://mcp2.readwise.io/mcp`.
4. Do not implement connection code, start the connector, or overwrite a user's saved MCP settings.

## 2. Take the endpoint from the provider docs

1. Fetch the provider's own MCP page. Prefer the docs URL that names the remote server URL and how clients authorize.
2. Set `auth` to `none`, `token`, or `oauth-or-token`. A remote server that redirects the user to authorize is `oauth-or-token`, even if some clients also accept an API token.
3. Use `https://` for remote modes and `transport: "http"`. Use the documented `command` and `args` for `stdio`.
4. A stdio wrapper such as `npx -y mcp-remote <url>` is a fallback for clients that cannot speak remote HTTP. Do not add it when the catalog client already connects to remote HTTP servers. The direct URL is the mode that belongs here.
5. Copy the source URL into `source`. Set `verifiedAt` to the date you actually checked the docs, not a date copied from a neighboring connector.

## 3. Put brand color on the shapes

1. `iconSvg` must be one complete `<svg>` element. Cometline sets `fill: currentColor` on the `<svg>` tag, so a fill only on that tag is ignored and the icon turns black. Put `fill` on the paths.
2. Prefer the colorful default logo from `https://cdn.jsdelivr.net/gh/glincker/thesvg@main/public/icons/{slug}/default.svg`. A 404 means that slug is missing; do not invent a silhouette from Simple Icons.
3. If the official mark is black or white-on-black, keep that mark. GitHub, Notion, Vercel, and Readwise publish a black mark. Do not recolor them. For a white glyph on a black square, set the square to `#000` and the glyph to `#FFF` so it stays visible on the light settings card.
4. Prefix gradient and clip-path ids with the connector id. Duplicate ids mix colors when several icons render on one page.
5. If `default.svg` is white only because it is meant for a dark background, redraw the same artwork in the brand color. Do not leave a white shape on the light card.

## 4. Write all three catalog files together

Match the field order of an existing remote file: `id`, `name`, `description`, `iconSvg`, `verifiedAt`, `modes`. Do not add `available: false` unless the provider is actually unavailable.

The verifier's `--write-results` path rewrites every individual file and `index.json` from `catalog.json`, and it only does that after every connector passes. Do not rely on it to insert one new connector. Write the three places yourself, in one script, so a partial edit cannot leave `index.json` behind:

```bash
python3 - << 'PY'
import json
from pathlib import Path
root = Path("cometline-connector")
connector = {
    "id": "example",
    "name": "Example",
    "description": "One sentence of what the user can do.",
    "iconSvg": "<svg>...</svg>",
    "verifiedAt": "YYYY-MM-DD",
    "modes": [{
        "id": "remote",
        "transport": "http",
        "url": "https://example.invalid/mcp",
        "auth": "oauth-or-token",
        "source": "https://example.invalid/docs/mcp",
    }],
}
catalog_path = root / "connectors" / "catalog.json"
catalog = json.loads(catalog_path.read_text())
if any(item["id"] == connector["id"] for item in catalog["connectors"]):
    raise SystemExit("already present")
catalog["connectors"].append(connector)
catalog_path.write_text(json.dumps(catalog, indent=2) + "\n")
(root / "connectors" / f"{connector['id']}.json").write_text(
    json.dumps(connector, indent=2) + "\n"
)
index_path = root / "connectors" / "index.json"
index = json.loads(index_path.read_text())
index["connectors"].append(f"{connector['id']}.json")
index_path.write_text(json.dumps(index, indent=2) + "\n")
PY
```

Appending keeps the existing order. Do not reshuffle the catalog to be alphabetical.

## 5. Prove the new endpoint, then run the shape check

1. POST an MCP `initialize` request to the new URL yourself. A `401` or `403` is a valid result: it proves the endpoint exists and requires auth. It is not a failed catalog entry.
2. Run the shape check from the workspace root:

```bash
python3 cometline-connector/scripts/verify_catalog.py
```

3. Then confirm the three copies match: the catalog entry, `connectors/{id}.json`, and the name in `index.json`.
4. `--handshake --tools` walks every connector, including local stdio modes. A pre-existing failure such as GitHub's Docker mode closing stdout, or `gopls` missing, is not evidence the new remote entry is wrong. Do not treat that full-catalog failure as a reason to revert the new connector. Do not "fix" an unrelated local mode in the same change.
5. Do not store a provider token in the repo to make an authenticated tool call pass.
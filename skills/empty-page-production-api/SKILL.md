---
name: empty-page-production-api
description: Recover live content when a public page of an app in the workspace is an empty shell or a cached empty list. Use when the user asks what a site shows, web_fetch returns nav plus an empty-state line, and the frontend source is local. Do not use for news, reviews, or forums with no local source, or for Big5 mojibake.
tags:
  - web
  - deploy
metadata:
  cometline:
    origin: self-improvement
---

# Read the production API when the public page is an empty shell

A 200 from the public URL can be site chrome plus an empty-state string. That is not proof the collection is empty. The HTML is often a failed or stale server render. The rows live on the API the page loader calls. Local `.env` is the dev backend, not that API.

## 1. Treat the public HTML as unread

1. `web_fetch` the URL the user gave, once.
2. If the body is nav plus a short empty-state line (`Nothing here yet` or the same copy in the route), stop. Do not `web_fetch` that URL again. Do not raise `max_chars`.
3. Do not `web_search` the product name plus a generic word like `thread`. That hits other products (social apps, unrelated profiles). Do not cite those hits.
4. A search backend that returns only a search-engine URL is a failed search. Ignore it.

## 2. Find the loader in the workspace

1. `grep` the empty-state string, scoped to the app tree, to find the route.
2. Read the page load (`+page.server.ts` or the equivalent) and the API wrapper it calls.
3. Note three facts before fetching anything:
   - The path and query the page uses (`/api/threads?limit=12`, not a guessed path).
   - The production failure path. A `catch` that returns an empty list is what the public page renders when the API call fails. Mock rows are often `dev` only. An empty public page can be that failure path, not an empty database.
   - Cache. `cache-control` plus ISR (or any CDN) can keep a failed empty render for minutes. Empty HTML is not a live read.

## 3. Get the production origin from deploy config

1. Do not call the URL in local `.env` or `.env.example`. `PUBLIC_BACKEND_URL=http://localhost:...` is the dev server.
2. Do not invent `api.{apex}` or `api.{domain}` from the public hostname. That host often 404s.
3. Read the deploy manifest the workspace guide names:
   - Fly: `fly.toml` `app = 'name'` → `https://{name}.fly.dev` plus the API path and the same query the loader uses.
   - Otherwise the origin in the backend README, ingress, or serverless config. Use the file, not a guessed subdomain.
4. `web_fetch` that URL. Quote rows only from this JSON (or equivalent), including ids and timestamps the payload actually has.

## 4. Say which source you read

1. If the API has rows and the HTML was empty, say the public page is a stale or failed render and give the API items. Do not say the site has nothing.
2. If the API is also an empty list with a success status, then the feed is empty. Say that.
3. If the API 404s or errors, say the production call failed. Do not fill the gap from mock data or from search snippets.

## Pitfalls

- Retrying the public URL repeats the shell. The article is not below the nav; this page does not render the rows in the HTML you fetched.
- Local env and a guessed `api.` subdomain are the two wrong hosts. Deploy config is the host that worked.
- An ISR empty page can outlive the moment the API started returning rows. Check the API before concluding the feed is empty.
- Mock fixtures in the repo are not production. The loader's `dev` branch is why they appear locally and not on the public URL.
---
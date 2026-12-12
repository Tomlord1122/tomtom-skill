---
name: game-status-from-store-page
description: >-
  Answer whether a live or early-access game is free, downloadable now, or supported on a named OS from the studio post and the store system requirements, not from interview writeups. Use when the user asks if a game is in open beta, free on a date, whether to install before launch, or whether Mac or another OS can play it, including a country edition or local-publisher client, and blogs disagree with the store page. Do not use for SaaS plan prices, a product defect statement, or a fetch that is only site chrome.
metadata:
  cometline:
    origin: self-improvement
---

# Game status from the store page

Lead with the studio sentence and the current store page for the edition the user named. A blog that says "confirmed" is not a platform list. A studio OS announcement is not the regional publisher's client.

## Steps

1. Search the studio domain and the current store app page, in the user's language and in English. If the user named a country edition, local publisher, or regional server, also search that publisher's domain. Do not answer launch status from memory.
2. Fetch the studio forum or news post that states the date and the monetization sentence (`free-to-play`, `early access`, paid). That sentence is the launch fact for the build it names. If a retailer news URL returns 403, keep the forum sentence. The 403 is not a missing announcement.
3. For "can I download now" or "do I still pay", fetch the current store app page for the edition they will actually install. A supporter pack or buy button is today's download gate. A future free date does not mean the client is free to install or preload now. Do not claim a preload window unless that page was fetched.
4. For "does this OS run it", read the store system-requirements OS line for that edition. Windows-only means there is no official build for the other desktop OS on that SKU today. A site-header OS link on a studio that also ships an older game is not this title's platform list. Consoles named in a news post do not fill in a missing desktop OS.
5. When the store HTML is navigation plus a partial requirements block, confirm platforms with the Steam appdetails API instead of re-fetching the HTML:

   `https://store.steampowered.com/api/appdetails?appids=APPID&cc=us&l=english`

   Read `data.platforms` and `data.publishers`. `mac: false` (or the matching OS flag false) means that listing has no build for that OS today. A `cc` for the user's country that returns `{"APPID":{"success":false}}`, or a store news URL that says the item is unavailable in your region, is a region lock on that endpoint. Retry another `cc`. It is not proof the game has no page, and it is not the platform list.
6. Ignore a populated `mac_requirements` or `linux_requirements` block when the matching `platforms` flag is false. That HTML is often leftover from an older title (older OS version, a CPU generation the new post does not name, a different install size). The studio post that names a future client is the spec for the dated change. The platforms flag is today's download gate. Do not quote the leftover block as the current minimum.
7. When the user named a regional edition, treat that client as a separate product from the studio's international build. Compare the publisher line. If the user's locale names a local publisher and the studio post names the developer, they are different clients unless a publisher post says accounts, characters, and downloads cross. A studio sentence that a new OS client ships on a date covers only the build that post names. It does not fill in the regional client.
8. For the regional edition, fetch the local publisher's forum or news post that lists today's clients (standalone PC, Steam, consoles). That sentence is the regional platform list. "PC and Steam only" means the missing OS is not offered on that edition. An empty regional download or full-release URL is a JS shell, not a denial and not a platform list. Keep the publisher forum sentence. Do not keep re-fetching the same empty shell.
9. If an official forum thread asks for that OS and has no staff reply, say unconfirmed. A player reply that guesses the regional client will match, and a news roundup that says "not yet announced", do not override the publisher's client list or the store OS line. A secondary interview that says both "later" and "ships at launch", or cites a factsheet you did not fetch, does not override the store OS line. Mention it only as an unofficial report.
10. Do not answer this title from a thread about the previous game. A different generation label, older patch numbers, or the previous title's domain is a different client. A regional gap on the older game is context, not this title's platform list.
11. Do not adopt a fan site's unlock hour ("usually 1 PM") as official. Convert only the timezone the studio or store page actually printed. If no hour was printed, say the hour is unconfirmed.
12. Answer in the user's language. Lead with the yes or no for the edition they named. Separate now (paid early access, no client for that OS on that edition) from the dated change (free on the stated date, still only the platforms that post and the store page name). Say explicitly when the studio's future OS client is the international build and the regional publisher has not announced the same client.

## Pitfalls

- Letting one article's "native Mac at 1.0" beat the store requirements. The same article often also says the build is future work, and the store OS line is the page that actually ships.
- Treating the studio's future OS client as the regional publisher's client. The regional store page can still name a local publisher and a Windows-only OS line. Accounts and downloads do not cross unless that publisher said so.
- Reading `mac_requirements` as support when `platforms.mac` is false. The block is often copied from the previous game and names an OS and CPU the new post does not ship.
- Treating `appdetails` `success: false` for the user's country, or "unavailable in your region", as "no Mac" or "no store page". That response is a region lock. Read `platforms` from a `cc` that returns `success: true`, and read the publisher line on the locale's store HTML.
- Telling the user to install now because launch will be free. The current store can still require the early-access purchase before the client downloads.
- Treating a 403 on a retailer news URL as "the date is unconfirmed" after the studio forum already stated the date.
- Quoting a historical patch time as this launch's unlock hour. Past cadence is not this release's clock.
- Reading the studio site's global platform nav as support for the new title. That nav often lists every game the studio has ever shipped.
- Using a previous-title forum thread as this title's status. Patch numbers and a generation label tell you which client the thread is about.
- Quoting a news site's "not yet announced" or a fan "it should have it" after the publisher already named the clients and never replied on the OS thread.
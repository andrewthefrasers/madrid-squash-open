# Madrid Squash Open – website (madridsquashopen.com)

## What this repo is
- Official website of the Madrid Squash Open, a PSA men's Challenger tournament in Tres Cantos (Madrid).
- Static single-page site (`index.html`) served by a Cloudflare Worker (`src/index.js`, config in `wrangler.jsonc`).
  - `/api/*` goes through the Worker; everything else is a static asset.
  - The Worker proxies the PSA data API (`https://data.psasquashtour.com/api/v1`) and turns it into a draw/bracket for the front end (`/api/draw`). The key is the Cloudflare secret `PSA_API_KEY`. Never print it, log it or commit it.
- Bilingual EN/ES: `<html lang="en">`, with Spanish text in `data-es` attributes and the `#btn-en` / `#btn-es` toggle. **Every visible text change needs both the English text and its `data-es` version.**
- Content files:
  - `news/*.json` plus `news/index.json` (list of article ids, newest first), shown by `news-hydrate.js`.
  - `gallery.json`, rebuilt automatically by the GitHub Action `update-gallery.yml` (via `tools/build-gallery.mjs`) whenever `images/gallery/` changes. Don't edit it by hand.
  - `replays.json`, shown by `replays-hydrate.js`.
  - Draw/bracket shown by `draw-hydrate.js`.
- Page sections (ids): `hero`, `countdown`, `info-band`, `about`, `schedule`, `draw`, `watch`, `news`, `gallery`, `tickets` / `buy` (`future-ticketing-widget`), `venue`, `partners`.

## The 2027 edition: facts to use
- **Name:** Madrid Squash Open 2027
- **Dates:** main draw Tuesday 20 – Saturday 24 April 2027. Arrivals, training and the welcome ceremony are on Monday 19 April.
- **Category:** PSA Challenger Tour **15K**, men's. It may move up to 18K if sponsors confirm, with the decision due by 16 February 2027. **Show 15K until told otherwise**, and don't mention 18K on the site.
- **Venue:** Club de Squash Tres Cantos, Tres Cantos (Madrid), with a glass show court. Address: Av. de la Luz, s/n, 28760 Tres Cantos.
  - On the site, call it **"Club de Squash Tres Cantos"**, or **"Tres Cantos (Madrid)"** in running text. **Never use the word "polideportivo"** (Agustín's request, Dec 2026). The street address is fine.
- **Colours:** the 2027 page uses the violet and pink palette, with the 2026 blue as the highlight colour (`--gold`) (set in `:root` in `index.html`). The `2026/` archive keeps the 2026 blue. The stylesheets are shared, so use the CSS variables there, not fixed colours.
- **Organisers:** Federación Madrileña de Squash y Racketball (FMSR) with Club de Squash Tres Cantos. Tournament director: Andrew Fraser.
- **Institutional support:** Comunidad de Madrid and Ayuntamiento de Tres Cantos.
- **Sponsors 2027:** not confirmed yet. Do **not** list 2026 sponsors as 2027 sponsors.
- **Qualifier:** the Madrid Championship (Campeonato de Madrid), a national closed event on Friday 19 – Sunday 21 February 2027, so that the winner can enter before the PSA deadline. The winner gets a wildcard into the main draw.
- **PSA status:** the tournament is approved by the PSA (16 Dec 2026). Entries open once the registration fee is paid, and the draw appears after entries close.
- **PSA deadlines:** entries close on Tuesday 2 March 2027 at 12:00 UK time (13:00 Madrid). Withdrawals close the same day at 15:00 UK time (16:00 Madrid).
- **Wildcards:** three, as at all Challenger events. All three must be named and entered before entries close. One goes to the qualifier winner.
- **PSA tournament id (data API):** **13452**. Set as `TOURNAMENT_ID` in `wrangler.jsonc` `vars`; `/api/draw` reads it. The 2026 archive uses its own copy, `2026/draw.json`.
- **2026 edition, for the archive:** PSA 15K Challenger, 23–27 June 2026, Club de Squash Tres Cantos. Champion: **Leandro Romiglio**. PSA tournament id 12524.

## Work to do now (phase 1, before Christmas)
1. **Archive 2026.** Keep the 2026 edition reachable (for example as a "2026" or history page or section) with its champion, results, news, gallery and replays. Don't delete 2026 content.
2. **Move the main page to 2027.** Update the title, meta description, hero, countdown target (20 April 2027), info band, about text, schedule (dates now, times TBC) and venue, in EN and ES.
3. **Partners.** Show the Comunidad de Madrid and Ayuntamiento de Tres Cantos as institutional supporters. Replace the 2026 sponsor logos with a "Become a sponsor / Patrocina" call to action linking to the FMSR contact (fms@fms.es).
4. **Draw section.** Until the 2027 draw exists, show a friendly "Draw published in March / Cuadro disponible en marzo" placeholder instead of the 2026 bracket.
5. **News.** Add a first 2027 article: "Madrid Squash Open returns: 20–24 April 2027" (EN and ES).
6. **Tickets.** Show "Tickets on sale soon / Entradas a la venta próximamente". Tickets go on sale on 1 February 2027.

## Later phases (don't do now)
- Player list (early March), draw and live-draw test (by 9 April), and a daily news, gallery and replays routine during the event (from 16 April).
- Sponsor logos once Belén (FMSR) confirms the deals, by mid-February.
- Tournament songs and promo video embeds (March).

## How to work
- Preview locally (for example with `npx wrangler dev`) and check the page in both languages and on a mobile width before suggesting a commit.
- Keep changes small and commit them in logical steps with clear messages.
- **Ask Andrew before pushing to GitHub or deploying to Cloudflare.**
- Don't change the PSA API transform logic in `src/index.js` unless asked; it works.
- Text style: short, factual, no hype. Spanish in Spain's usage.

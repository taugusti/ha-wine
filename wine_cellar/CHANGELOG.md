# 1.39.1
- AI lookups work with Claude again: Claude allows at most 24 optional fields in structured answers, so the core fields (name, producer, vintage, country, region, grapes, type, size, drinking window, confidence) are now required. The AI answers empty or 0 when it does not know, as before.
- Claude cost sensor: no more "Invalid date range" from Anthropic (the request now has an explicit end date).

# 1.39.0
- **The stock can no longer go below 0.** Checking out more bottles than are in stock is refused ("Only 2 bottles in stock"), the Out button is greyed out at 0 bottles, a stock count cannot be negative, and a movement cannot be deleted if that would bring the stock below 0. Also enforced in the API.
- **Stock counts are corrections, not bottles drunk.** The section under the stock box is now called *Stock count · other date*. Opening it fills in today's stock, so you only change the number and press *Set stock to quantity*. Statistics show count corrections in their own *Counted* column instead of under In/Out. History shows them as "Stock count: set to N bottles" in grey and totals them separately. Offers already counted only check-outs as bottles drunk.

# 1.38.0
- Filter on barcode: the filter sheet has a new *Barcode* group with *No barcode* and *Has barcode*, e.g. to find the wines that still need a label. Shown as a chip like the other filters and remembered.

# 1.37.0
- **History tab**: every check-in, check-out and stock count across the whole cellar, newest first and grouped by day, with the time for movements recorded in the app. Search on wine, producer, vintage or barcode; filter on In / Out / Counts, source (App / Excel) and period (from/to, or quick buttons for the last 30 days, this year, last year, all time). Shows the number of movements and bottles in and out for the selection. Click a line to open the wine. Filters are remembered.
- New `GET /api/movements` with the same filters (`q`, `kind`, `source`, `from`, `to`, `limit`, `offset`).

# 1.36.0
- Claude cost per Anthropic workspace: besides the total, the app now makes `sensor.claude_cost_<workspace>` for each workspace with cost this month (e.g. `sensor.claude_cost_wine_cellar`), named after the workspace. The total sensor lists all workspaces in the attribute `workspaces`.

# 1.35.0
- **Claude cost sensor**: set `claude_admin_key` (an Anthropic Admin API key) and the app keeps `sensor.claude_cost_month` up to date: this month's Claude API cost in USD for the whole Anthropic organization (Wine Cellar and every other Home Assistant feature using Claude), with today's cost as an attribute. Updated every 15 minutes.

# 1.34.0
- **API for other apps**: other Home Assistant apps named under `api_apps` (e.g. the Home Assistant MCP Server) can call the Wine Cellar API directly over the internal network, so an AI assistant can look up the cellar without a browser. Read only unless `api_apps_write` is on. See *API for other apps* in the documentation.
- New `GET /api/search?q=…` for compact searches: every word must match (case and accents ignored), wines in stock first, with stock, drinking window, peak and status.

# 1.33.0
- Nothing about one country or currency is built in any more; everything is set in the app configuration (with English descriptions for each option):
  - **Currency** (`currency`) and **number format** (`number_locale`). Empty = Home Assistant's own currency and the browser's format.
  - **Shop search area** (`search_area`): a country, region or wider area in plain words ("Denmark", "Bavaria, Germany", "Scandinavia", "the EU"), used for price lookups and Offers. Empty = Home Assistant's country. `search_fallback_area` says where to look when no shop in the area has the wine, and `shops` names shops to look at first.
  - **Offer criteria**: `offer_max_price`, `offer_min_saving` (%), `offer_small_saving` (%). Applied again when you open Offers, so a change takes effect without a new search.
  - **Value levels** for the rule-based drinking window (`value_mid` = +2 years, `value_high` = +4 years) and the filter's quick price ranges.
  - **Own barcode prefix** (`own_barcode_prefix`), **AI language** (`ai_language`) and the Excel **sheet names** (`import_wine_sheet`, `import_stock_sheet`).
- Price and value amounts default per currency (e.g. 27 EUR / 200 DKK per bottle for offers) when left at 0.
- Excel import reads English sheet and column names (*Wines*, *Stock*, Description, Vintage, List price …) as well as the legacy Danish ones.
- Offer prices are stored without a currency in the field names; earlier searches are still shown (in DKK).
- The remaining Danish words in the UI and AI prompts are now English.

# 1.32.1
- The stock box (In / Out) is always at the top of a wine, above the description.

# 1.32.0
- Typing anywhere outside a field (or scanning with a USB scanner) goes straight into the search, on any tab; an open wine without unsaved changes is closed first.
- A scanned (or typed) barcode of a known wine opens it in check-out mode: stock first with **Out** focused, so Enter takes a bottle out and closes the wine.

# 1.31.1
- AI lookups retry by themselves (after 6 and 24 seconds) when Google answers "high demand", and show what went wrong instead of "HTTP Error 500": Google busy, or today's free quota used up.

# 1.31.0
- Default sort (by peak): wines in stock that should be drunk soon come first: drinking window ending this or next year ("Drink soon"), or peak ending this or next year. Soonest first, then the rest by end of peak. Wines without a barcode still come before everything else.

# 1.30.0
- No more distinction between Excel and app wines: wines without any stock history get a placeholder stock count of 0 bottles dated 2022-01-01 (once for existing wines, and on every Excel import). Only wines created in the app and never stocked show as "New · not in stock yet".

# 1.29.2
- Fix: only wines created in the app that were never in stock count as "New · not in stock yet". Excel-imported wines with 0 bottles are hidden again when "Show wines with 0 bottles" is off.

# 1.29.1
- Label printing removed (labels are printed with a separate app on the phone). The duplicate barcode check still offers "Make my own code", and the code is shown under Barcode in the wine overview.

# 1.29.0
- Saving a wine with a barcode that another wine already has (suppliers sometimes reuse codes across vintages) asks first, and can give the wine its own code (999888777xxx) and print a label for it.
- Barcode labels (62 × 29 mm, EAN-13 with wine name, vintage and producer): "🏷 Print label" in the wine overview and next to the barcode field.
- Wines without a barcode are sorted newest created first.

# 1.28.0
- New wines that were never in stock are always shown in the list ("New · not in stock yet"), even when wines with 0 bottles are hidden.
- An unknown barcode typed or scanned (USB scanner) in the search field first offers to attach it to a wine without a barcode; otherwise a new wine is created as before.

# 1.27.0
- Camera barcode scanning removed everywhere (search field, wine form, check-out mode). Barcodes can still be typed or entered with a USB scanner. Wines without a barcode are still listed first with a "!".

# 1.26.0
- Wines without a barcode are listed first with a "!" marker, and the summary shows how many there are.
- A wine without a barcode shows a "Scan barcode" button at the top; the scanned code is saved right away.
- Camera barcode scanning in the wine form (next to the barcode field and in Smart fill). A code already used by another wine is flagged. For a new wine with nothing else entered, the barcode lookup starts automatically.

# 1.25.1
- Offers: the search agent no longer gives up when it cannot find 4-6 wines that match everything: it may return fewer, and the peak only has to overlap the gap years (its own estimate is fine).

# 1.25.0
- Offers follow your price criteria: at most **200 DKK per bottle** and at least **30 % off** (ideally 40-50 %) the price of one bottle or the original price. The search agent is asked for exactly that.
- Offers that meet the criteria are listed first; others (too dear or too small a discount) are folded away under "Other offers".
- The price at other shops is still looked up and shown, with a "Small saving" label for 15-30 % below other shops.

# 1.24.1
- Offers: the offers that were left out (no product page found) now show their prices (per bottle, quantity, before price, other shops) and a **Search on Google** link, plus the link the agent gave.
- Fixed: the "No offers with a confirmed product page" message was shown as code.

# 1.24.0
- Offers: the price is the offer price per bottle on the offer's terms, with "buying 6" when you must buy several to get it.
- The struck-through "before" price says what it is: an earlier price, the price for 1 bottle, the list price (RRP) or the price at other shops.
- **Is it a real deal?** The search also looks up the lowest price for the same wine and vintage at other Danish shops. Each offer shows "Other shops: 249 DKK (Vinbanden), 36% cheaper here" and a label: **Real deal** (at least 15% below other shops), **Normal price**, **Dearer than other shops**, or **Discount not checked** when no other shop has it. The shop's own discount is struck through when it is not a real saving. Real deals are listed first.
- The price on the shop's page no longer replaces the offer price (a multi-buy offer shows the single-bottle price there); a different page price is just noted.

# 1.23.4
- Offers: the points about each wine are facts about the wine (style, grapes, vintage, ageing potential, critic praise), not about you, your cellar or the price; price, discount and peak are shown separately.
- Fixed: the points were shown as one text in brackets when the agent returned them as a list.
- Offers only for vintage wines (a peak year needs a vintage); prices are per 75 cl bottle, also when the shop sells by the case; "offer ends" is only shown as a date.

# 1.23.3
- Offers: only offers whose product page was found at the shop are listed. The ones left out are named in a small folded list under the search button.

# 1.23.2
- Offers: the text on each offer is now one list of short points: why it fits, drinking window and peak, where the window comes from, when the offer ends, the price on the shop's page and whether the product page was found. Prose answers from the agent are split into points.
- The search agent is asked for short, bulleted reasons and a few words for the window's source.

# 1.23.1
- Fixed: Find offers failed with "The search agent did not return JSON" when the agent wrapped its answer in text or code fences, or the answer was cut off. The answer is now read more robustly (a cut-off list keeps its complete offers), and if there is still no JSON the app asks the agent once more in the same conversation for the JSON only. What the agent answered is written to the app log.
- Offers and Review: sections you unfold stay open while a search or review is running (the page refreshes every few seconds).
- "No offers were found" is also shown when some of the searches failed.

# 1.23.0
- **Easier to read texts**: About, drinking advice, serving and "window based on" are shown as short points with bold labels instead of a block of prose. Older texts are split into one point per sentence. Help texts in the app are short lists too.
- **About the wine** now has points for the **area**, the **estate** (château/domaine) and the **producer**, with a true **anecdote** last when there is one. New lookups write it this way.
- Review tab: **Write About texts** writes the new About text for every wine in stock that does not have it yet (AI only, no web search). Texts are saved right away; the earlier text is kept in the Review list.
- **Critic scores** are shown as large tiles at the top of a wine (tap one to open the review), or a Wine-Searcher link when there are none.
- Filter: **critic score** (any critic, Wine Advocate, Wine Spectator or James Suckling; has a score, 90+, 92+, 94+, 96+). A range like 94-96 counts as 95.
- Filter: the active filters are shown at the top of the filter panel too, each with × to remove it, and "Clear all".
- Offers, "What you buy most": up to 8 styles, each unfolds to show producers, price level, grapes and a table of its sub-regions (bottles bought and in stock).
- Fixed: the "Show wines with 0 bottles" checkbox in the filter panel.

# 1.22.0
- **Swipe back / back button** now works inside the app: it closes the open wine, filter, camera or dialog, or goes back to the previous tab, instead of leaving Wine Cellar. Unsaved changes still ask before the wine closes.
- Offers: every shop link is checked by the app. It opens the page and confirms it is the product page for that wine and vintage; if the link points to a category, a search page or another wine, the app looks for the right product on that page or with the shop's own search. Confirmed offers show "✓ Product page found" and come first. When the wine cannot be found on the shop's site the card says so and the button becomes a search on that shop instead of a wrong link. If the shop's page shows another price, it is shown.
- The search agent is told to give only exact product page URLs.
- Results from earlier searches get their links checked once when the Offers tab is opened.
- Offers tab: **Find offers** and the last search are at the top, followed by the offers; "Peak gaps" and "What you buy most" are folded below and open on tap.

# 1.21.0
- Offers: each wine found now says whether you already have it. "You have this vintage: N bottles" when the same vintage is in the cellar, and "You have other vintages" with each vintage and its bottle count (tap one to open it). The match ignores the vintage and words like Château/Domaine, and uses the producer, so a slightly different name from the shop still matches.
- "Open in cellar" is shown only for the same vintage; for another vintage you get "Add to cellar".

# 1.20.0
- **Filter** button next to the search field: filter the wine list on price (value or price paid, with quick ranges), grape, region, country, vintage, wine type, drinking status and wines with 0 bottles. On phones it opens as a sheet from the bottom, so the list keeps the screen; the button shows how many filters are on.
- Active filters are shown as small chips under the search field; tap one to remove it, or "Clear all". Filters are remembered on the device.
- The country and status dropdowns moved into the filter, which gives the search field the full width on phones.

# 1.19.2
- Fixed: direct-access login was refused for every user, because the login check sent the app token in a header the Supervisor reads as the user's credentials.

# 1.19.1
- Refused direct-access logins are written to the app log with the reason (not in `allowed_users`, or refused by Home Assistant).

# 1.19.0
- Direct access (port 8100) now uses **HTTPS**, so Wine Cellar can be installed as an app in Chrome and Edge, and the camera works there too. The app makes its own certificate for the Home Assistant host's names and IP addresses; install its certificate authority once per device from the link on the login page (see the documentation). The authority can only vouch for local names and private addresses. Plain http is redirected to https.
- Your own certificate from the `/ssl` folder can be used instead (`certfile` / `keyfile`), and extra names or addresses can be added with `extra_hostnames`.
- App icons and a web app manifest for installing the app.

# 1.18.0
- **Direct access with login** on the app's own port (8100): open `http://<home-assistant>:8100` and log in with a Home Assistant user listed under the new `allowed_users` option. Such a user only sees Wine Cellar, not the rest of Home Assistant — Home Assistant only shows app panels in the sidebar to administrators, so this is the way to give a normal user access. The login is checked by Home Assistant; you stay logged in for 90 days, and removing a user from `allowed_users` logs them out at once. A **Log out** button is shown when the app is opened this way.
- The ingress port now only accepts requests from Home Assistant itself.

# 1.17.0
- App files are served from a new path (wc/ instead of static/), so the Home Assistant frontend cache can no longer hand out an old app.js. The page also reports to the app log if the app code did not load.

# 1.16.3
- Browser errors and tab rendering problems are written to the app log, to make problems easier to find.

# 1.16.2
- New wine glass icon: in the app header, as the browser icon and as the app icon in Home Assistant.

# 1.16.1
- Statistics, Offers and Review never stay blank: if a page cannot be shown, the error and a Reload button are shown instead.

# 1.16.0
- Scan a barcode with the phone camera from the search field (also in the Home Assistant app): uses the browser's barcode reader or, where there is none, a built-in reader (ZXing). Frame guide, light button on phones with a torch.
- A scanned wine opens in check-out mode: the stock is shown first and **Out** takes the bottle out and closes the wine.

# 1.15.1
- Offers: a clear message when the Google AI quota is used up.

# 1.15.0
- New **Offers** tab: shows your peak gaps (years where fewer bottles are at peak than you drink in a year) and the styles you buy most. **Find offers** searches Danish wine shops for current offers in your top three styles with a peak in the gap years, sorted by how well they fill the gaps and by discount. "Add to cellar" opens a new wine with the details filled in.

# 1.14.0
- Statistics are based on the peak period: bottles at peak now and past their peak, bottles at peak per year (the coming years), bottles by end of peak (replaces last drinking year) and bottles by status, as in the list.
- New Home Assistant sensor `sensor.wine_cellar_at_peak`.

# 1.13.1
- Drinking windows use the wine's value (normal price) instead of the purchase price, which is often a steep discount. This applies to the rule estimate and to the AI, which is told to ignore the price paid. The "Estimated price" field is now called "Value (DKK, normal price)".

# 1.13.0
- Cleaner wine view, especially on phones: an overview at the top (peak and drinking window, key facts, scores, notes), a compact stock row with − / + and Out / In, and the form folded away under "Edit details". Movements are folded too.
- Unsaved changes show a save bar at the bottom (Discard / Save). Closing with unsaved changes asks Save, Discard or Keep editing.
- Stock changes no longer throw away unsaved edits in the form.
- AI review pauses when the Google AI quota is used up, instead of failing wine after wine. Start it again later to continue.

# 1.12.0
- Review: each suggested value has its own ✓ / ✕, so you can take the peak but keep your own drinking window (or the other way round). "Accept all" / "Reject all" per wine still work.

# 1.11.1
- AI review: resumes where it stopped after a restart; ignores one-year "windows" and peaks that cover the whole drinking window.

# 1.11.0
- New "✨ AI review of the cellar" on the Review page: looks up all wines in stock without a peak in the background and adds drinking window and peak suggestions for review (and fills empty critic scores). Shows progress, can be stopped, and waits and retries when the AI quota is used up.

# 1.10.0
- The wine list shows the peak period instead of the drinking window (the window is shown in small text below) and is sorted by the end of the peak period by default.
- Wines without a peak get an estimated peak from their drinking window (about 30–80 % into the window), marked "peak estimated" and shown as a dashed band, until a real peak is set.

# 1.9.0
- Closing a wine with unsaved changes (or a new wine with data or photos) asks for confirmation.
- Drinking windows are based on the specific wine: producer style and track record, the cuvée level, the vintage character and bottle size. "Window based on" explains what the window rests on.
- The web search looks for published drinking windows from critics and producers; these are used instead of the AI estimate (median of the windows found), with sources.
- New peak window (Peak from/until), shown as a darker band in the list, and a new "At peak" status and filter.

# 1.8.1
- Suggestions are shown as soon as the wine is identified; the web search (prices, critic scores) continues in the background and its results are added when they arrive. Your accept/reject decisions are kept.
- Cancel during the web search keeps the suggestions and only stops the search. Web search time limit 100 s.

# 1.8.0
- Lookups run in the background with live progress (step and seconds), so slow lookups no longer end in "Bad Gateway".
- Cancel a running lookup and fill in the fields yourself; failed lookups show a Retry button.
- "✨ Update with AI" on existing wines: looks the wine up again (using the saved label photo).
- Suggestions are accepted (✓) or rejected (✕) one by one, or all at once; on existing wines accepted values are saved right away.
- Suggestion table fits on phones.

# 1.7.0
- Front/back label buttons open a camera view inside the app (the Home Assistant Android app opened the gallery instead of the camera). "Or choose from gallery" is still available, and the gallery is used automatically if the camera cannot be opened.

# 1.6.2
- The app checks for a new version when it becomes visible (and every 2 minutes) and reloads itself, so an update is picked up even if the Home Assistant app keeps the page open.

# 1.6.1
- Fixed: Smart fill (photo buttons) could show as "not available" if the drawer was opened before the AI status was loaded.
- Static files are cache-busted per version, and the version is shown next to the app name.

# 1.6.0
- Web search step: after the wine is identified, a Home Assistant conversation agent with web search (e.g. a Gemini
  agent with "Enable Google Search tool") looks up Danish prices for one bottle and published critic scores, with links.
  Found prices and scores replace the AI's own guesses; sources are shown with the suggestions.
- New option `search_agent_entity` (default: a conversation agent whose entity ID contains "search"; "none" turns it off).

# 1.5.0
- Two photo buttons: front label (starts the lookup) and back label (updates the lookup with grapes, barcode etc.).
- Smart fill suggests an estimated price for one bottle (DKK, excl. shipping) in "Estimated price".
  The actual purchase price is no longer filled in automatically; you enter it yourself.

# 1.4.0
- Smart fill from a photo: take one or more photos of the bottle and the lookup starts by itself. Invoice text and
  barcode are optional.
- The AI marks the fields it is unsure about (⚠) and explains why; a banner warns when it is not sure it found the
  right wine.
- The first photo is kept as the wine's label photo (stored in Home Assistant's media folder, `wine_cellar`).

# 1.3.0
- New Review tab: suggested changes to existing values (e.g. drinking windows) wait for your approval and can be
  adjusted before you accept them. Empty fields (e.g. critic scores) can be filled in directly, with sources.
- The "Show sold out" filter is now "Show wines with 0 bottles".
- Rule estimate recognises "Burgundy".

# 1.2.1
- Critic links that only point to a front page are dropped, so the Search link is shown instead.

# 1.2.0
- Smart fill: paste invoice text and/or scan a barcode, and the wine is looked up with Home Assistant's AI Task
  (and Open Food Facts for the barcode). Suggestions are reviewed field by field before they are applied.
- Warning when a wine looks like one that is already in the cellar.
- Country dropdown with "Add new", autocomplete for region, producer and shop, grapes as tags.
- Values are normalized on save and import; "Clean up values" lets you merge duplicates, and merges are remembered.
- Critic scores (Robert Parker / Wine Advocate, Wine Spectator, James Suckling) with review links and search links.
- New fields: bottle size and "About the wine".
- Fixed: mobile list layout and the "own" label under the drinking window.

# 1.1.1
- Fixed untranslated "All countries" filter label.

# 1.1.0
- Everything translated to English (code, UI and documentation).
- Renamed the app to Wine Cellar (slug `wine_cellar`); sensors renamed to `sensor.wine_cellar_*`.

# 1.0.1
- Columns U–AA (estimates and drinking advice) are no longer imported from Excel.

# 1.0.0
- First version: wine list with search/sort, stock (in/out/count), drinking windows with auto estimate,
  statistics, Excel import (Vin + Lager sheets) and export. Home Assistant sensors.

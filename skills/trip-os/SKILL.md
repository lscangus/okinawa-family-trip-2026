---
name: trip-os
description: >-
  Build a comprehensive static Trip OS — a phone/iPad-first family itinerary
  PWA with overview vs day views, bottom-dock day flip, live maps, parking and
  accessibility notes, dietary fallbacks, rain/grandma modes, reminders, and
  localStorage progress. Use when creating or extending a trip guide, travel
  itinerary app, family trip plan, day-by-day travel OS, or GitHub Pages travel
  PWA; or when the user mentions trip-os, 行程指南, or Okinawa-style trip guide.
---

# Trip OS

Ship a **single static HTML trip operating system** for a real multi-day trip with elders/kids in the party. Optimize for **on-the-road phones**, not desktop dashboards.

Reference implementation: this repo’s `index.html` + `sw.js` + `manifest.webmanifest`.

## When to use

- New multi-day family / group trip guide
- Upgrading a notes itinerary into an interactive field tool
- Adding wheelchair, diet, rain, map, or reminder systems to an existing guide

## Non-goals

- No backend, auth, or CMS unless the user asks
- No generic travel blog layout
- No inset-card “AI tourism” marketing page as the product

## Architecture (default)

| Piece | Choice |
|-------|--------|
| Host | Static site (GitHub Pages / any static host) |
| UI | One `index.html` (CSS + JS inline or adjacent) |
| Offline | `sw.js` PWA; **network-first for HTML**, cache-first for icons/manifest |
| State | `localStorage` (picks, done, modes, BBQ checks, schedule start) |
| Routing | Hash routes: `#home` overview, `#d16`… day pages, `#shops` utilities |
| Maps | Google Maps embed/dir links + optional OSRM drive timing |
| Weather | Open-Meteo daily forecast (no key) |
| Locale | Match the family’s language; keep place names searchable in local language |

Bump a `CACHE = 'trip-…-vN'` string in the service worker on every meaningful HTML change.

## Product shell

1. **Overview (`#home`)** — brand/title, date range, party constraints, day tiles, week weather, dense intel in `<details>` drawers
2. **Day page (`#dXX`)** — only that day’s slots; sticky/side map on tablet; progress + copy/share
3. **Bottom dock** — day chips, ‹ › flip, overview, Today, PDF/print
4. **Utility section** — shops/supermarkets, tappable phone book (`tel:`)

Hide non-active views with CSS (`view-overview` / `view-day` / `view-shops`) so hidden days take **no scroll space**.

## Information model

Every stop/slot should answer field questions in this order:

1. **When** (fixed flight/register times vs soft windows)
2. **Where** + one-tap Google navigation
3. **Park** (where / free? / unload elder first?)
4. **Access** (wheelchair borrow? stairs? elevator?)
5. **Eat** (dishes + dietary reality + fallback)
6. **Backup** (rain / fatigue / closed day)

### Day article shape

```html
<article class="day" id="d16"
  data-wx-date="YYYY-MM-DD"
  data-wx-place="cityKey"
  data-home="start address"
  data-home-end="end address"
  data-day-start="09:00"
  data-rain-hint="…">
  <header>… date, summary, badges, weather, day-actions …</header>
  <div class="day-split">
    <div class="day-main"><!-- slots --></div>
    <aside class="day-map"><!-- route text, OSRM timing, iframe, open link --></aside>
  </div>
</article>
```

### Slot shape

- `.slot` with optional `data-fixed-time`, `data-critical`, `data-deadline`, `data-drive-mins`, `data-plan-mins`, `data-route-slot`
- Main pick: radio in `.route-pick-main`
- Alternatives: `.alt-box` radios (mark `.rain-prefer` / `.walk-heavy` / `.cliff-spot`)
- Meta rows: 停車 / 輪椅 / Mapcode (tap-to-copy)
- Dietary: `.veg-note` (or allergy note) + at least one workable fallback option

Centralize repeated dense intel (rental pricing, phones, principles) into **one overview drawer**, and point day pages at it with a short tip + open button.

## Required field features

Implement these unless the user explicitly declines:

- [ ] Overview ↔ day hash router + bottom dock day flip (keyboard ←/→, swipe)
- [ ] Today button using **trip timezone** (not only browser local)
- [ ] Per-stop navigation links + day route map that updates from selected radios
- [ ] Done checkboxes + home-tile progress (`localStorage`)
- [ ] Rain mode auto-selects `.rain-prefer` / `data-rain="1"` options
- [ ] Elder/access mode highlights short-walk rules; dims heavy-walk options
- [ ] Critical nodes that do not slide when soft stops are marked done
- [ ] Copy/share day summary (Web Share when available)
- [ ] Reminder mode (Notification + SW message) for upcoming slots
- [ ] Weather strip on tiles + day headers
- [ ] Tappable `tel:` phone book
- [ ] Print/PDF usable stylesheet
- [ ] Dietary constraint pass: every restaurant slot has a note **and** a fallback

## Dietary / accessibility pass (mandatory before “done”)

For each meal slot:

1. Research whether the main restaurant can feed the constrained traveler
2. Annotate honestly (possible with ask / weak / none)
3. Ensure **≥1 selectable fallback** that works (supermarket, vegan café, self-cook, hotel request)
4. For catering/wedding nights: “request in advance” note, not hope-at-the-door

For elders:

1. Prefer unload-first parking notes
2. Mark no-go climbs/long walks
3. Put borrow/rental wheelchair intel in one drawer with prices + reserve links when known

## Build workflow

Copy and track:

```
Trip OS progress:
- [ ] Intake (dates, party, bases, constraints, language)
- [ ] Skeleton shell (overview, dock, day articles)
- [ ] Fill slots chronologically (nav/park/access/eat/backup)
- [ ] Wire maps + localStorage + modes
- [ ] Weather + reminders + SW/manifest
- [ ] Constraint pass (diet, wheelchair, rain, closed days)
- [ ] Browser smoke on phone width + one tablet width
- [ ] Deploy; bump SW cache; hard-refresh verify
```

### Intake questions (ask only what’s missing)

- Dates + cities/bases (where you sleep each night)
- Party (ages, elders, kids, drivers)
- Hard constraints (flights, ceremonies, registrations)
- Soft goals (scenery, shopping, cooking vs restaurants)
- Diet / mobility / language
- Must-avoid places or activities

### Implementation order

1. Shell + sample day
2. All days’ critical spine (arrive / move / ceremony / depart)
3. Meals and backups
4. Maps coordinates (`PLACE_LL` or `data-lat`/`data-lng`)
5. Modes + persistence
6. Drawers for dense intel
7. Polish (next-stop jump, share, tel links, timezone)

## UX rules

- Touch targets ≥ ~44px; bottom padding clears the dock (`--dock-h`)
- One job per section; keep the first overview viewport calm
- Drawers for dense tables (pricing, principles), not a wall of cards
- Day pages must not show other days in the scroll (CSS `display: none !important`)
- Disabled day-flip controls must not navigate
- Fixed-time critical slots must still receive “next stop” highlighting when incomplete

## Deploy checklist

- [ ] `manifest.webmanifest` + icons
- [ ] SW network-first for navigations/`index.html`
- [ ] Cache version bumped
- [ ] Absolute paths avoided for Pages project sites (use `./`)
- [ ] Live URL hard-refreshed (SW can mask old HTML)

## Additional resources

- Data attributes, state keys, and module map → [reference.md](reference.md)
- Prompt examples and acceptance checks → [examples.md](examples.md)

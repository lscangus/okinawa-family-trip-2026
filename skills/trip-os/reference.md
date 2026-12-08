# Trip OS reference

## Repo file layout

```
index.html              # app shell + days + styles + logic
sw.js                   # PWA worker (bump CACHE on HTML changes)
manifest.webmanifest    # install metadata
icon-192.png
icon-512.png
```

Keep the trip OS static unless the user asks for a framework.

## Hash routes

| Hash | Body class | Shows |
|------|------------|--------|
| `#home` / empty | `view-overview` | `.trip-home` only |
| `#d16`… | `view-day` | matching `article.day.is-active-day` |
| `#shops` | `view-shops` | shops/utilities section |

`setAppView(hash)` should: toggle body classes, mark active day + dock chip, refresh that day’s map/progress, sync dock height CSS var, scroll to top.

## `localStorage` state shape

Key example: `okinawaTrip2026` (name per trip).

```json
{
  "picks": { "d16-s1": "Place query string" },
  "done": { "d16:0": true },
  "doneAt": { "d16:0": 930 },
  "bbq": { "豆腐／厚揚げ": true },
  "modes": { "grandma": false, "rain": false, "remind": false },
  "scheduleStart": { "d17": "09:30" },
  "preRainPicks": {},
  "reminded": {}
}
```

`doneAt` minutes-from-midnight drive live rescheduling of soft stops; never move `data-fixed-time` / critical flight-register nodes.

## Important data attributes

### On `article.day`

| Attr | Role |
|------|------|
| `id` | `d16` style day id |
| `data-wx-date` | `YYYY-MM-DD` for weather + “is trip day” |
| `data-wx-place` | key into weather place map |
| `data-wx-label` | UI label |
| `data-home` / `data-home-end` | route anchors |
| `data-fixed-start` | `\|`-separated forced early waypoints |
| `data-day-start` | soft schedule start |
| `data-deadline` | day-level must-end clamp |
| `data-rain-hint` | banner copy when rain mode on |
| `data-schedule="live"` | enable live schedule rewriting |

### On `.slot`

| Attr | Role |
|------|------|
| `data-route-slot` | groups radios; persists pick |
| `data-fixed-time` | immovable clock time |
| `data-critical` / `data-critical-label` | red-tag mission node |
| `data-deadline` / `data-arrive-deadline` / `data-leave-by` / `data-open-at` | clamps |
| `data-drive-mins` / `data-plan-mins` | planning defaults before OSRM |

### On radios

| Attr | Role |
|------|------|
| `value` | Google/OSRM query string |
| `data-label` | short route label |
| `data-lat` / `data-lng` | preferred coordinates |
| `data-rain="1"` | rain-mode candidate |

Mark containers `.rain-prefer`, `.walk-heavy`, `.cliff-spot`, `.grandma-flag` for mode styling.

## Feature modules (JS)

Implement as cohesive functions inside one IIFE:

1. **Maps** — `dayPoints` → embed/open URLs; `PLACE_LL` fallback; OSRM legs
2. **Progress** — checkbox ↔ `state.done` ↔ tile `data-home-progress`
3. **Live schedule** — rebuild soft times after done stamps; keep fixed nodes; mark `.is-next`
4. **Modes** — grandma / rain / remind toggles + rain pick swap/restore
5. **Reminders** — Notification permission; SW `show-reminder` / click focus
6. **Weather** — Open-Meteo daily; tile chips + wet styling
7. **Router/dock** — hashchange, flip controls, Today in trip TZ, swipe/keyboard
8. **Share/copy** — day summary; Mapcode tap-to-copy
9. **Drawers** — `openHomeDrawer(id)` returns to overview and expands `<details>`

## Service worker rules

- Cache name includes version: `trip-name-vN`
- `install` → precache manifest/icons → `skipWaiting`
- `activate` → delete old caches → `clients.claim`
- Navigations / `index.html`: **network-first**, put copy in cache, offline fallback
- Other GETs: cache-then-network
- Handle `notificationclick` + `message` for reminders

## Drawer pattern

Use overview `<details class="home-drawer" id="…">` for:

- Accessibility / wheelchair rental pricing + reserve links
- Full-trip map + lodging + usage principles
- Any table-dense intel that would clutter day pages

Day pages keep a **short tip** + button that calls `openHomeDrawer`.

## Constraint annotation pattern

```html
<p class="veg-note"><strong>素食</strong>：…honest status… → <b>Fallback</b>.</p>
<span class="dish is-veg">…</span>
```

Same idea for allergens: dedicated note class + fallback radio.

## Coordinate hygiene

- Prefer `data-lat`/`data-lng` on the selected radio
- Maintain a `PLACE_LL` dictionary for fixed anchors (airport, homes, major sights)
- De-dupe consecutive identical route points before embedding

## Phone book

Render numbers as `<a class="tel" href="tel:…">` with digits-only href. Include emergency, rental, hotels, key restaurants, specialty (vegan / wheelchair) contacts.

# Trip OS examples

## Starter prompt (user → agent)

```text
Build a Trip OS for our family trip:
- Dates: 2026-12-16 to 2026-12-23
- Party: 6 adults including 85yo grandma (wheelchair-friendly)
- One traveler is vegetarian
- Bases: Nago 16–18 nights, Yomitan 19–22 nights
- Language: Traditional Chinese
- Cook most dinners; scenery + light shopping
- Hard nodes: HX658 arrive 15:20 Naha; wedding 22nd at Alivila; depart HX657 16:20
- Static GitHub Pages PWA, phone-first
```

## Acceptance checks

After building or editing, verify:

1. Overview loads; day tiles show weather or a clear offline/error state
2. Tapping a day shows **only** that day; dock ‹ › flips neighbors
3. Selecting an alt radio updates map route text + embed
4. Checking “完成” updates day progress and overview tile counts
5. Rain mode flips eligible slots to indoor/rain picks
6. Every restaurant slot has a dietary note **and** a selectable fallback
7. Wheelchair/diet dense intel lives in one overview drawer
8. Phones are tappable; Mapcodes copy
9. SW cache version bumped; hard refresh shows new HTML on the deployed URL

## Mini prompts for iteration

**Add a meal fallback**

```text
20th lunch main is a seafood canteen with no veg main.
Add We are Vegan (Yomitan, open Sun) as a map-selectable fallback
and a green 素食 note on the main restaurant.
```

**Centralize repeated tips**

```text
Wheelchair tips are duplicated on overview and several days.
Merge into one overview drawer with pricing + reserve links;
day pages only keep a short tip + open-drawer button.
```

**Field UX polish**

```text
Add 下一站 jump, Japan timezone for Today/reminders,
tel: links for the phone book, and fix disabled day-flip so it does not navigate.
```

## What “comprehensive Trip OS” means

Not a brochure. A field tool that answers, without scrolling the whole week:

- Where do we go next?
- How do we drive/park there?
- Can grandma / the vegetarian / rain still make this stop work?
- What is immovable today?
- Who do we call?

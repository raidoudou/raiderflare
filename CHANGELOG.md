# Changelog

RaiderFlare was called **ARC Raiders Edge** before 1.6.0. Its Store id stays `arc-raiders`.

## RaiderFlare 1.13.2 and FlareSync 1.8.1 (2026-12-08)

- RaiderFlare: in the Edge Island's dots and recent pop-ups, a reminder's condition icon is no longer cut: the new
  Ceasefire icon, wider than the others, lost both its sides, and the others touched the edge of the circle.

## RaiderFlare 1.13.1 and FlareSync 1.8.1 (2026-12-06)

- RaiderFlare: with Raidtech Edge Hub 0.16.14 or later, FlareSync's sync pop-ups show in the hub's Edge Island while
  RaiderFlare is open too (on every tab), instead of the small pill in the top bar.
- FlareSync: after a raid, it looks for it on ArcTracker 15 and 30 seconds after the end (then at 1, 2, 3 and 5
  minutes as before), so the new raid, stash and quests usually show within half a minute. The hub's log says when a
  match ended and when the new raid was found.

## RaiderFlare 1.13.0 and FlareSync 1.8.0 (2026-12-06)

Next to other islands (Raidtech Edge Hub 0.16.5 or later), both islands go compact:

- RaiderFlare: in a raid, shield and health as two rings around your health, then your magazine; downed, a red ring
  around a "!"; a condition reminder, its icon in a ring that empties until it starts, and the countdown.
- FlareSync: the pop-up's glyph alone, in a ring that empties over the pop-up's time. The text stays in the control
  panel's recent list.

## RaiderFlare 1.12.0 and FlareSync 1.7.0 (2026-12-06)

With Raidtech Edge Hub 0.16.1 or later, both use the Edge Islands drawn by the hub:

- RaiderFlare: the raid HUD (shield, health, voice, ammo) and the map condition reminders show in an Edge Island,
  placed away from buttons and text and ordered with the other Edges. Being downed becomes an alert that goes first;
  a reminder can be swiped away and stays in the control panel's recent pop-ups.
- FlareSync: sync pop-ups have their own Edge Island. They can now show next to the raid HUD; turn on **Quiet while
  playing** in the island settings to keep them for later. RaiderFlare's top bar still shows them.
- FlareSync 1.7.0 needs RaiderFlare 1.12.0.

## RaiderFlare 1.11.0 and FlareSync 1.6.0 (2026-12-06)

The game's own pictures and data, from [Teralix42/ArcRaidersAssets](https://github.com/Teralix42/ArcRaidersAssets):

- ARC on each map: the silhouette the game shows when you ping them; opened, their codex photo and their frame's
  health (from the game's balancing files).
- Destination card: the game's illustration of the map, or of the condition on now. **See the map** opens the in-game
  map, whole: drag to move, pinch or double tap to zoom.
- The favorite reminder shows the condition's illustration behind its name.
- French condition names are the game's own (Lush Blooms is « Saison des récoltes », Hidden Bunker « Bunker secret »,
  Close Scrutiny « Observation accrue »…), with the newer conditions (Acid Rain, Heat Wave, Toxic Swamp…).
- FlareSync: each quest shows its trader's portrait.

## RaiderFlare 1.10.0 (2026-12-06)

- The emote wheel shows each emote's icon and its in-game name, in English or French (icons and names from
  [Teralix42/ArcRaidersAssets](https://github.com/Teralix42/ArcRaidersAssets)). An emote without an icon keeps its
  name alone.

## FlareSync 1.5.3 (2026-12-06)

- Home, Last raid: the map's name shows in full (the stats under it no longer squeeze it), and the stats sit in two
  columns so all of them fit.

## RaiderFlare 1.9.1 (2026-12-06)

- Not in a raid: the banner's arrow sits in the middle of its square and its nudge stays inside it.

## FlareSync 1.5.2 (2026-12-06)

- The menu's buttons (Home to Raids) are bigger: the credit line moved to the bottom right corner of the page.
- Picking a page no longer makes its button spill past the menu for a moment.

## FlareSync 1.5.1 (2026-12-06)

- Needed items count the research perks whose Research Station task is in progress, as ARC Tracker's overlay does
  (they come after what you can research now). A perk whose task has not started still asks for nothing.
- Your name and level in RaiderFlare's top bar are bigger, and the level shows on its yellow badge again.

## RaiderFlare 1.9.0 and FlareSync 1.5.0 (2026-12-06)

- RaiderFlare: **ARC here** knows all 24 ARC (ARC Turbine, Vaporizer, Firefly, Bully, Skulker, Comet and Hydra are
  new) on every map, Riven Tides and Pendola Pass included, with their official French names. Each row tells how the ARC
  moves (flying, ground, stationary), how tough it is (fragile to heavy) and how many spawn there; it turns orange when a
  condition on now brings more of them. Bosses come with their own conditions (the Queens on Riven Tides), Hydras with
  ARC Frigate. Touched: the weak point, how far it spots you, and the XP. ARC data from arctracker.io/arc.
- FlareSync: **Where to find** names the new ARC too (Skulker, Bully, ARC Turbine…), tells how tough the ARC is instead
  of its old threat level, and lists the least tough ARC first for common ARC materials.

## RaiderFlare 1.8.0 and FlareSync 1.4.0 (2026-12-06)

- RaiderFlare: the map card has an **ARC here** list beside **Coming up**: the ARC met on that map, most dangerous
  first, with their kind and threat; touch one for its weak point and the XP it gives. Bosses show when their condition
  is on (Matriarch, the Queen with Harvester). ARC data from RaidTheory's arcraiders-data (MIT), French names from the
  game's item names.
- FlareSync, Needed items: each card tells the stash slots and kilos what is left takes, and how many you can **craft**
  now. **Where to find** adds the ARC's threat and weak point (and its maps when it roams one or two), the easiest ARC for
  common ARC materials, crafting (or the station level it needs), and traders' daily limits and level.
- FlareSync: a new **Upgrades** page: the weapons you own that you can upgrade, ready ones first, with the cost against
  your stash and the items an upgrade asks first.

## FlareSync 1.3.0 (2026-12-06)

- Uses ARC Tracker's PC app data on this PC (read-only) for what its API does not give: your real level, the items
  you track in its overlay, the quests the game has in progress, the Research Station's states and the raid totals its
  overlay shows.
- Needed items: a **Tracked** filter; tracked items count in the items to find.
- The tab updates when ARC Tracker's app saves new data, without asking ArcTracker's API again.
- Without ARC Tracker's PC app, FlareSync works as before, from the API alone.

## FlareSync 1.2.0 (2026-12-06)

- Numbers as ArcTracker's overlay counts them: the stash value and slots are ArcTracker's own; quests in progress count
  only the open ones, Research Station tasks apart; items to find count open quests and the weapon perks you can
  research now; raid totals cover your whole history (older raids are read a few pages per refresh), XP from the score.
- The level is no longer shown when ArcTracker does not know it (its API answers 1).
- New pages: **Projects** (phase by phase, handed in and in the stash, rewards), **Research** (perks, blueprints,
  designs; available, needs a task, researched) and **Stash** (categories, items by value, loadout), which replaces
  "Sell or recycle".
- Needed items: a Research filter and **Where to find** (the ARC that drops it, kinds of places, traders).
- Quests: a Research tasks filter. Raids: value brought back and its average, a chart of the last 40 raids, Pendola
  Pass and Riven Tides named.
- The personal key may have the new `blueprints:read` scope (optional).

## FlareSync 1.1.0 (2026-12-06)

- RaiderFlare's look: the sub-pages in a menu on the left like the map list (counts of items to find and quests ready
  beside them), panels, section titles and tags of RaiderFlare, the last raid, the raid and the quest touched as cream
  cards like the destination card.
- No page scrolls any more: long lists turn pages sized to the screen (‹ › buttons or a swipe); quests open beside the
  list; "Fully owned" is a filter; the sort is one button.
- Text and numbers aligned: names on the left, counts and values in a column on the right.

## FlareSync 1.0.2 (2026-12-06)

- Everything in the FlareSync tab is about 35% bigger: text, buttons, cards, item pictures and spacing.

## FlareSync 1.0.1 (2026-12-06)

- A clear message with Try again when FlareSync does not run or answer on the PC; items to recycle valued by what they
  give; the stash value counts the overflow; "synced X ago" also moves after each match; pop-ups wait until they can be
  seen; a slimmer pop-up in RaiderFlare's top bar. Raidtech Edge Hub 0.14.1 makes add-on installs safer.

## 1.7.0 (2026-12-06)

- Add-ons: RaiderFlare shows the tabs of its add-ons next to Raid and Map conditions, and their pop-ups in the Edge
  Island. Needs Raidtech Edge Hub 0.14.0.
- First add-on in the Store: **FlareSync 1.0.0**, your ArcTracker account on the Xeneon (needed items, keep / sell /
  recycle, quests, workshop, projects, last raids). See the README for the two-key setup.

## 1.6.2 (2026-12-05)

- A one-color logo for the dock and the home screen (the flare, its trail and its glow); the Edges app and the Store keep the color logo.

## 1.6.1 (2026-12-05)

- A lighter night-blue icon that stands out on the Store's dark cards.

## 1.6.0 (2026-12-05)

- Renamed **RaiderFlare**, an unofficial Edge for ARC Raiders not affiliated with Embark Studios, with its own logo and a night-blue frame.

## 1.5.7 (2026-12-05)

- Radar background behind every page: one arc at a time in one of the game's four colors, from a random direction, with a switch in the settings (on by default).

## 1.5.6 (2026-12-05)

- Animations everywhere (pages, map labels, destination card, hour cards, raid panels and slots, stars, banner), with a switch in the settings to turn them off.

## 1.5.5 (2026-12-05)

- Settings with the game's switches, laid out across the width in landscape, larger.

## 1.5.4 (2026-12-05)

- The picked map turns yellow (a star when a favorite is on there); larger text, tabs and buttons; card buttons side by side.

## 1.5.3 (2026-12-05)

- In landscape the destination card takes the width, the next conditions in two columns, all in view.

## 1.5.2 (2026-12-05)

- Bottom buttons as white pills with icons; a star to favorite a condition on both views; a favorite in progress shines on the map labels.

## 1.5.1 (2026-12-05)

- "Not in a raid" as a large banner after the game's PLAY button.

## 1.5.0 (2026-12-05)

- Map conditions after the game's destination screen (maps on a relief, countdown rings, destination card), list view by hour with the same cards.

## 1.4.0 – 1.4.3 (2026-12-05)

- Redrawn after the game's menus and HUD: shield in four segments with damage trails, stamina from both ends, emote wheel, Raider and Quick use as the game's menu windows.

## 1.3.0 (2026-12-05)

- The Edge comes to the front when a match starts; choose the raid keys; low ammo alert; photo camera controls.

## 1.2.0 – 1.2.2 (2026-12-05)

- Raid mode from the game (vitals, ammo, keys, emotes, island); map conditions from Embark, MetaForge as a backup; tap a voice key to keep it open, hold to talk.

## 1.0.0 – 1.1.0 (2026-12-05)

- Map conditions by region, favorites and a reminder island.

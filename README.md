<p align="center">
  <img src="assets/banner.svg" alt="RaiderFlare: an unofficial ARC Raiders companion for the CORSAIR XENEON EDGE" width="100%">
</p>

# RaiderFlare

**RaiderFlare** puts ARC Raiders on your **CORSAIR XENEON EDGE**. In a raid: your health, shield, stamina, ammo and
carry load, with the flashlight, map, inventory, push-to-talk and emote keys under your finger. Between raids: the map
conditions of your region, with a reminder before your favorites.

It is an **Edge** for [Raidtech Edge](https://github.com/raidoudou/raidtech-edge), the free touch hub for the Xeneon
Edge, installed in one tap from its **Store**.

> RaiderFlare is an unofficial fan-made companion, **not affiliated with, endorsed or sponsored by Embark Studios**.
> ARC Raiders and its names, icons and map conditions belong to Embark Studios.

<p align="center">
  <img src="assets/raiderflare-demo.gif" alt="RaiderFlare on the Xeneon Edge: shots, damage on the shield and health, the flashlight, a reload, an emote, the map conditions with where ARC is and See the map, then the island on the home screen" width="100%">
</p>

<p align="center"><sub>Demo with a simulated raid. <a href="assets/raiderflare-demo.mp4">Full-size video (2560 × 720)</a></sub></p>

## In a raid

<p align="center">
  <img src="assets/raid.png" alt="Raid page on the Xeneon Edge: shield, health, stamina and carry load bars, ammo counter, quick use keys and the emote wheel" width="100%">
</p>

- **Shield** in four segments with damage trails, **health**, **stamina** and **carry load**, read live from the game
- **Ammo** and reserve, with a low ammo alert
- **Quick use** keys: flashlight, map, inventory, HUD, pings, party and proximity voice (tap to keep open, hold to talk)
- The **emote wheel**, each emote with its icon and its in-game name (icons from
  [Teralix42/ArcRaidersAssets](https://github.com/Teralix42/ArcRaidersAssets)), and the photo camera controls
- The Edge comes to the front by itself when a match starts
- On the other pages of the Xeneon, the raid stays in an **Edge Island**: shield, health, voice and ammo, turning red
  when you are downed; tap it to come back. With Raidtech Edge Hub 0.16.1 or later, the hub draws it with the other
  Edges' islands (being downed goes first) and keeps it off buttons and text; next to other islands it goes compact
  (shield and health as two rings, then your magazine). Set it up in the control panel's **Edge Islands** card

## Between raids: map conditions

<p align="center">
  <img src="assets/maps.png" alt="Map conditions on the Xeneon Edge: the maps of the region with their current conditions, the destination card and the next conditions by hour" width="100%">
</p>

- Every map with its current condition and a countdown ring, the next ones by hour
- The destination card shows the game's picture of the map or of the condition on now; **See the map** opens the
  in-game map (drag, pinch, double tap to zoom)
- Star a condition to make it a **favorite**: a reminder pops up in the Edge Island before it starts (swipe it away to
  close it; it stays in the control panel's recent pop-ups)
- A list view by hour, your region picked by itself
- On each map's card, the **ARC met there**, all 24 of them (bosses and the Frigate's Hydras when their condition is
  on), toughest first: how they move, how tough they are, how many spawn there and whether a condition on now brings
  more, each with the silhouette the game pings it with; touched, its photo, the weak point, its frame's health, how
  far they spot you and the XP they give
- Map conditions from Embark, MetaForge as a backup; ARC data from
  [RaidTheory/arcraiders-data](https://github.com/RaidTheory/arcraiders-data) and [arctracker.io](https://arctracker.io);
  the game's pictures, frame health and French names from
  [Teralix42/ArcRaidersAssets](https://github.com/Teralix42/ArcRaidersAssets)

<p align="center">
  <img src="assets/raid-portrait.png" alt="Raid page in portrait" width="32%">
  &nbsp;
  <img src="assets/maps-portrait.png" alt="Map conditions in portrait" width="32%">
</p>

Landscape or portrait, with or without animations and the radar background (both can be turned off in the settings).

## Add-on: FlareSync

**FlareSync** is a RaiderFlare add-on that shows your [ArcTracker](https://arctracker.io) account on the Xeneon, in a
third tab next to Raid and Map conditions. Your name and level stay in the top bar, with the time of ArcTracker's last
sync.

<p align="center">
  <img src="assets/flaresync-demo.gif" alt="FlareSync on the Xeneon Edge: the home page, needed items with Where to find, then quests, projects, research, upgrades, stash and raids" width="100%">
</p>

<p align="center"><sub>Demo with a made-up account. <a href="assets/flaresync-demo.mp4">Full-size video (2560 × 720)</a></sub></p>

### Home

<p align="center">
  <img src="assets/flaresync-home.png" alt="FlareSync home: quests ready to hand in, quests in progress, items still to find, stash slots and value, the last raid and the workshop levels" width="100%">
</p>

Quests ready to hand in and in progress, what is still to find, your stash, the **last raid** (outcome, profit, XP,
kills, duration) and your **workshop** levels. Each block opens its page.

### Needed items, and where to find them

<p align="center">
  <img src="assets/flaresync-where.png" alt="Needed items with Where to find on: for each item, the ARC that drops it with its toughness and weak point, crafting, the kinds of places, and the room it takes" width="100%">
</p>

- What your open quests, workshop upgrades, projects and research still need, minus your stash and loadout, soonest
  first. Filters by need (quests, workshop, projects, research, the items tracked in ARC Tracker's overlay), and the
  items you already have in full
- Research counts the weapon perks you can research now and those whose Research Station task is in progress, as ARC
  Tracker's overlay does
- Each card tells the **stash slots and kilos** what is left takes, and how many you can **craft** now
- **Where to find**: the ARC that drops the item (how tough it is, its weak point, its maps when it roams only one or
  two; the easiest ARC first for common ARC materials), crafting or the station level it needs, the kinds of places it
  lies in, and the traders that sell it with their limits

### Quests, projects and research

<p align="center">
  <img src="assets/flaresync-quests.png" alt="Quests in progress with their objectives and rewards" width="49%">
  &nbsp;
  <img src="assets/flaresync-projects.png" alt="A project phase by phase: what each phase asks and what your stash holds" width="49%">
</p>

- **Quests** in progress, step by step, and the Research Station's tasks apart
- **Projects** phase by phase: what each asks, what is handed in, what your stash holds, the rewards
- **Research**: weapon perks, blueprints and outpost designs, what you can research now and what waits for a task

<p align="center">
  <img src="assets/flaresync-research.png" alt="Research: weapon perks, blueprints and designs with their state and cost" width="49%">
  &nbsp;
  <img src="assets/flaresync-upgrades.png" alt="Upgrades: the weapons you own that you can upgrade, with the cost against your stash" width="49%">
</p>

- **Upgrades**: the weapons you own that you can upgrade (I into II…), ready ones first, with the cost against your stash

### Stash and raids

<p align="center">
  <img src="assets/flaresync-stash.png" alt="Stash: slots and value, categories, items by value and the loadout" width="49%">
  &nbsp;
  <img src="assets/flaresync-raids.png" alt="Raids: totals, raids per map, a chart of the last 40 raids, recent raids and one raid's stats and loot" width="49%">
</p>

- **Stash**: ArcTracker's slots and value, its categories, your items by value and your loadout
- **Raids**: totals over your whole history (profit, value brought back, raids per map), a chart of the last 40, and
  each raid's outcome, stats and loot. A pop-up shows in the Edge Island after each match, and in RaiderFlare's top
  bar. It can show next to the raid HUD; turn on **Quiet while playing** in the Edge Islands card to keep it for later

### Setup

FlareSync reads ArcTracker's official API with **your own keys**, which stay on your PC (they never reach the Xeneon):

1. On arctracker.io, open the **Developer Dashboard** and register an app (any name, e.g. "My FlareSync"). Copy its
   app key (`arc_k1_…`).
2. In **Settings → Developer access**, create a personal key (`arc_u1_…`) with the read scopes `profile`, `stash`,
   `loadout`, `quests`, `hideout`, `projects`, `rounds` and `blueprints` (a key without `blueprints` still works; the
   Research page then cannot tell which blueprints you learned).
3. In the FlareSync tab, tap **Enter my keys**: `keys.json` opens in Notepad on the PC. Paste both keys and save.

Your data is as fresh as ArcTracker's own sync. FlareSync refreshes every 10 minutes and after each match, well under
ArcTracker's rate limit.

If **ARC Tracker**, ArcTracker's PC app (with ARC Tracker Link), runs on the same PC, FlareSync also reads what it keeps there,
read-only: your real level, the items you track in its overlay, the quests the game has in progress, the Research
Station's states and the raid totals its overlay shows. Without it, FlareSync works from the API alone.

> FlareSync is unofficial, **not affiliated with ArcTracker or Embark Studios**. Data: ArcTracker; ARC data from
> [arctracker.io](https://arctracker.io/arc) and [RaidTheory/arcraiders-data](https://github.com/RaidTheory/arcraiders-data) (MIT).

## Install

1. Install **[Raidtech Edge Hub](https://github.com/raidoudou/raidtech-edge/releases/latest)** 0.14.0 or newer on your
   PC (Windows 10 or 11, no iCUE needed).
2. On the Xeneon, open the **Store**, pick **RaiderFlare**, tap **Install**.
3. Start ARC Raiders: the raid page fills in by itself. Map conditions work even when the game is closed.
4. Optional: on RaiderFlare's Store sheet, under **Add-ons**, install **FlareSync** (needs Raidtech Edge Hub 0.14.0
   and RaiderFlare 1.7.0 or newer).

Updates come through the Store.

## Source code

RaiderFlare is built from the [Raidtech Edge repository](https://github.com/raidoudou/raidtech-edge)
([`modules/arc-raiders`](https://github.com/raidoudou/raidtech-edge/tree/main/modules/arc-raiders)), because it shares
the hub's packages. The files the Store installs are in the
[catalogue](https://github.com/raidoudou/raidtech-edge-modules/tree/main/modules/arc-raiders), each one checked against
its SHA-256 before it is installed. Its Store id stays `arc-raiders`.

Bugs and ideas: [issues](https://github.com/raidoudou/raiderflare/issues). Changes: [CHANGELOG](CHANGELOG.md).

## License

[MIT](LICENSE), for RaiderFlare's own code and art. ARC Raiders is a trademark of Embark Studios. CORSAIR and XENEON are
trademarks of CORSAIR. RaiderFlare is not affiliated with either.

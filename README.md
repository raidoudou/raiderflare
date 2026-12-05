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
  <img src="assets/raiderflare-demo.gif" alt="RaiderFlare on the Xeneon Edge: shots, damage on the shield and health, the flashlight, a reload, an emote, the map conditions, then the island on the home screen" width="100%">
</p>

<p align="center"><sub>Demo with a simulated raid. <a href="assets/raiderflare-demo.mp4">Full-size video (2560 × 720)</a></sub></p>

## In a raid

<p align="center">
  <img src="assets/raid.png" alt="Raid page on the Xeneon Edge: shield, health, stamina and carry load bars, ammo counter, quick use keys and the emote wheel" width="100%">
</p>

- **Shield** in four segments with damage trails, **health**, **stamina** and **carry load**, read live from the game
- **Ammo** and reserve, with a low ammo alert
- **Quick use** keys: flashlight, map, inventory, HUD, pings, party and proximity voice (tap to keep open, hold to talk)
- The **emote wheel**, and the photo camera controls
- The Edge comes to the front by itself when a match starts

## Between raids: map conditions

<p align="center">
  <img src="assets/maps.png" alt="Map conditions on the Xeneon Edge: the maps of the region with their current conditions, the destination card and the next conditions by hour" width="100%">
</p>

- Every map with its current condition and a countdown ring, the next ones by hour
- Star a condition to make it a **favorite**: a reminder pops up on the Edge before it starts
- A list view by hour, your region picked by itself
- Map conditions from Embark, MetaForge as a backup

<p align="center">
  <img src="assets/raid-portrait.png" alt="Raid page in portrait" width="32%">
  &nbsp;
  <img src="assets/maps-portrait.png" alt="Map conditions in portrait" width="32%">
</p>

Landscape or portrait, with or without animations and the radar background (both can be turned off in the settings).

## Install

1. Install **[Raidtech Edge Hub](https://github.com/raidoudou/raidtech-edge/releases/latest)** 0.12.4 or newer on your
   PC (Windows 10 or 11, no iCUE needed).
2. On the Xeneon, open the **Store**, pick **RaiderFlare**, tap **Install**.
3. Start ARC Raiders: the raid page fills in by itself. Map conditions work even when the game is closed.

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

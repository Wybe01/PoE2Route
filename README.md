**English** | [Русский](README.ru.md)

# PoE2 Route

A free campaign route overlay for **Path of Exile 2**, made for players going through the campaign for the first
times. It shows on top of the game what to do in the zone you are in and where to go next — and it follows you by
itself, from the game's log file.

![Overlay](screenshots/overlay-en.png)

**[⬇ Download the latest version](https://github.com/Wybe01/PoE2Route/releases/latest)** — Windows 10/11, free.

## What it does

- **Route overlay.** The current zone, its story steps, optional tasks with their rewards (passive points, Spirit,
  resistances, life…), a boss tip and the next zone. Acts 1–4 and Interludes 1–3.
- **Follows you by itself.** The zone, your character and level come from the game's own log file (`Client.txt`).
  Story steps are ticked off when the game logs them (for example, an NPC thanking you) or when you move on along
  the route; rewards are ticked off when you receive them.
- **Three modes.** Speedrun (story only), Story + bonuses (everything that gives permanent power), Everything.
  Any optional task can be switched on or off.
- **Several characters.** Each one keeps its own progress and run timer; the program recognises who you are playing.
- **Builds.** One button picks a leveling build for your class from fresh guides — or paste a Path of Building
  link from Maxroll, poe.ninja, pobb.in. It shows which gems and supports to use now and what comes next, and puts
  the passive plan into the game's own Build Planner.
- **English and Russian**, with zone and item names as in the game client.

| Route window | Build page |
|---|---|
| ![Route window](screenshots/route-en.png) | ![Build page](screenshots/build-en.png) |

## Install

1. Download `PoE2Route-<version>.zip` from [Releases](https://github.com/Wybe01/PoE2Route/releases/latest).
2. Unzip it into a folder you can write to, for example `Documents\PoE2 Route` (not Program Files — otherwise it
   can't update itself).
3. Run `PoE2Route.exe`. The route window opens and an icon appears in the tray.
   Windows may show a blue *“Windows protected your PC”* window the first time — the program isn't signed with a
   paid certificate. Click *More info → Run anyway*.
4. In the game set the display mode to **Windowed Fullscreen** — otherwise nothing can be shown on top of the game.

Updates come by themselves: the program checks this page's latest release and installs a new version on the next
start. Every update is signed — a changed or broken file is refused.

Hotkeys: `Ctrl+F1` hide the overlay, `Ctrl+F2`/`Ctrl+F3` previous/next zone, `Ctrl+F4` lock (clicks go through),
`Ctrl+F5` route window, `Ctrl+F6` build card. More in `README.en.txt` inside the zip.

## Is it safe? Is it allowed?

- It only **reads the game's log file** (`Client.txt`) and settings file, like other popular PoE overlays.
  It does **not** read the game's memory, change game files, or press keys or click for you.
- No accounts, no ads, no telemetry. It goes online only to check for updates here, and to download a build
  when you paste a build link yourself.
- Your progress stays on your computer, in `%APPDATA%\PoE2Route`.
- To check a download, compare it with `SHA256SUMS.txt` in the release.

## Free — and only from here

PoE2 Route is free. The only official download is this page:
**https://github.com/Wybe01/PoE2Route**. If someone sells it to you, or offers it somewhere else, it's not from me —
and it may be changed. See [LICENSE](LICENSE.txt).

Found a bug or have an idea? Open an [issue](https://github.com/Wybe01/PoE2Route/issues) — a screenshot helps.

## Credits

- Passive tree and gem data: [Path of Building Community (PoE2)](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2), MIT license.
- Leveling plans are learned from public build guides (mostly [Maxroll](https://maxroll.gg/poe2/build-guides));
  the program links to the guide it uses.
- Russian names: official pathofexile.com trade data and [poe2db.tw](https://poe2db.tw/ru/).

See [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES.txt).

---

PoE2 Route is a fan-made tool by Wybe01. This product isn't affiliated with or endorsed by Grinding Gear Games
in any way. Path of Exile is a trademark of Grinding Gear Games.

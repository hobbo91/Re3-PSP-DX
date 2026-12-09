# Re3-PSP-DX

**GTA III for the PSP.**

A port of the re3 game code with its own PSP renderer, and a converter that turns your PC copy of the game into PSP data. No game files are included.

[Download the latest release](../../releases/latest)

---

## What it does

* Runs on **every PSP**: 1000, 2000, 3000 and Go, from one EBOOT
* **30 fps** cap as on PS2, with the PS2 version's trails and car reflections
* **Graphics presets** for PSP-2000+ and PSP-1000, picked for the PSP it runs on, or tune your own (Custom) in Options > Graphics
* **Stories-style** controls, or a second layout with PS2-style driving
* **HUD styles**: Classic, Stories or PS2, each with its own radar, and Stories-size **HUD scaling**
* **Pause map** in the Stories style, with a waypoint, a **GPS** route to it or the mission on the radar, and a **cheats menu**
* Boots straight into your **latest save**; saves show in the XMB's Saved Data
* **Sleep** at any time

## Install

You need a PSP with custom firmware such as ARK-4, and a PC copy of GTA III: the installed game, the CDs, or images of them.

1. Download the converter app for Mac or Windows from the release.
2. Open it and point it at your copy of the game.
3. Pick your memory stick, or save an ISO. The app downloads the game and writes everything.

On a PSP-2000 or later, turn on **extended memory** in ARK's settings, or the game runs in its PSP-1000 mode.

## Controls

As in the PSP Stories games. Options > Controls has a second layout, and can move walking to the d-pad.

| Buttons | Does |
|---|---|
| **L + R + Select** | Cheats menu |
| Hold **L + R + Start** | Frame rate overlay (press again for more) |
| Hold **L + R** while it boots | Main menu instead of your latest save |

## Credits

* The re3 team for the game code and its `gamefiles`
* gennariarmando for the pause map, [menu-map](https://github.com/gennariarmando/menu-map), whose code comes with re3
* firedihm for the [Liberty City Stories HUD](https://libertycity.net/files/gta-3/176931-liberty-city-stories-hud.html), whose textures and radar tiles make the Stories HUD and the pause map
* Deemitrt for the [Classic Hud PS2 Remaster](https://libertycity.net/files/gta-3/213375-classic-hud-ps2-remaster.html), whose icons and blips make the PS2 HUD
* aap for [librw](https://github.com/aap/librw) (MIT)
* Arseny Kapoulkine for [meshoptimizer](https://github.com/zeux/meshoptimizer) (MIT)
* The [pspdev](https://github.com/pspdev) project for the toolchain and SDK
* The FFmpeg and LAME developers, whose encoders the converter uses for the movies and music

The licences that come with the code are in [LICENSES.md](LICENSES.md).

Not affiliated with Rockstar Games or Take-Two Interactive.

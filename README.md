# Re3-PSP-DX

**GTA III for the PSP.**

A highly optimised port of the re3 game code with its own PSP renderer, and a graphical converter that turns your original PC copy of the game into PSP data. **No game files or assets are included.**

If you've tried other ports of this game on the original PSP and weren't too impressed, I'd recommend giving this one a try :)

<table>
  <tr>
    <td><img src="screens/pic_0001.png" width="100%" alt="Driving"></td>
    <td><img src="screens/pic_0008.png" width="100%" alt="Cheats menu"></td>
  </tr>
  <tr>
    <td><img src="screens/pic_0009.png" width="100%" alt="Graphics setup"></td>
    <td><img src="screens/pic_0012.png" width="100%" alt="On foot"></td>
  </tr>
</table>

[Download the latest release](../../releases/latest)

---

## What it does

* **Runs on every PSP**: 1000, 2000, 3000 and Go/Street
* Insane levels of optimisation mean the game will easily run at 30fps most of the time, even higher on overclocked hardware (including the PSP-1000). You can raise the frame limiter in Graphics Settings.
* **1.1 is faster again**: the game misses the PSP's processor cache 12 to 19% less often for its code and 13 to 18% less for its data than 1.0.0, with about 250 KB more free memory on a PSP-1000
* **1.2 starts faster**: about 25% less loading work before you're in the game
* Targets PS2 levels of draw distance, detail and world density, with the PS2 version's trails and car reflections
* **Graphics presets** for PSP-2000+ and PSP-1000 (or set your own). Note: on a PSP-2000/3000/Go/Street, be sure to **enable "Use Extra Memory" if using ARK**, as the game uses the full 64MB of RAM and enables the 4MB of EDRAM.
* **Car reflections** with a strength from Off to High, and a **PS2 alpha test** that draws fences and leaves as the PS2 does
* An easy-to-use converter tool that supports both folder and ISO formats, and is flexible about which release of the original game you have (e.g. the installed game, the 2-disc set or a single DVD ISO)
* **Stories atmosphere**: Liberty City Stories' colours, lighting and glow (Options > Graphics > Atmosphere Preset)
* **Weather Profile** (Display Settings): Normal weather; Normal with Snow, where LCS-style snow now and then drifts in out of cloudy skies; or a whole **Winter** of snow, fog and the odd snow storm. Missions keep their own weather
* **Stories-style** control layouts, plus an optional Stories or PS2 HUD and HUD scaling: change these in Display Settings
* **Stories-style free camera** on foot: L + stick swings the camera round Claude, with **fine aim** in scopes, and an optional **free camera in cars** (Options > Controls). Pick **Linear camera** there for one that turns and stops with the stick at once, more like a mouse
* **Camera Control** (Display Settings): **Height** and **Distance** for the camera on foot and in vehicles
* **Show wanted level** (Display Settings): always, or only once the police are after you
* **Pause map** shows the name of the place under the crosshair, with a legend on Triangle
* GTA 6-style **GPS** to route to your waypoint or the next mission, or just spawn there from the **Cheats menu**
* **Comprehensive cheats menu**, in nine sections that L and R skip between, with every PC cheat, teleporting, Claude's outfits, weather and more, opened with L + R + Select, or L + R + Start if you pick it in Options > Controls
* **More than 40 new cheats**: bullets that explode, a horn that fires a cannon, crazy traffic, big heads, upside-down gravity, a black hole, meteor showers and **Chaos mode**, which picks something new for you as often as every 15 seconds, beside **Super speed**, **Moon jump**, **Super punch** and **Indestructible vehicle**
* **Save anywhere** from the pause menu's new Game page, and **Auto Save** (on by default) to a slot of its own after every mission passed, so it never overwrites your saves. You load back in at the safehouse you last saved at. **PC saves still work**: copy yours across and carry on, or take a PSP save back to the PC
* **Player skins**: copy PC skins (BMP files) into the game folder's `skins` folder and pick one in Options > Player Setup
* Boots straight into your **latest save**; saves show in the XMB's Saved Data. Hold L+R for a second on boot to go to the Main Menu.
* MP3s in `MUSIC/` play as a **radio station**, as in the PC/Xbox releases
* The settings pages, Stats and Briefs have text **as sharp as the pause menu's**, and a **pin-sharp HUD** and radar in all three HUD styles
* **Your language**: the port's own menus and messages are in French, German, Italian, Spanish, Polish and Russian as well as English
* **Analogue sensitivity** sets how fast the cameras and aiming turn, beside the dead zone, for gentle aiming or a quicker stick
* Frame limiter at 20, 25, 30, 40, 45 or 50 fps, or off
* Built-in frame rate counter: enable it in Display Settings
* Plays from a **memory stick folder or an ISO**

## Install

You need a PSP with custom firmware ([FasterARK](https://github.com/PSP-Arkfive/FasterARK/) recommended) and a PC copy of GTA III: the installed game, the CDs or DVD, or images of them. The converter tool is pretty flexible.

1. Download the Re3-PSP-DX converter tool for Mac, Windows or Linux from the release. The app is unsigned, you will need to `Open Anyway` in Windows or [allow in macOS](https://support.apple.com/en-us/102445). On Linux, make the AppImage executable (`chmod +x`).
2. Open it and point it at your copy of the game.
3. The app downloads the latest game from this GitHub repo.
4. Save it as an ISO image, or as a folder you can copy to `PSP/GAME`.

On a PSP-2000 or later, turn on **extended memory** in ARK's settings (auto is fine for folder, must be `MAX`/`FORCED` for ISO), otherwise the game runs in its PSP-1000 profile - You can see the running profile in Graphics Settings. 


**Note:** for the best results, an overclock is recommended. You will also need a high-quality memory stick, like a modern SanDisk microSD card with an adapter. Use the [Overclock Stress Test](https://github.com/PSP-Arkfive/FasterARK) tool that ships with ARK-5 to find a stable clock speed.

## Controls

As in the PSP Stories games. Options > Controls has a second layout; you can also switch movement to the d-pad and set the analog dead zone and sensitivity.

| Buttons | Does |
|---|---|
| **L + R** while it boots | Main menu instead of your latest save |
| **L + R + Select** | In-game Cheats menu |
| Hold **L + R + Start** | (Debug) Frame rate overlay (press again for more debug output) |

## PSP-1000

This took *a lot* of work to get running on the PSP-1000. Whilst you could argue the original PS2 only had 32MB of memory, it also had an extra 4MB of dedicated VRAM and a **much, much** faster bus. Most of the bottleneck in getting a game like this running on the PSP is the CPU and memory contention, which is probably why the original LCS/VCS games on the PSP used a different engine.

My intention wasn't just to prove it works, but to make it something you might actually want to play.

The recommended way to run this port is on an overclocked PSP-2000/3000 with a good-quality, fast memory stick.

I've put a **huge** amount of time and effort into these projects, and hope to make "the impossible port" something you would actually want to play, and less like a vibe coded tech demo. All I ask for in return is tell your friends / share it online :) 

If you **really** liked it, and want to support more work like this, then  please feel free to [Donate](https://paypal.me/hobbo91) or [Buy me a coffee](https://buymeacoffee.com/hobbo91).

## Did you use AI to make this?

It's a given that almost any software, let alone software made for the PSP in 2026, has been assisted by AI tooling in one form or another. In this case, I used Claude Opus 5.5 to assist.

With that being said, this isn't just prompt-driven, vibe-coded AI slop. Part of my IRL job involves C/Rust/Go/Python programming. Without AI tooling, a port like this one, on a console released more than 20 years ago, would probably never exist.

## Credits

* The re3 team for the game code and its `gamefiles`
* gennariarmando for the pause map, [menu-map](https://github.com/gennariarmando/menu-map), whose code comes with re3
* firedihm for the [Liberty City Stories HUD](https://libertycity.net/files/gta-3/176931-liberty-city-stories-hud.html), whose textures and radar tiles make the Stories HUD and the pause map
* Antonioupa23 for the [GTA 3 LCS Timecyc](https://www.gtainside.com/gta3/mods/modifications/222258-gta-3-lcs-timecyc), the Stories atmosphere
* Erorcun for [Snowfall like in Liberty City Stories](https://libertycity.net/files/gta-3/228858-snowfall-like-in-liberty-city-stories.html), the model for the snow
* Deemitrt for the [Classic Hud PS2 Remaster](https://libertycity.net/files/gta-3/213375-classic-hud-ps2-remaster.html), whose icons and blips make the PS2 HUD
* aap for [librw](https://github.com/aap/librw) (MIT)
* aap for [skygfx](https://github.com/aap/skygfx_vc), whose Stories lighting and glow these follow
* Arseny Kapoulkine for [meshoptimizer](https://github.com/zeux/meshoptimizer) (MIT)
* The [pspdev](https://github.com/pspdev) project for the toolchain and SDK
* The LAME developers, whose encoder the converter uses for the music

The licences that come with the code are in [LICENSES.md](LICENSES.md).

Not affiliated with Rockstar Games or Take-Two Interactive.

## Where's the source code?

Not public for now. It's still a work in progress and changing a lot, and given Rockstar's history with re3 and reVC I'm keeping this deliberately low-key. I may open it up later.

It's built on the re3 game code and librw, both credited above, and librw's licence comes with every release in `LICENSES.txt`. The LAME source the converter tool uses is in [`licences`](licences).

Found a bug? Open an [issue](../../issues). If you can, hold **L + R + Start** for 2 seconds, twice, to turn on the debug view (the second hold starts the log), make the problem happen again, then attach `re3.log` from `PSP/SAVEDATA/Re3-PSP-DX/logs` on your memory stick. If the game froze, attach `hang.txt` from the same folder too.

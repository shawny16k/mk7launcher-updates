# MK7 Launcher: player guide

MK7 Launcher by Shawny starts Mario Kart 7 with the mod: an anticheat, online play with
other launcher players only, red result rows for launcher players, friend codes in the
online lobby, a render optimization and more. Your normal game is untouched: started from
the HOME Menu, Mario Kart 7 plays exactly as before.

## What you need

- A 3DS, 2DS, New 3DS or New 2DS with custom firmware: **Luma3DS v13.0 or newer**
  (the version with the plugin loader built in). The latest version is recommended.
  If you don't have custom firmware yet, follow https://3ds.hacks.guide.
- **FBI**, to install the launcher (it comes with the 3ds.hacks.guide setup).
- **Mario Kart 7**: cartridge or digital, any region. Tested on USA and EUR.
  For online play, install the **v1.2 update**.
- **Wi-Fi**, the first time (to download the mod files) and for online play.
- For online play: Nintendo's 3DS servers closed in 2024, so set your console to
  **Pretendo Network** with the Nimbus app (https://pretendo.network).

## Install

1. Download **mk7launcher.cia** from
   https://github.com/shawny16k/mk7launcher-updates/raw/main/server/launcher/mk7launcher.cia
2. Copy it to your SD card (any folder, for example `cias/`).
3. Put the SD card back, open **FBI**, go to **SD**, find `mk7launcher.cia`, and choose
   **Install CIA**.
4. Go back to the HOME Menu. **MK7 Launcher by Shawny** is there.

## First start

1. Open **MK7 Launcher**.
2. Press **Y** (or choose **UPDATES**). The launcher downloads the mod into
   `sdmc:/mk7mod`. Wait for **Update complete**.
3. Choose **LAUNCH GAME** and press **A**. Mario Kart 7 starts with the mod.

You don't need to change anything in Luma or the Rosalina menu: the launcher turns the
plugin loader on by itself, only for that start.

## Using the launcher

| Button | What it does |
|---|---|
| D-Pad / Circle Pad | choose LAUNCH GAME or UPDATES |
| A | press the chosen button |
| Y | check for updates |
| SELECT | credits |
| B | back |
| START | close the launcher |

- **Update available! Press Y** shows on the menu when there's something new.
- The top screen shows which copy of the game **Launch** will start. With more than one
  copy (for example a cartridge and a digital copy) you choose one the first time.
- Before starting the game the launcher checks for updates and checks every mod file.
  If something is out of date or changed, it asks you to press **Y** first.
- Without Wi-Fi you can still launch with the files you have.

## In the game

- **Worldwide** has two modes. On the online menu (Worldwide / Friends / Communities),
  press **L** and choose **Yes** to switch:
  - **Everyone** (the default): Worldwide works like normal Mario Kart 7, with all
    Pretendo players.
  - **Launcher players only**: Worldwide only matches other launcher players.
  A dot above the globe on the Worldwide button shows the mode: **green** for launcher
  players only, **red** for everyone.
  Your choice is remembered.
- **Communities and friends** are always launcher players only. Someone without the
  launcher who joins through the friend list is disconnected after a few seconds.
- **SELECT** shows every player's name and friend code for 3 seconds, in the community
  lobby and on the "Players for the next match" screen (until you press OK). Press SELECT
  again to hide it sooner.
- **Red rows** on the online results screen are players **without** the launcher (in normal
  Worldwide). Launcher players, you included, keep the normal colours.
- **Community lobbies** don't count down. Only the player who joined the room first can
  start the race with **Start the Game**. If they leave, the next player in line can.
- **Options**: in the **Mario Kart Channel**, the button that used to say "StreetPass List"
  is now **Options**. Change a row with the arrows, then press **OK** to save (**B** leaves
  without saving). Your normal settings (Mii icon > Settings) aren't changed.
  - **Track Vote**: in community races, the host's track always wins the vote. The
    host is the player who joined the room first (the one who can start the game). If the
    host picks Random, the random track is played. Battles and Worldwide vote as normal.
  - In communities you only play with players who have the **same** Options. Change them
    before you join a community.
- **More cups (Grand Prix, work in progress)**: on the Grand Prix cup screen the cups are one
  loop of 8 columns. Keep pressing (or hold) Right past Special Cup to slide through 8 new cups
  (Boomerang, ? Block, Barrel, Mini, Golden Dash, Itembox, Starbits and Bubble Cup) and back
  round to Mushroom Cup; Left goes the other way. Boomerang Cup's first track is a
  custom track, the rest are Mario Kart 7's own tracks in a new order for now. VS, Time Trials
  and online always use the normal cups.
- The Rosalina menu is off while you play, and Luma game patching (custom music or mods in
  `/luma/titles`) doesn't apply when you start from the launcher.

## Files on your SD card

Everything the mod uses is in `sdmc:/mk7mod`:

- `plugin/`: the mod (`mk7launcher.3gx`)
- `romfs/`: mod game files (empty for now)
- `logs/`: `status.log` (what started) and `flags.log` (anticheat alerts)
- `settings.txt`: your Worldwide choice
- `options.txt`: your Options from the Mario Kart Channel

Don't change these files: the launcher checks them and will ask you to press **Y** to
repair them.

## Problems

| You see | Do this |
|---|---|
| Update required. Press Y | Press **Y**, wait for Update complete, then launch. |
| Missing or changed: ... Press Y to repair | Press **Y**. |
| Could not reach server | Check Wi-Fi, then press **Y** again. |
| Mario Kart 7 not found | Insert the cartridge, or install the game. |
| No update installed | Install the Mario Kart 7 v1.2 update for online play. |
| No music or sounds in the launcher | Run **DSP1** once (it's in the 3ds.hacks.guide setup) to dump the sound firmware. |
| A file didn't download correctly. Press Y | Press **Y** to try again. |
| This plugin only works with MK7 Launcher | Start Mario Kart 7 from MK7 Launcher. |
| The mod isn't working in the game | Start the game from the launcher, not the HOME Menu, and check Luma is v13.0 or newer. |

If something else goes wrong, send `sdmc:/mk7mod/logs/status.log` to Shawny.

## Uninstall

1. Delete **MK7 Launcher** in System Settings → Data Management → Nintendo 3DS →
   Software (or in FBI: Titles → MK7 Launcher → Delete Title).
2. Delete the `mk7mod` folder from your SD card.

Mario Kart 7 itself and your save data aren't touched.

---

MK7 Launcher is a fan project, not affiliated with Nintendo. Mario Kart 7 and the menu
music ("Vaati's Palace", The Legend of Zelda: Four Swords Anniversary Edition) are
© Nintendo.

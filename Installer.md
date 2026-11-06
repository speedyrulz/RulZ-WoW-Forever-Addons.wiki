# Installer

The installer shows every addon in this repo, with a description and its status in your game. It's a single Windows `.exe` that runs without setup.

Download it from the [latest release](https://github.com/speedyrulz/RulZ-WoW-Forever-Addons/releases/latest).

## Your game folder

The installer scans for WoW Forever when it opens. It looks in these places, in order:

1. Battle.net's install records
2. The Windows registry
3. The usual game folders on every drive

A folder only counts if it holds `Wow.exe` and its `.flavor.info` file says it's the Forever client, so `_retail_` is never picked by mistake.

| Button | What it does |
| --- | --- |
| **Change folder** | Pick the folder yourself. Either your `World of Warcraft` folder or the `_forever_` folder inside it works |
| **Scan again** | Run the scan again |
| **Open AddOns folder** | Open your game's AddOns folder |

If it finds more than one install, you can choose from a list. Your choice is remembered.

## Addon buttons

| Button | What it does |
| --- | --- |
| **Install** | Adds the addon to your game |
| **Update** | Appears when the installer has a newer version than the one in your game |
| **Reinstall** | Replaces your copy with the same version |
| **Uninstall** | Moves the addon to the Recycle Bin |

**Close WoW fully and start it again after any of these.** A `/reload` can miss new addon files.

## Your saved data

Installing, updating and uninstalling all leave your saved addon data alone, because the game stores it separately under `WTF`.

An update writes the new copy in full before it replaces the old one. If something goes wrong partway through, your existing addon is put back.

## Getting updates

The installer carries the addons from the version you downloaded. To get newer addons, download the latest release and run that.

## Installing by hand

If you can't use the installer:

1. Download the repo's source from the [latest release](https://github.com/speedyrulz/RulZ-WoW-Forever-Addons/releases/latest).
2. Copy the addon's folder from `addons` into `World of Warcraft\_forever_\Interface\AddOns`.
3. Keep the folder's name as it is, such as `RulZLevelUpTracker`.
4. Close WoW fully and start it again.

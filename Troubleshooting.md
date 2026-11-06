# Troubleshooting

## Installer

### Windows warns about the installer

The installer isn't code-signed, so Windows may show a warning. To run it anyway, choose **More info**, then **Run anyway**.

Only do this with a file downloaded from this repo's [releases page](https://github.com/speedyrulz/RulZ-WoW-Forever-Addons/releases).

### It can't find my game

Press **Change folder** and pick your `World of Warcraft` folder or the `_forever_` folder inside it.

### It says my folder is wrong

The folder has to be a WoW Forever install. It needs `Wow.exe` and a `.flavor.info` file for the Forever client. Check that you aren't choosing a `_retail_` or `_classic_` folder.

### Install or Update fails

Close WoW and try again. If the game is installed in `Program Files`, you may also need to run the installer as an administrator. Your existing addon is put back if an update fails.

## Addon

### The addon doesn't appear in the game

1. Close WoW fully and start it again.
2. Check the **AddOns** list on the character select screen, and make sure the addon is enabled.
3. If it's marked out of date, turn on loading out-of-date addons in that list.
4. Check the folder is `_forever_\Interface\AddOns\RulZLevelUpTracker`, not a folder nested inside another one.

### I see errors after updating

Close WoW fully and start it again. A `/reload` can miss new files.

### The panel is missing

Type `/rulz` to show it, or left-click the minimap button.

### The panel is stuck in place

The panel may be locked. Type `/rulz lock` to unlock it.

### The estimate says "Gathering data"

The addon needs a minute of tracked time and some XP earned in the selected mode. **1 Hour** and **Session** can both be empty just after you log in. Try **Level** or **All Time**.

### The estimate looks wrong

Check the selected mode. Time spent traveling or idle lowers your rate unless you're flagged AFK. To start a mode over, select it and type `/rulz reset`. This also resets that mode for your pets.

### The pet section doesn't appear

It only appears on hunters. If it says `No pet out`, summon your pet.

### My pet's numbers restarted

Pets are tracked by name, so a renamed pet starts a new record.

## Still stuck?

[Open an issue](https://github.com/speedyrulz/RulZ-WoW-Forever-Addons/issues) with your addon version, what you did and what you saw.

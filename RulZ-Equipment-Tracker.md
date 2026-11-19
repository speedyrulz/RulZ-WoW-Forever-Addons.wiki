# RulZ Equipment Tracker

Shows the item level, required level and stats of the gear in every slot, so you can see at a glance which slot to upgrade next.

## Opening the window

- Type `/rgear` or `/rulzgear`.
- Left-click the RulZ button on the minimap.
- Press the **Gear** button at the top of the character sheet (press `C` to open it).

Press `Esc` or the close button to hide it. Drag the window to move it; it remembers where you left it.

## The window

The top of the window shows your **average item level** and how many **empty slots** you have.

Each row is one slot: Head, Neck, Shoulder, Back, Chest, Wrist, Hands, Waist, Legs, Feet, both rings, both trinkets, Main Hand, Off Hand and Ranged/Relic. Shirt and tabard are left out because they carry no stats.

| Part of a row | Shows |
| --- | --- |
| **Icon** | The item. Hover for its tooltip; shift-click to link it in chat |
| **Name** | The item's name in its quality color |
| **ilvl** | The item level, colored against your average: red when well below it, green when well above it |
| **req** | The level needed to wear the item |
| **Stats** | A short line such as `+12 Sta  +8 Str  14 Armor`, followed by green "Equip:" effects such as `+12 Spell Dmg` |

## What to upgrade next

Rows marked with a red bar and the word **Upgrade** are the best places to look for new gear:

- every empty slot, and
- the 3 slots with the lowest item level, as long as they are below your average.

**Lowest ilvl first** at the bottom of the window sorts the list so the weakest slots are on top. **Slot order** puts it back. Your choice is remembered.

## How the average works

- It counts the items you're wearing. Empty slots are left out, so the number shows how good your worn gear is; they are counted separately instead.
- A two-handed weapon counts for both hands, as the game counts it. The Off Hand row then says *Two-handed weapon equipped*.

## Commands

| Command | What it does |
| --- | --- |
| `/rgear` | Show or hide the window |
| `/rgear minimap` | Show or hide the minimap button (`/rgear minimap show` or `hide` to choose) |
| `/rgear reset` | Move the window back to its starting place |
| `/rgear config` | Open the settings page |
| `/rgear help` | List the commands |

`/rulzgear` works the same as `/rgear`.

## Settings

Right-click the minimap button, or go to **Options > AddOns > RulZ Equipment Tracker**, to show or hide the window and the minimap button, sort by lowest item level, and change the window size. Settings are saved separately for each character.

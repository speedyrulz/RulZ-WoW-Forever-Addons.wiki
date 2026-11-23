# RulZ Auction and Price Tracker

Records auction house prices and shows them on item tooltips.

## Scanning

Open the auction house and press **RulZ Scan** at the top of its window, or type `/rulzah scan`. A full scan reads every auction and saves the prices.

- The game allows a full scan about once every 15 minutes. The button shows the time left.
- If it can't scan when you press it, the reason appears in chat. The button is gray only while a scan is running.
- Receiving the list can take a minute or more on a busy realm.
- Keep the auction house open until the scan has finished reading. Closing it earlier stops the scan and saves nothing.
- Auctions with only a bid and no buyout are left out.

Prices are also recorded while you browse: commodity prices from the search list, and all buyouts of an item when you open its page. You can turn this off in the settings.

## Tooltips

| Line | Shows |
| --- | --- |
| **Lowest buyout** | The cheapest buyout per item when it was last seen, and how long ago that was |
| **Market price** | The usual price: the middle of the daily values of the last 14 days. A full daily value is the price at which a quarter of the items on sale could be bought |
| **Vendor price** | What a vendor pays |

For a stack in your bags, each line is followed by the price of the whole stack. Each line can be turned off in the settings.

## The window

- Type `/rulzah` or `/rah`.
- Left-click the RulZ button on the minimap.

Type in the search box to filter the saved items, and click a column heading to sort by it. Click an item to see its lowest price on each of the last 30 days; hover over a bar for that day's prices.

Press `Esc` or the close button to hide it. Drag the window to move it; it remembers where you left it.

## What is saved

Prices are kept per realm and faction, and shared by all your characters there. History goes back 30 days; the last known price stays after that. Weapons and armor with a random suffix ("of the Bear") are saved separately from each other.

## Commands

| Command | What it does |
| --- | --- |
| `/rulzah` | Show or hide the window |
| `/rulzah scan` | Start a full scan (the auction house must be open) |
| `/rulzah status` | Show in chat what scanning depends on: whether the auction house counts as open, the realm and the time until the next scan |
| `/rulzah minimap` | Show or hide the minimap button (`/rulzah minimap show` or `hide` to choose) |
| `/rulzah reset` | Move the window back to its starting place |
| `/rulzah config` | Open the settings page |
| `/rulzah help` | List the commands |

`/rah` works the same as `/rulzah`.

## Settings

Right-click the minimap button, or go to **Options > AddOns > RulZ Auction and Price Tracker**: show or hide the window and the minimap button, choose the tooltip lines, record prices while browsing, scan when the auction house opens (off by default), and change the window size.

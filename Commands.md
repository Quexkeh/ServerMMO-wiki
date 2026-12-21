# Commands

The following commands are registered by ServerMMO for players unless noted otherwise.

## Skills

| Command | Purpose |
|---|---|
| `/mcmmo` | Displays ServerMMO information and command hints. |
| `/mcstats` | Opens your skill menu. |
| `/mcability` | Toggles ability activation on/off. |
| `/mccooldown` or `/mcc` | Shows active-skill cooldowns for your professions. |
| `/mcrank` | Shows your rank among currently online players for each skill. |
| `/mctop` | Shows the online Power Level leaderboard. |
| `/mctop <skill>` | Shows the online leaderboard for one skill. |
| `/mctop <skill> <page>` | Shows a page of the selected skill leaderboard. |
| `/inspect <player>` | Shows an online player's skill levels and XP. |
| `/<skill>` | Opens that profession's ability page (for example `/axes`, `/herbalism`, `/crossbows`). |

Valid skill names for `/mctop` are the twelve implemented professions: `axes`, `swords`, `unarmed`, `taming`, `crossbows`, `archery`, `acrobatics`, `excavation`, `woodcutting`, `mining`, `herbalism`, and `fishing`.

The rank and leaderboard commands rank online players; they do not include offline players.

## Economy

| Command | Purpose |
|---|---|
| `/balance` or `/bal` | Shows your balance. |
| `/balance <player>` | Shows the balance of an online player. |
| `/pay <player> <amount>` | Transfers money to an online player. The amount must be positive. |

## Shop

| Command | Purpose |
|---|---|
| `/shop` | Opens the shop GUI. |
| `/shop list [page]` | Lists shop items by page. |
| `/shop info <item>` | Shows price and item information. |
| `/shop buy <item> [qty]` | Buys the requested quantity (default 1). |
| `/shop sell <item> [qty]` | Sells the requested quantity (default 1). |
| `/shop sell all <item>` | Sells all matching items in your inventory. |

Item arguments use the shop's configured item keys/identifiers, with suggestions offered by the command.

The GUI allows browsing, buying 1/8/64 at a time, and selling 1/8/all. Items the player buys are delivered to inventory, with overflow dropped in the world.

## Auction House

| Command | Purpose |
|---|---|
| `/auction` | Opens the auction listing GUI. |
| `/auction sell <price>` | Lists the item in your main hand at the specified positive price. |
| `/auction list` | Lists your active listings and gives a clickable cancel suggestion. |
| `/auction cancel <id>` | Cancels one of your listings and returns the item. |

You cannot buy your own listing. Listings are browsed in the GUI; buying charges the buyer and pays the seller. If the buyer's inventory is full, the purchased item is dropped rather than lost. Listing cancellation returns the item to the player.

An administrator can cancel another player's listing with the admin override path. Admin and configuration commands are intentionally not included in this player reference.

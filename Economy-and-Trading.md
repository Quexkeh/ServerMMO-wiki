# Economy and Trading

ServerMMO provides player balances, direct payments, a configurable server shop, and an auction house.

## Balances and payments

Use `/balance` (or `/bal`) to see your balance. Use `/balance <player>` to look up an online player's balance.

To pay another online player:

`/pay <player> <amount>`

The amount must be positive, and you cannot pay yourself. The recipient must be online when the payment is made. The command reports the new balances to both players.

## Server shop

Run `/shop` to open the shop. The browser lists configured shop items and shows buy and sell prices. Select an item to open its detail screen.

The GUI provides buy buttons for 1, 8, or 64 items, and sell buttons for 1, 8, or all matching items held. Prices and stock are refreshed after a transaction.

You can also use commands:

- `/shop list [page]`
- `/shop info <item>`
- `/shop buy <item> [qty]`
- `/shop sell <item> [qty]`
- `/shop sell all <item>`

Shop inventory and price behavior are configured by the server. Some items use stock-sensitive linear pricing while others use exponential price behavior. The displayed price in the current GUI or `/shop info` is the value to use when trading; prices can change as stock and transactions change.

The shop only accepts configured items. An item may be unavailable if its identifier cannot be resolved or if the shop configuration does not include it.

## Auction house

Run `/auction` to browse listings. Listings show the item and asking price. A listing can be bought through its GUI.

To list an item, hold it in your main hand and run:

`/auction sell <price>`

The command lists the held stack at the entered price. The listing is saved before the held item is removed; if saving fails, the item remains with the seller.

Use `/auction list` to see your own active listings. Use `/auction cancel <id>` to cancel a listing and get the item back. The list output includes a short ID display and a clickable suggestion containing the full ID.

You cannot purchase your own listing. On a successful purchase, the buyer pays the listed price, the seller receives the proceeds, and the item is delivered to the buyer. If there is not enough inventory space, the item is dropped into the world.

## Trading reminders

Check the current price before committing to a large shop transaction. For auction listings, double-check the item and price before listing; the listing represents the held stack.

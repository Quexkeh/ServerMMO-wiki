# Getting Started

## Earning skill XP

ServerMMO tracks each profession separately. Perform the activity associated with a skill to earn its XP. Examples include:

| Skill | Main ways to earn XP |
|---|---|
| Swords | Deal damage with swords; successful sword combat can trigger additional effects. |
| Axes | Deal damage with axes. |
| Unarmed | Deal damage without a weapon. |
| Archery | Deal damage with bow-fired arrows. |
| Crossbows | Deal damage with crossbow-fired bolts. |
| Acrobatics | Survive falls, or successfully negate fall damage with a roll. |
| Taming | Successfully tame wolves or cats; wolf combat also contributes. |
| Mining | Mine eligible blocks with a pickaxe. |
| Excavation | Dig eligible blocks with a shovel. |
| Woodcutting | Break logs with an axe. |
| Herbalism | Harvest eligible plants and crops. |
| Fishing | Catch fish, junk, and treasure. |

The exact XP amounts are controlled by server configuration. Some XP sources are deliberately guarded against artificial or automated activity; not every block change, projectile, fall, or summoned creature necessarily qualifies.

## Levels, Power Level, and points

Each skill has its own level and XP bar. Your Power Level is the sum of all profession levels. The server can grant health scaling from Power Level; this is a server-configurable feature, and its benefit may have a cap.

Skill points are earned as profession levels increase. Points are tracked per profession and are spent only on that profession's abilities. Raising a profession level does not automatically invest points in an ability.

## Opening the skill menu

Run:

`/mcstats`

For yourself, this opens the skill GUI. Select a profession to see its abilities, unlock requirements, invested points, current stats, and the preview for the next point.

You can also open a profession page directly, for example `/axes`, `/herbalism`, or `/fishing`.

## Investing points

In a profession's ability menu:

- Left-click an ability to invest 1 point.
- Right-click to invest 5 points.
- Shift + left-click to invest 10 points.
- Shift + right-click to invest 50 points.

The amount invested is limited by your available points, the ability's remaining cap (where it has one), and the requested amount. Locked abilities cannot receive points.

## Refunding points

The profession screen has an Uninvest Mode toggle. Turn it on, then click an ability to refund its invested points to that profession's unspent pool.

The profession screen also has a Reset Skill Tree control. Click it once to arm confirmation, then click again to confirm. Shift-click cancels the pending confirmation. The main skills menu has a corresponding Reset All Skill Points option.

Resets refund investment points; they do not remove profession levels or XP. The all-professions reset returns the points earned at your current levels to the relevant profession pools.

## Ability activation

Use `/mcability` to toggle ability activation on or off. This is useful when you want to suppress ability effects temporarily.

Use `/mccooldown` (or `/mcc`) to check the remaining cooldown for each profession's active ability.

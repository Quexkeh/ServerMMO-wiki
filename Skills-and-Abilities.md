# Skills and Abilities

This page summarizes the ability effects registered in the source. The ability menu is the authoritative in-game reference for your current unlock levels and calculated values.

## How abilities work

Each ability belongs to a profession and has an unlock level. Once your profession reaches that level, you can invest that profession's skill points in it. Most ability values scale with invested points, subject to configured caps. Some effects use a fixed configured value once unlocked.

Abilities are classed as **Passive** or **Active** in the GUI. Passive effects trigger automatically when their conditions are met. Active effects require an activation action, such as readying the appropriate tool and performing an action.

## Acrobatics

Earn XP through fall-related gameplay. Acrobatics includes:

- **Roll** — chance to completely negate fall damage.
- **Graceful Roll** — an enhanced roll chance while sneaking.
- **Dodge** — chance to avoid melee damage.
- **Fall Damage Reduction** — passive reduction to fall damage.

A successful roll cancels the fall damage and can award bonus Acrobatics XP. Sneaking selects Graceful Roll when that ability is unlocked. Dodge is checked against melee damage; it is not a general-purpose block against every damage type.

## Swords

Sword damage contributes to Swords XP.

- **Bleed** — chance to apply damage over time to a target.
- **Counter Attack** — chance to reduce incoming damage and reflect part of it.
- **Sword Mastery** — passive bonus sword damage.
- **Serrated Strikes** — active area attack around the player that damages nearby enemies and applies bleed.

Serrated Strikes is activated by readying a sword and attacking while the ability is unlocked and off cooldown.

## Axes

Axe combat contributes to Axes XP.

- **Critical Strike** — chance to deal bonus damage.
- **Armor Impact** — chance to damage the target's armor durability.
- **Axe Mastery** — passive bonus axe damage.
- **Greater Impact** — chance to deal bonus damage against unarmored targets.
- **Skull Splitter** — active area damage around the attacked target.

Skull Splitter is activated by readying an axe and attacking. Armor Impact affects armor durability; it should not be confused with a direct armor-reduction debuff.

## Unarmed

Unarmed XP comes from damage dealt without a weapon.

- **Steel Arm Style** — passive bonus unarmed damage.
- **Disarm** — chance to knock an opponent's held weapon away.
- **Iron Grip** — chance to resist an opponent's disarm attempt.
- **Arrow Deflect** — chance to deflect incoming projectiles.
- **Berserker** — active temporary bonus unarmed damage.

Berserker is activated by readying the unarmed ability and landing an attack. Its duration and bonus damage depend on the ability values shown in the menu.

## Archery

Bow-fired arrows that hit living targets contribute Archery XP.

- **Mastery** — bonus bow-arrow damage.
- **Daze** — chance to deal additional damage and apply Blindness and Nausea.
- **Arrow Retrieval** — chance to create an arrow pickup when a bow shot kills a target.

Daze is applied on bow hits, not crossbow hits. Arrow Retrieval is checked for a target killed by the bow shot.

## Crossbows

Crossbow-fired bolts contribute Crossbows XP.

- **Steady Aim** — bonus crossbow bolt damage.
- **Explosive Bolts** — chance for a bolt hit to trigger an explosion that damages nearby entities. The mod configures this explosion not to destroy blocks.
- **Piercing Bolts** — chance for a bolt to pass through its first target and continue.
- **Magazine** — enables multi-shot loading with a magazine size, reload delay, shot cooldown, and arrow-consumption values.

Magazine behavior trades larger bursts for more ammunition and reload time. Check the ability tooltip for your current values.

## Taming

Taming XP is awarded for successfully taming wolves and cats. Wolf combat can also contribute XP.

- **Gore** — wolf attacks can apply bleed.
- **Sharpened Claws** — bonus wolf damage.
- **Thick Fur** — reduces damage taken by wolves and includes fire protection behavior.
- **Shock Proof** — reduces explosion damage to wolves.
- **Fast Food Service** — chance for wolf attacks to heal the wolf.
- **Call of the Wild** — active temporary summon.

Call of the Wild is activated by sneaking and using a bone to summon a wolf, or a fish to summon a cat. It consumes one item on successful summoning and starts the Taming cooldown. The summoned animal is temporary; its duration is based on the ability value.

## Mining

Mining XP is awarded for eligible blocks mined with a pickaxe.

- **Double Drop** — chance for eligible ore drops to be duplicated.
- **Super Breaker** — active fast-mining effect for eligible stone and ore.

Super Breaker is activated by readying a pickaxe and breaking an eligible block. Double Drop uses a separate active proc chance while Super Breaker is active.

## Excavation

Excavation XP is awarded for eligible shovel-digging.

- **Treasure Find** — chance to discover bonus items while digging.
- **Giga Drill Breaker** — active fast-mining effect for eligible excavatable blocks.

Treasure Find's possible items and weights are configured by the server. Giga Drill Breaker is activated by readying a shovel and breaking an eligible block.

## Woodcutting

Breaking eligible logs with an axe contributes Woodcutting XP.

- **Double Drop** — chance to create extra log drops.
- **Tree Feller** — active ability that breaks connected logs, up to the ability's block limit.

Tree Feller is activated by readying an axe and breaking a log. It processes connected logs and awards additional XP for extra logs broken by the ability.

## Herbalism

Harvesting eligible plants and crops contributes Herbalism XP.

- **Double Drop** — chance for eligible harvest drops to be duplicated. During Green Thumb, the active proc chance is used.
- **Farmer's Diet** — chance to gain extra food and saturation when eating items in the Farmer's Diet item tag.
- **Auto-Replant** — harvests and replants supported mature crops when using a hoe.
- **Green Thumb** — active connected-plant harvest and replant ability.
- **Rare Botanical discoveries** — crop-specific abilities that unlock a chance to find special consumable items.

### Green Thumb and Auto-Replant

For Green Thumb, ready a hoe, then break a mature supported crop. It harvests connected mature supported plants within the ability's block limit and replants them. The cooldown is shared within Herbalism's active-skill cooldown tracking.

Auto-Replant works when holding a hoe and breaking supported mature crops. It harvests the crop and replants it rather than leaving the block broken. Some plants use special handling; unsupported or immature plants are not treated as mature harvests.

Player-placed or otherwise unnatural blocks can be excluded from Herbalism harvesting and XP. The exact eligibility is based on block type and origin-tracking rules.

### Farmer's Diet

Farmer's Diet only applies when consuming an item in the mod's `servermmo:herbalism/farmers_diet` item tag, while ability activation is enabled and the ability is unlocked. A successful proc adds food and saturation, capped by the normal food bar limits. It is not a guaranteed bonus on every meal.

The current tag contains: carrots, potatoes, beetroot, melon slices, sweet berries, glow berries, bread, baked potatoes, pumpkin pie, beetroot soup, mushroom stew, rabbit stew, cookies, and golden carrots.

### Rare Botanicals

The source currently registers separate discovery unlocks for harvesting wheat, beetroot, potatoes, carrots, melons, pumpkins, sugar cane, and sweet berry bushes. A crop's rare drop only rolls when its corresponding ability is unlocked and has at least one invested point, and the crop harvest is eligible.

The discoveries include:

| Crop | Botanical |
|---|---|
| Wheat | Golden Grain |
| Beetroot | Bloody Beet |
| Potato | Earthen Tuber |
| Potato | Blighted Tuber |
| Carrot | Eagle-Eye Carrot |
| Melon | Vital Melon |
| Pumpkin | Ironhide Gourd |
| Sugar Cane | Swift Stalk |
| Sweet Berry Bush | Thorn Berry |

The special consumables grant permanent, stackable bonuses as configured by the server. Each botanical's item tooltip and the skill menu should be consulted for its actual effect and progress. Potato loot can produce both Earthen Tuber and the rarer Blighted Tuber.

## Fishing

Fishing XP depends on the category of catch: fish, junk, and treasure have different configured XP awards.

- **Master Angler** — chance to improve an eligible catch.
- **Treasure Hunter** — chance to upgrade a catch to treasure loot.
- **Fisherman's Diet** — chance to gain bonus food and saturation when consuming fish.
- **Shake** — active ability that shakes a mob to obtain loot, subject to the configured shake loot tables.

The fishing system classifies the original catch and processes the generated result. Treasure Hunter can replace the caught item with valid treasure loot. Master Angler and Treasure Hunter are chance-based; they do not guarantee an upgrade on every cast.

Fishing diet is handled for consumed fish items. Shake uses mob-specific or default loot tables; the server controls which mobs and drops are available.

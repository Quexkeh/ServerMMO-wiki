# Custom Items

ServerMMO currently adds **nine rare botanical consumables**. Each is a special item obtainable from harvesting a corresponding crop after unlocking and investing at least one skill point in that crop's Herbalism discovery ability.

Consuming a botanical grants a **permanent bonus** to your character. Repeated consumption increases the bonus until its cap is reached. These bonuses are stored with your player progression.

## Rare Botanicals

The following are the **default values** from the current source configuration. A server owner can change them.

| Botanical | Found from | Permanent effect | Bonus per item | Maximum bonus |
|---|---|---|---:|---:|
| **Golden Grain** | Wheat | Increases ServerMMO skill XP gained from eligible activities. | +10% | +100% |
| **Bloody Beet** | Beetroot | Increases your maximum health. | +5% | +50% |
| **Earthen Tuber** | Potatoes | Adds armor toughness (a flat attribute bonus, not a percentage). | +1 toughness | +10 toughness |
| **Blighted Tuber** | Potatoes | Increases your melee and projectile damage against **Poisoned** enemies. | +20% | +60% |
| **Eagle-Eye Carrot** | Carrots | Increases your melee and projectile damage against **Glowing** enemies. | +5% | +50% |
| **Vital Melon** | Melons | Increases healing received by your character. | +10% | +100% |
| **Ironhide Gourd** | Pumpkins | Reduces final damage to your health after vanilla armor, magic, and absorption calculations. | +5% reduction | +50% reduction |
| **Swift Stalk** | Sugar cane | Increases your movement speed. | +1% | +10% |
| **Thorn Berry** | Sweet berry bushes | Reflects a portion of health damage taken from direct melee attacks back at the attacker. | +0.3% reflected | +30% reflected |

### Important details

**Golden Grain:** Its XP bonus applies to ServerMMO skill XP awards, not vanilla experience orbs. The bonus is included when ServerMMO awards skill XP.

**Bloody Beet:** Raises the maximum health attribute. It does not directly restore missing health when consumed.

**Earthen Tuber:** Provides flat armor toughness, which affects how armor handles incoming damage. It does not directly add armor points.

**Blighted Tuber and Eagle-Eye Carrot:** These damage bonuses are conditional on the target actually having the Poison or Glowing status effect. The source applies them to player-attributed melee and projectile damage. When both conditions apply, both bonuses can contribute.

**Vital Melon:** Multiplies healing applied to the player through the normal healing method. It does not automatically regenerate health on its own.

**Ironhide Gourd:** Reduces the final health loss during the player's damage calculation. This does not mean it restores damage already taken, and it does not reduce absorption consumption.

**Swift Stalk:** Adds a movement-speed attribute modifier. The displayed percentage is the configured movement-speed increase.

**Thorn Berry:** Reflects a percentage of actual health lost from qualifying direct melee attacks. It does not reflect all damage types, and reflected Thorns damage is excluded to avoid reflection loops.

## How to obtain them

1. Reach **Herbalism level 100** (the default requirement for the crop-specific discovery abilities).
2. Open `/herbalism` and invest at least **one point** in the discovery ability for the crop you want.
3. Harvest an eligible crop. Each eligible harvest has a chance to produce its rare botanical.
4. Consume the botanical to permanently increase the corresponding bonus.

The default discovery chances are:

| Crop | Chance per eligible harvest |
|---|---:|
| Wheat | 0.02% |
| Beetroot | 0.02% |
| Potatoes | 0.02% |
| Carrots | 0.02% |
| Melons | 0.4% |
| Pumpkins | 0.4% |
| Sugar cane | 0.02% |
| Sweet berry bushes | 0.1% |

**Potatoes:** Earthen Tuber and Blighted Tuber share the potato discovery ability and loot table. Blighted Tuber is the rarer outcome; it is not an independent discovery roll.

Only eligible harvests can generate these items. Mature crops are required where the block has a maturity state, and the crop must have Herbalism XP enabled. A crop-specific discovery ability must be both unlocked and invested. Unnatural-block and harvesting restrictions can prevent eligibility.

## Consuming and stacking bonuses

- Botanical items can be stacked up to **64** in your inventory.
- They are always edible, even when your hunger bar is full.
- They provide **no food or saturation**; eating them is for the permanent bonus.
- They cannot be consumed in **Creative mode**.
- Each type has its own independent bonus cap. After reaching that cap, further consumption is rejected and the item is not consumed.
- The item's in-game tooltip shows the bonus per consumption and the maximum bonus for that item, using the server's current configuration.
- The permanent bonus is based on the number of that botanical consumed and the server's configured per-item value and cap.

## Item appearances

Botanicals have an enchanted glint and rare-item styling. On a vanilla client, they use the corresponding familiar Minecraft item appearance (wheat, beetroot, potato, poisonous potato, carrot, melon slice, pumpkin, sugar cane, or sweet berries). Their special names and descriptions distinguish them from ordinary food.

---

*Verified against the registered botanical items, consumption logic, attribute and damage hooks, drop handler, and default configuration in the ServerMMO source. Values may vary on your server.*

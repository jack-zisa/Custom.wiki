[Home](https://github.com/creoii/Custom/wiki)

Enchantments are applicable to certain items, such as weapons and armor, to provide extra power.

## Example
```json
{
  "identifier": "custom:test",
  "rarity": "very_rare",
  "target": "armor",
  "equipment_slots": [
    "head",
    "chest",
    "legs",
    "feet"
  ],
  "offered_by_librarians": true,
  "randomly_selectable": true,
  "min_player_level": 5,
  "max_player_level": 30,
  "max_level": 8,
  "blacklist": [
    "minecraft:mending"
  ]
}
```

## Key
**identifier:** used internally to define the enchantment.

**rarity:** rarity of the enchantment.

**target:** the items allowed to have this enchantment applied.

**equipment_slots:** used internally to randomly choose enchantments for a mob's weapon and to get the highest level of an enchantment on an item in this slot.

**offered_by_librarians:** whether or not the enchantment is able to be offered by a librarian.

**randomly_selectable:** whether or not the enchantment is able to be found on mob's weapons or appear in an enchantment table.

**min_player_level:** minimum player level to be found in an enchantment table.

**max_player_level:** maximum player level to be found in an enchantment table.

**max_level:** the max level of the enchantment.

**blacklist:** a list of the internal names of enchantments that cannot be combined with this enchantment.
An event system is implemented, allowing creators to add functionality to their custom blocks, items, enchantments, etc.

Each event has a list of conditions to check and effects to run if successful.

**Planned events:**
* collide_with_entity
* right_click
* left_click
* place_block
* break_block

**Planned conditions:**
* has_enchantment
* in_biome
* player_level
* near_block
* holding_item
* below_y
* above_y

**Planned effects:**
* change_state
* replace_entity
* spawn_entity
* drop_item
* destroy
* explode
* play_sound
* spawn_particle
* apply_status_effect
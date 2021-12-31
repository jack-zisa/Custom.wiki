An event system is implemented, allowing creators to add functionality to their custom blocks, items, enchantments, etc.

Each event has a list of conditions to check and effects to run if successful.

**Planned events:**
* collide_with_entity
* right_click
* left_click
* place_block
* break_block
* complete_advancement
* random_tick
* entity_killed
* item_despawn

**Planned conditions:**
* has_enchantment
* has_status_effect
* has_item
* in_biome
* player_level
* near_block
* near_entity
* holding_item
* below_y
* above_y
* attribute_matches
* name_matches
* is_difficulty
* time_matches
* gamerule_matches
* gamemode_matches
* weather_matches
* player_level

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
* complete_advancement
* send_message
* change_attribute
* enchant_item
* set_block
* teleport
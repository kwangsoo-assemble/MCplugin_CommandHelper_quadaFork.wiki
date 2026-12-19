# Item Arrays

## Vanilla component keys

Item arrays, wherever they come from, carry vanilla component keys in snake_case.
For example: `custom_name`, `custom_model_data`, `item_model`, `item_name`, `tooltip_display`, mob variants, `enchantments`, `tool`, `consumable`, `can_break`, `damage_resistant`, `break_sound`, `container_loot`, `sulfur_cube_content`, `container`, `potion_contents`, `profile`, `written_book_content`, `attribute_modifiers` and more.

- A vanilla key set to `null` removes that component from the item.
- Item matching (`phas_item`, `ptake_item`, …) compares `custom_name`, `lore`, `enchantments` and `custom_model_data`.

## Old keys removed in 3.3.5.4

Old keys that have a vanilla key for the same data were removed.
They are no longer read.
Writing one throws a `FormatException` that names the key to use.

| Old key | Vanilla key |
|---|---|
| `display` | `custom_name` |
| `model` | `custom_model_data` |
| `flags` | `tooltip_display` |
| `enchants` | `enchantments` |
| `stored` | `stored_enchantments` |
| `repair` | `repair_cost` |
| `itemmodel` | `item_model` |
| `tooltipstyle` | `tooltip_style` |
| `maxstacksize` | `max_stack_size` |
| `maxdamage` | `max_damage` |
| `glint` | `enchantment_glint_override` |
| `enchantability` | `enchantable` |
| `cooldown` | `use_cooldown` |
| `jukeboxsong` | `jukebox_playable` |
| `noteblocksound` | `note_block_sound` |
| `ominousamplifier` | `ominous_bottle_amplifier` |
| `mapid` | `map_id` |
| `patterns` | `banner_patterns` |
| `basecolor` | `base_color` |
| `variant` | `axolotl_variant` |
| `fishpattern`, `fishcolor`, `fishpatterncolor` | `tropical_fish_pattern`, `tropical_fish_base_color`, `tropical_fish_pattern_color` |
| `color` on dyeable armor | `dyed_color` |

## Old keys removed in 3.3.5.5

3.3.5.5 removed the keys that held items, text, effects, profiles, locations or block states, the same way.

| Old key | Vanilla key |
|---|---|
| `modifiers` | `attribute_modifiers` |
| `items` | `bundle_contents` |
| `inventory` (also the named furnace and brewing stand slots) | `container` |
| `projectiles` | `charged_projectiles` |
| `firework` | `fireworks` |
| `effect` | `firework_explosion` |
| `potiontype`, `potions` | `potion_contents` (`potions` of suspicious stew is `suspicious_stew_effects`) |
| `owner`, `owneruuid`, `texture` | `profile` |
| `title`, `author`, `generation`, `pages` | `written_book_content` (`pages` of a book and quill is `writable_book_content`) |
| `target`, `lodestone` | `lodestone_tracker` |
| `sherds` | `pot_decorations` |
| `remainder` | `use_remainder` |
| `blockdata` | `block_state` |
| `signtext`, `glowing` | `sign_text_front` |
| `backtext`, `backglowing`, `backcolor` | `sign_text_back` |

`color` is gone everywhere.
For potions use `potion_contents.custom_color`, and for signs use `sign_text_front.color`.

## Shape of the vanilla keys

These vanilla keys use vanilla field names and values, with CommandHelper values inside.
The CommandHelper values are item arrays, location arrays, `{r, g, b}` colors and MiniMessage text (book pages, sign lines).
Examples:

- `container: {0: {name: 'DIAMOND'}}` maps a slot number to an item.
  - Furnace: 0 is smelting, 1 is fuel, 2 is the result.
  - Brewing stand: 0 to 2 are bottles, 3 is the ingredient, 4 is fuel.
- `potion_contents: {potion: 'minecraft:long_swiftness', custom_color, custom_effects: [{id, amplifier, duration …}], custom_name}`
- `profile: {name, id, properties: [{name: 'textures', value, signature}], texture, cape, elytra, model: 'wide'}`
  - `texture` is the skin asset key, as in vanilla.
  - A base64 skin is the `textures` property.
- `written_book_content: {title, author, generation: 0, pages, resolved}`
- `fireworks: {flight_duration, explosions: [{shape: 'star', colors, fade_colors, has_trail, has_twinkle}]}`
- `sign_text_front: {messages: [4 lines], color: 'black', has_glowing_text}`
- `pot_decorations: [back, left, right, front]`
- `block_state: {facing: 'north'}`
- `attribute_modifiers: [{type: 'minecraft:armor', id, amount, operation: 'add_value', slot: 'armor', display: {type: 'default'}}]`

Writing also takes old names inside, such as `ORIGINAL`, `BALL_LARGE`, `ADD_NUMBER`, `strength`, `effects`, `fade`, `trail`, `flicker`, `attribute` and slot `HELMET`.

## Keys read in the vanilla shape

`rarity`, `trim`, `food` and `equippable` read in the vanilla shape:

- `rarity: 'epic'`
- `trim: {material: 'minecraft:iron', pattern: 'minecraft:coast'}`
- `food: {nutrition, saturation, can_always_eat}`
- `equippable: {slot: 'head', equip_sound, asset_id, camera_overlay, allowed_entities, dispensable, swappable, damage_on_hurt, equip_on_interact, can_be_sheared, shearing_sound}`

Writing still takes the old shape, such as `EPIC`, `IRON`, `always`, `sound`, `asset`, `overlay`, `entities`, `damageable`, `interactable` and slot `HELMET`.

## Keys that stay CommandHelper keys

- Block entity data without a vanilla component: sign `waxed`, decorated pot `item`, furnace `burntime` and `cooktime`, brewing stand `brewtime` and `fuel`, spawner, beehive and command block keys, and `tags`.
- Keys with the vanilla name and shape: `damage`, `unbreakable`, `glider`, `instrument`, `lore`, `recipes`, `waxed`.
- The command block key `customname` is the name of the stored command block, not the item name.

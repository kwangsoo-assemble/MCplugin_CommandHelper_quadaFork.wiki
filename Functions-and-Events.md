# Functions and Events

## New functions

- `get_entity_data` and `set_entity_data`: custom data on an entity.
  They also read data written by CHFeatures.
- `heal_entity`
- `get_tracked_by`
- `get_collision_top`
- `get_trading_inventory` and `set_trading_inventory`
- `is_material_tagged` and `get_material_tag`
- `pcursor_item` and `set_pcursor_item`: the item on the mouse cursor.
- `pupdate_inventory`
- `mm_escape` and `mm_plain` (see [Text](Text)).

## Changed functions

- `get_highest_block_at` takes an optional heightmap (`MOTION_BLOCKING_NO_LEAVES`, …).
- `pcooldown` and `set_pcooldown` also take a cooldown group key (`mypack:wand`).
- `play_entity_effect` `HURT` plays the hurt animation again.
- `material_info` has `compostChance`.

## Event data

- Player events carry `uuid`.
- Hand events carry `hand_slot` (the off hand is `-106`).
- Damage and projectile events carry `damager_uuid`, `damager_type`, `shooter_uuid` and `shooter_type`.
  Dispensers also give `shooter_location`.
- Inventory events carry `title`, `holder`, `clicked_inventory` (`TOP`, `BOTTOM` or null), `swap_item` and `swap_slot` (number keys and off-hand swap), and the close `reason`.
- `inventory_open` can change the window title (`modify_event('title', …)`).
- Old keys keep their names and values.

## Prefilters

- The `player` prefilter ignores case everywhere.
  It was added to inventory, item, block, entity and vehicle events.
- Block events got a `world` prefilter.
- `entity_damage_player`: the `id` and `damager` prefilters now mean what the data says (`id` is the player who was hit).
  Use the new `damager_type` prefilter to filter by type.

## New events

- `trade_select`
- `player_trade`
- `block_destroy`

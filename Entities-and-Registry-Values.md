# Entities and Registry Values

## Entities

- `entity_spec` also returns and accepts vanilla-name keys (`variant`, `sound_variant`, `is_baby`, …).
  It covers more mobs too (copper golem, sniffer, camel, allay, warden, …).
- Entity types are returned as vanilla names (`SNOW_GOLEM`, `ITEM`, `CHEST_MINECART`), in functions and in event data.
  Old names (`SNOWMAN`) are still accepted as input.
- Event prefilters compare text, so `type: 'SNOWMAN'` no longer matches.
  Use the vanilla name.

## Registry values

- Vanilla keys take and return lowercase namespaced keys (`minecraft:tabby`, `mypack:spotted`).
  Short names (`tabby`) and old uppercase names are accepted too.
- Old keys keep uppercase names.
  A value added by a datapack or plugin shows as `MYPACK__NAME` instead of an error.
- Fixed values (potion effects, attributes, dye colors, equipment slots, …) stay uppercase, as upstream.
- `play_sound` accepts resource pack sound keys (`mypack:boss.roar`).

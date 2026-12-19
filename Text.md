# Text

## Text is MiniMessage

Functions and events that handle Minecraft text take and return [MiniMessage](https://docs.papermc.io/adventure/minimessage/) strings.
This covers messages, titles, the action bar, entity names, item name and lore, books, signs, inventories, boss bars, scoreboards, the tab list, the MOTD, chat and more.

- Translations (`<lang>`), atlas sprites (`<sprite>`), player heads (`<head>`), click and hover survive a read and write round trip.
- Legacy `§` codes are still accepted.
  Like Bukkit, a color code also turns italic off, so such text reads back with `<!italic>`.
- Text typed by players (chat, signs, books) is returned with tags escaped.
- New functions `mm_escape(text)` and `mm_plain(text)`.
- `strip_colors()` also removes MiniMessage tags.
- `text-output = legacy` in `preferences.ini` returns old `§` strings.
  It is for migration only, because hex colors and sprites are lost.
- Still plain strings: command block minecart names, command descriptions, ban reasons and advancement titles.
- Known issue: messages sent to the console show the tags as text.

## QuadaAdvancedText tags

With the [QuadaAdvancedText](https://github.com/kwangsoo-assemble/MCmod_QuadaAdvancedText) plugin on the server, its tags are accepted too:
`<effect:…>`, `<shadow_type:…>`, `<dye:…>`, `<scale:…>`, `<offset:…>` and `<qat:…>`.

- They give animated text, outlines, gradients and scale.
- Players need the client mod of the same name to see them.
- Without the plugin, only the standard tags are accepted.

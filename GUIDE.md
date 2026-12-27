# KSpells 1.0.0 - guide

## Download

Download KSpells 1.0.0: [GitHub Releases](https://github.com/AQuietSoul/KSpells/releases/tag/v1.0.0)

## Install
1. Close Wurm.
2. Download `KSpells-1.0.0.zip` from the [v1.0.0 release](https://github.com/AQuietSoul/KSpells/releases/tag/v1.0.0).
3. Extract the `mods` folder into `...\Wurm Unlimited\WurmLauncher` (Ago's client mod loader must be installed there).
4. Start Wurm. KSpells works on any Wurm Unlimited server.

## First use
1. Log in. The **Main** spell bar opens, or open it from **Options menu → KSpells**.
2. Click **+** on the bar (or right click the bar and choose **Add spell...**).
3. In the **Add spell** window, pick a deity filter or type part of a spell name in **Search:**, then click the spells you want. They appear on the bar right away.
4. Select a target, and left click a spell icon. If no statuette is active, KSpells activates yours from your inventory by itself (see **Automatic statuette** below).

## The frameless bar
- The bar has no title tab and no wooden window frame. Drag the dotted grip to move it. Drag the corner grip to resize the grid; it snaps to icon slots.
- Right click and choose **Switch to Horizontal** or **Switch to Vertical**.
- **Self** is the on/off button. **+** opens the Add spell window. On a horizontal bar they sit at the right end, Self above +. On a vertical bar they sit side by side at the bottom.
- Icon size is 24-64 px. Use `kspells size <24-64>`, or the right-click choices 36, 44 and 52 px. Right click > **Auto-fit bar** returns the grid to a single line.

## Active & Target strip
- A slim 18 px strip shows your active item and the target a click will use.
- Horizontal bar: `Act: <active item> | Tgt: <target>`.
- Vertical bar: two lines, `A: <active item>` and `T: <target>`.
- When **Self** is ON, the target text is highlighted in gold.
- Right click the bar and choose **Hide Active/Target strip** or **Show Active/Target strip**. Each bar remembers its own choice. A new extra bar starts with the strip hidden.

## Auto targeting and the Self toggle
Targeting is always **Auto**, unless you turn **Self** on. The Self button is shared by every bar.

- **Auto (Self off):** casts on the thing selected in the world (tile, item, wall, creature, player or wound), or on an item highlighted in blue in your Inventory window or an open bag. If both a world target and an inventory item are highlighted, the one you selected more recently wins. If several inventory items are highlighted, the spell is sent to all of them.
- **Self on:** every cast targets yourself. Turn it off to return to Auto.
- **Smart tile fallback:** a tile-only spell uses the clicked world tile when the resolved target is a tile. Otherwise it uses the tile under your feet, including when the current target is an inventory item, a creature, a player, a wall, or nothing is selected.
- If nothing is selected and the spell targets creatures or players, Auto casts on yourself when `autoFallbackSelf=true`.

**Enchanting items in your inventory:** single click the item in your Inventory window or in an open bag (it is highlighted in blue). The strip shows that item as the target. Then click the enchantment on the bar. Highlight several items to send the spell to all of them at once.

## Prayer charm protection
KSpells never targets a prayer charm and never casts with a prayer charm as the active item. If a prayer charm is selected, the target is shown as protected and the click does not cast, so the charm is not destroyed. This applies to prayer charms of any deity.

## Multiple spell bars
You can have up to **8** bars per character.

- Right click a bar > **New spell bar** to add one, or use `kspells new [name]`.
- **Rename bar** offers **Main**, **Healing**, **Enchants**, **Combat**, **Farming** and **Utility**. You can also set any name with `kspells rename <bar> <new name>`.
- The **Bars** submenu lists every bar as shown or hidden. Click a name to show or hide that bar.
- On an extra bar, **Hide <name>** hides it and **Delete <name>** removes it. The Main bar uses **Close KSpells** and cannot be deleted.
- Each bar keeps its own spells, orientation, icon size, strip choice and position.

## Mouse
| Action | Result |
|---|---|
| Left click a spell | cast on the current target |
| Left drag a spell (6 px or more) | move it to another slot |
| Drag the grip | move the bar |
| Drag the corner grip | resize the grid |
| Right click a spell | Cast on self, move, Remove from bar, Add spell..., orientation, icon size, strip, bar entries |
| Right click an empty spot | Add spell..., orientation, icon size, Auto-fit bar, Reset position, strip, bar entries |
| Click **Self** | turn Self on or off for every bar |
| Click **+** | open the Add spell window |
| Hover a spell | tooltip: name, deity, category and a short description |

**Built-in spell descriptions:** hover any spell icon, on a bar or in the Add spell list, to read its name, deity, category and a short summary of its effect.

## Add spell window
- **All**, **Fo**, **Magranon**, **Vynora**, **Libila**: spells of that god.
- **Shared**: spells shared by several gods, and spells common to all gods.
- **Seen**: spells the server offered you this session, including custom server spells.
- **Custom**: shown only when at least one custom server spell is available.
- **Search:** filters by spell name, deity or category as you type.
- Click a spell to add it; click it again to take it off that bar. A green check mark means it is on the bar.

## 108 unique spell icons
All 108 standard spells have their own painted icon, framed in the deity's colour. Fo's **Refresh** has its own icon.

## Custom spells from modded servers
- KSpells watches the **Spells** submenu of right click menus. A spell there that is not one of the 108 standard spells is learned as a custom server spell, with the action number the server sends in that session.
- Known custom spells show their own icon, deity, target and description. Other custom spells show a neutral icon and `Custom server spell (learned from server)` plus the target.
- The **Custom** tab stays hidden on servers without custom spells.
- If you have not opened a Spells menu with that spell yet since logging in, a click may say `Right-click a valid target with your statuette once to learn <spell> for this session.` and nothing is sent.
- Optional file `mods\kspells\custom-spells.tsv`: one spell per line, columns separated by tabs: `name`, `deity`, `target`, `icon`, `description`. The file is not required.

## Show, hide and saved bars
- Each bar remembers whether you left it shown or hidden, including after you restart Wurm. The first time, before any choice is saved, `showOnLogin` decides for the Main bar.
- The **KSpells** button in the Options menu is lit while the Main bar is shown and dimmed while it is hidden.
- Bars are saved per character in `mods\kspells\data\`.

## Settings - mods\kspells.properties
| Setting | Default | Meaning |
|---|---|---|
| `iconSize` | 44 | icon size (24-64) for a character without saved settings |
| `showHeader` | true | kept for older saved files; the frameless bar uses the Active/Target strip instead |
| `autoFallbackSelf` | true | in Auto, with nothing selected, cast creature / player spells on yourself |
| `showOnLogin` | true | show the Main bar on login only when this character has no saved show/hide choice yet |
| `autoSelectStatuette` | true | when you click a spell and your active item is not a statuette, activate one from your inventory first |

## Notes
- **Automatic statuette:** if `autoSelectStatuette=true` and the active item is not a statuette (or nothing is active), clicking a spell looks through your inventory, including bags, and then your equipment, for a statuette. If you carry several, it picks one of the spell's god when there is one. If no statuette is found, the spell is not cast and the message `No statuette found in inventory` is shown.
- KSpells sends the same action as the right click menu does, on the chosen target, with your active item as the source. The server still checks everything (faith, favor, range, target type), so a spell can be refused exactly as from the menu.
- Three entries (Magranon's fire, Stone strike, Ritual of Fog) have no known action number in the game files. They can be cast from the bar once the server has offered them to you in a menu this session; until then a click says so.
- KSpells does not change any game class used for position or rotation, so it works alongside other client mods.

## Console (F1)
`kspells`, `kspells show [bar]`, `kspells hide [bar]`, `kspells reset`, `kspells clear`, `kspells add`, `kspells size <24-64>`, `kspells self [on|off]`, `kspells target [auto|self]`, `kspells list`, `kspells bars`, `kspells new [name]`, `kspells rename <bar> <new name>`, `kspells delete <bar>`.

## Uninstall
Close Wurm and delete `mods\kspells.properties` and the `mods\kspells` folder.

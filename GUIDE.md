# KSpells 1.0.0 - guide

## Download

Download KSpells 1.0.0 (pre-release): [GitHub Releases](https://github.com/AQuietSoul/KSpells/releases)


## First use
1. Log in. The **KSpells** window opens (or open it from **Options menu → KSpells**).
2. Click **+** in the header (or right click the window and choose **Add spell...**).
3. In the **Add spell** window, pick a deity filter or type part of a spell name in **Search:**, then click the spells you want. They appear on the bar right away.
4. Select a target, and left click a spell icon on the bar. If no statuette is active, KSpells activates yours from your inventory by itself (see **Automatic statuette** below).

## The header
- `Active:` is the item you have active (the source of the action, normally your statuette). If it says `(none)`, the spell is still sent, but the server will usually refuse it without a statuette.
- `Target:` is what a click will cast on, depending on the target mode:
  - **Auto** (default): the thing selected in the selection bar (left click a tile, item, wall, creature, player or wound). If nothing is selected it shows `nothing selected (auto)`: a click then casts a ground spell on the tile under your feet, shown in the message after the click (for example `Wild growth on Tile (512, 480)`), and a creature / player spell on yourself when `autoFallbackSelf=true`. Which spells are ground spells comes from the game's target information and the Wurmpedia "Table of spells" (Tile).
  - **Auto** also uses the item highlighted in blue in your Inventory window or in an open bag / container window. It is used when nothing is selected in the world. If both a world target and an inventory item are highlighted, the one you selected more recently wins, for every spell. To always cast on the highlighted inventory item, use **Inv**. It is shown as `Target: <item name> (inv)`.
  - **Inv**: the item highlighted in blue in your inventory, whatever is selected in the world. If nothing is highlighted it shows `(no inventory item highlighted)`. If several items are highlighted (Shift / Ctrl click), the spell is sent to all of them.
  - **Cmb**: your combat target (the fight window target). If you have none, the selected thing is used.
  - **Self**: yourself.
  - **Tile**: the tile under your feet, shown as `Tile (x, y)`.
- **+** opens the Add spell window.
- The size button shows the icon size and cycles 36 → 44 → 52 px.
- The mode button shows **Auto**, **Inv**, **Self**, **Cmb** or **Tile** and cycles through them: Auto, Inv, Self, Cmb, Tile, then Auto again.

## Target modes in practice
Click the mode button to cycle **Auto → Inv → Self → Cmb → Tile**.

- **Auto (default):** leave it on Auto almost all the time. It casts on whatever you click in the world (creature, player, tile, item, wall or wound), or on any item highlighted in blue in your inventory or an open bag. If nothing is selected, ground spells fall back to the tile under your feet, and creature / player spells (buffs, heals) fall back to yourself.
- **Self:** lock to yourself to spam heals on yourself during combat without losing your target.
- **Tile:** lock to cast ground or area spells under your feet without clicking the ground.
- **Inv:** lock to the items highlighted in blue in your inventory or open bags, for fast batch enchanting. Works with grouped `(3x)` stacks and Shift / Ctrl multi-select: the spell goes to every highlighted item.
- **Cmb:** lock to your active combat target.

![KSpells target modes](promo/kspells-targeting.jpg)

**Enchanting items in your inventory:** single click the item in your Inventory window or in an open bag (it is highlighted in blue). The KSpells header shows `Target: <item name> (inv)`. Then click the enchantment on the bar (for example Toxin). Highlight several items to send the spell to all of them at once.

## Mouse
| Action | Result |
|---|---|
| Left click a spell | cast on the current target |
| Left drag a spell (6 px or more) | move it to another slot |
| Right click a spell | Cast on self, Move left, Move right, Remove from bar, Add spell... |
| Right click an empty spot or the header | Add spell..., Cycle icon size, Hide / Show header |
| Mouse wheel over the grid | scroll when there are more rows than fit |
| Hover a spell | tooltip: name, deity, category and a short description of what the spell does |

**Built-in spell descriptions:** hover any spell icon, on the bar or in the Add spell list, to read its name, deity, category and a short summary of its effect, taken from the Wurmpedia spell table.

## Add spell window
- **All**, **Fo**, **Magranon**, **Vynora**, **Libila**: spells of that god.
- **Shared**: spells shared by several gods, and spells common to all gods.
- **Seen**: spells the server offered you this session, including custom server spells. Right click things while holding your statuette, or select things, and the spells you are offered are remembered until you log out.
- **Search:** filters by spell name, deity or category as you type. Esc clears the search, or closes the window if the search is empty.
- Click a spell to add it; click it again to take it off the bar. A green check mark means it is on the bar.

## Custom spells from modded servers
- KSpells watches the **Spells** submenu of right click menus. A spell there that is not one of the 108 standard spells (a new spell, or a standard spell sent under another name) is learned as a custom server spell, with the action number the server sends in that session. Actions outside the Spells submenu are never taken for custom spells.
- Known custom spells show their own icon, deity, target and description. Other custom spells show a neutral icon and `Custom server spell (learned from server)` plus the target.
- **Custom** tab in the Add spell window: shown only when at least one custom spell is available (learned from the server, saved on your bar, or listed in your own file). Standard servers never show it. Custom spells also appear in **Seen**, **All** and search results. Click one to put it on the bar like any other spell.
- Casting: the spell uses the action number learned this session. If you have not opened a Spells menu with that spell yet since logging in, KSpells only uses the number from an earlier session when the game still knows that number under the same spell name. Otherwise the click shows `Right-click a valid target with your statuette once to learn <spell> for this session.` and nothing is sent.
- Automatic statuette: a custom spell with a known god prefers that god's statuette; otherwise any statuette is used.
- Optional file `mods\kspells\custom-spells.tsv`: one spell per line, columns separated by tabs: `name`, `deity` (Fo, Magranon, Vynora, Libila or Shared), `target`, `icon` (a file name from the mod's icons, for example `408_genesis.png`), `description`. Lines starting with # are comments. Spells in this file are listed in the Custom tab immediately. Without the file nothing changes.
- Saved per character in `mods\kspells\data\<character>.properties`: custom spells on the bar are stored as `server:<spell_name>`, with their names and last action numbers.

## Settings - mods\kspells.properties
| Setting | Default | Meaning |
|---|---|---|
| `iconSize` | 44 | icon size (24-64) for a character without saved settings |
| `showHeader` | true | show the header for a character without saved settings |
| `autoFallbackSelf` | true | in Auto mode, with nothing selected, cast creature / player spells on yourself |
| `showOnLogin` | true | open the window when you log in |
| `autoSelectStatuette` | true | when you click a spell and your active item is not a statuette, activate one from your inventory first |

Icon size, header and target mode are then remembered per character in `mods\kspells\data\<character>.properties`, together with the spells on the bar. The window places and sizes are saved by the game with your other window positions.

## Notes
- **Automatic statuette:** if `autoSelectStatuette=true` and the active item is not a statuette (or nothing is active), clicking a spell looks through your inventory, including bags and other containers inside it, and then your equipment, for a statuette. If you carry several, it picks one of the spell's god when there is one (for example `statuette of Fo` for a Fo spell); otherwise it picks the first one found. The statuette becomes your active item, shown in the Active bar and in the KSpells header, and the spell is cast with it on the same click. If no statuette is found, the spell is not cast and the message `No statuette found in inventory` is shown. Set `autoSelectStatuette=false` to always cast with whatever item is active.
- **Scrolling:** in the Add spell list and in the hotbar grid, the mouse wheel down moves down. Only rows and icons that fit completely in the visible area are drawn, so nothing is drawn over the tabs, the search box, the bottom line or the header.
- KSpells sends the same action as the right click menu does, on the chosen target, with your active item as the source. The server still checks everything (faith, favor, range, target type), so a spell can be refused exactly as from the menu.
- Three entries (Magranon's fire, Stone strike, Ritual of Fog) have no known action number in the game files. They can be cast from the bar once the server has offered them to you in a menu this session; until then a click says so.
- KSpells does not change any game class used for position or rotation, so it works alongside other client mods.

## Console (F1)
`kspells`, `kspells show`, `kspells hide`, `kspells reset`, `kspells clear`, `kspells add`, `kspells size <24-64>`, `kspells header`, `kspells mode [auto|inv|self|cmb|tile]`, `kspells list`.

## Uninstall
Close Wurm and delete `mods\kspells.properties` and the `mods\kspells` folder.

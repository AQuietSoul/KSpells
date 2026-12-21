# KSpells 1.0.0 - a spell hotbar for Wurm Unlimited

## Download

Download KSpells 1.0.0 (pre-release): [GitHub Releases](https://github.com/AQuietSoul/KSpells/releases)


KSpells is a client mod for Wurm Unlimited (requires Ago's client mod loader). It adds a resizable **KSpells** window where you put the spells you use. Select a target, click a spell icon, and the spell is cast on that target with the item you have active (your statuette). Every spell has its own painted icon, framed in its deity's colour, and all 108 icons are included in the mod.

If you click a spell without a statuette active, KSpells finds your statuette in your inventory (or bags) by itself, activates it and casts on that same click.

![KSpells 1.0.0 banner](promo/kspells-banner.jpg)

## Requirements
- **Wurm Unlimited client**.
- **Ago's client mod loader**, installed in `...\Wurm Unlimited\WurmLauncher`.
- Works on any Wurm Unlimited server.

## What it does
- **Spell hotbar window**: a grid of spell icons that rearranges itself into rows and columns when you resize the window. If there are more spells than fit, the mouse wheel scrolls the grid.
- **Header**: shows your active item (for example `Active: Statuette of Fo`) and your current target, plus three small buttons:
  - **+** opens the **Add spell** window.
  - **44** (the icon size) cycles the icon size: 36, 44, 52 px.
  - **Auto** / **Inv** / **Self** / **Cmb** / **Tile** cycles the target mode.
- **Click to cast**: left click a spell icon to cast it.
  - **Auto** (default): on the thing you have selected (left click a tile, item, wall, creature, player or wound). An item highlighted in blue in your Inventory window (or an open bag / container window) also counts as a target: it is used when nothing is selected in the world. If both a world target and an inventory item are highlighted, the one you selected more recently wins, for every spell, and the header always shows the target a click will use. To always cast on the highlighted inventory item, use **Inv**. If nothing is selected and no inventory item is highlighted, ground spells are cast on the tile under your feet, and creature / player spells on yourself (`autoFallbackSelf`).
  - **Inv**: on the item highlighted in blue in your inventory, ignoring the world selection.
  - **Self**: on yourself.
  - **Cmb**: on your combat target, or on the selected thing if you have no combat target.
  - **Tile**: on the tile under your feet.
- **Built-in spell descriptions & tooltips**: hover a spell icon, on the bar or in the Add spell list, to see its name, deity, category and a short summary of what the spell does, taken from the Wurmpedia spell table. No need to alt-tab out of the game to look up a spell.
- **Automatic statuette**: if you click a spell and no statuette is active, KSpells looks through your inventory and bags for one (it prefers the statuette of the spell's deity if you carry several), activates it, and casts on that same click.

### Target modes and quick locks
Click the mode button to cycle **Auto → Inv → Self → Cmb → Tile**.

- **Auto (default):** leave it on Auto almost all the time. It casts on whatever you click in the world (creature, player, tile, item, wall or wound), or on any item highlighted in blue in your inventory or an open bag. If nothing is selected, ground spells fall back to the tile under your feet, and creature / player spells (buffs, heals) fall back to yourself.
- **Self:** lock to yourself to spam heals on yourself during combat without losing your target.
- **Tile:** lock to cast ground or area spells under your feet without clicking the ground.
- **Inv:** lock to the items highlighted in blue in your inventory or open bags, for fast batch enchanting. Works with grouped `(3x)` stacks and Shift / Ctrl multi-select: the spell goes to every highlighted item.
- **Cmb:** lock to your active combat target.

![KSpells target modes](promo/kspells-targeting.jpg)

- **Reorder**: drag a spell icon onto another slot to move it (a small drag of 6 px or more, so a normal click still casts).
- **Right click a spell**: **Cast on self**, **Move left**, **Move right**, **Remove from bar**, **Add spell...**.
- **Right click an empty spot**: **Add spell...**, **Cycle icon size**, **Hide / Show header**.
- **Add spell window**: filter by **All**, **Fo**, **Magranon**, **Vynora**, **Libila**, **Shared** or **Seen**, and search by name. **Seen** lists the spells the server has offered you this session (in right click menus and the selection bar). Click a spell to add it to the bar, click it again to remove it. Spells already on the bar have a green check mark.
- **Custom spells from modded servers**: some servers add or rename spells. When you open a right click menu with a **Spells** submenu, KSpells learns any spell there that is not one of the 108 standard spells, using the action number the server sends in that session (custom spells can get different numbers after a server restart, so they are remembered by name). Known custom spells get their own icon (reused from the standard spell they are based on), deity, target and description. Any other custom spell gets a neutral icon and the tooltip `Custom server spell (learned from server)` with its target.
  - The **Add spell** window then shows a **Custom** tab. It is hidden on servers without custom spells, so nothing changes on a standard server. Learned custom spells are also listed in **Seen**, in **All** and in search results.
  - Custom spells on the bar are saved per character by name. After logging in again, click the spell once the server has offered it in a Spells menu this session; until then a click says `Right-click a valid target with your statuette once to learn <spell> for this session.` instead of sending a wrong action.
  - Optional: server admins or players can describe their own custom spells in `mods\kspells\custom-spells.tsv` (tab separated: name, deity, target, icon file, description). Spells listed there appear in the **Custom** tab right away. The file is not required and is not included.
- Shown and hidden from **Options menu → KSpells**, and `kspells` in the console toggles it too. The window place and size, the spells on the bar, icon size, header and target mode are saved per character.

## Fixed after the first 1.0.0 build
- The Add spell window listed 0 spells, and **Seen** stayed empty. The spell list and icons are now read straight from `mods\kspells\kspells.jar`.
- Both windows showed "WARNING: Nameless window" in the title bar. They now show **KSpells** and **KSpells - Add Spell**.
- The target mode button now cycles **Auto** (default), **Self**, **Cmb**, **Tile**, so ground spells can be cast on the tile under you.
- The mouse wheel scrolls the spell list and the hotbar the right way (wheel down = down).
- The Add spell list no longer draws partly visible rows over the deity tabs, the search box or the bottom line, and the hotbar grid no longer draws partly visible icons over its header.
- **Automatic statuette:** when you click a spell and your active item is not a statuette, KSpells activates a statuette from your inventory first (one of the spell's god if you carry several), then casts. New setting `autoSelectStatuette=true`.
- **Inventory targeting:** spells can now be cast on an item highlighted in blue in the Inventory window or in an open bag / container window. If several items are highlighted, the spell is sent to all of them. The active statuette itself and the inventory root are never used as the target. New target mode **Inv**, and the cycle is now **Auto**, **Inv**, **Self**, **Cmb**, **Tile**. The header shows `Target: <item name> (inv)` when the inventory item is the target.

![KSpells features](promo/kspells-features.jpg)

## Install
Close Wurm, then copy the `mods` folder of the zip into `...\Wurm Unlimited\WurmLauncher` (Ago's client mod loader needed). The jar goes in `mods\kspells\kspells.jar` and the settings in `mods\kspells.properties`. Keep `classpath=kspells.jar`.

## Console (F1)
| Command | Does |
|---|---|
| `kspells` | show / hide the window |
| `kspells show` / `hide` / `reset` | show, hide, back to the default place and size |
| `kspells clear` | remove every spell from the bar |
| `kspells add` | open the Add spell window |
| `kspells size <24-64>` | icon size in pixels |
| `kspells header` | header on / off |
| `kspells mode [auto\|inv\|self\|cmb\|tile]` | target mode (no value = next mode) |
| `kspells list` | spells on the bar and current settings |

More detail: **GUIDE.md**.

![KSpells quick start](promo/kspells-quickstart.jpg)

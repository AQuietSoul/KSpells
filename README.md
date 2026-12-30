# KSpells 1.1.0 - frameless spell bars for Wurm Unlimited

## Download

Download KSpells 1.1.0: [GitHub Releases](https://github.com/AQuietSoul/KSpells/releases/tag/v1.1.0)

KSpells is a client mod for Wurm Unlimited (requires Ago's client mod loader). It adds frameless, floating MMO-style spell bars. Put the spells you use on a bar, select a target, and left click a spell icon to cast. Every spell has its own painted icon, framed in its deity's colour, and all 108 icons are included in the mod.

If you click a spell without a statuette active, KSpells finds your statuette in your inventory (or bags) by itself, activates it and casts on that same click.

![KSpells 1.1.0 banner](promo/kspells-banner.jpg)

## Requirements
- **Wurm Unlimited client**.
- **Ago's client mod loader**, installed in `...\Wurm Unlimited\WurmLauncher`.
- Works on any Wurm Unlimited server.

## What it does
- **Frameless floating spell bars**: no title tab and no wooden window frame. Each bar can be **horizontal** or **vertical**. Drag the grip to move it, and drag the corner grip to resize the grid (it snaps to icon slots). Icon size is 24-64 px (`kspells size <24-64>`; the right-click menu offers 36, 44 and 52 px).
- **Multiple independent bars**: up to **8 bars per character**. Start with **Main**, then add bars such as **Healing**, **Enchants**, **Combat**, **Farming** or **Utility**, or give a bar your own name.
  - Right click a bar: **New spell bar**, **Rename bar**, and the **Bars** submenu (each bar marked shown or hidden; click one to show or hide it).
  - Extra bars also have **Hide** and **Delete**. The Main bar can be closed, but not deleted.
  - Console: `kspells bars`, `kspells new [name]`, `kspells rename <bar> <new name>`, `kspells show [bar]`, `kspells hide [bar]`, `kspells delete <bar>`.
- **Slim Active & Target strip**: an 18 px strip shows `Act: ... | Tgt: ...` on a horizontal bar, or two lines (`A:` / `T:`) on a vertical bar. When **Self** or **Tile** is selected, the target text is highlighted in gold. Show or hide the strip on each bar with right click > **Hide Active/Target strip** / **Show Active/Target strip**.
- **Auto / Self / Tile targeting**: the button on the bar shows the current mode and cycles **Auto → Self → Tile → Auto**. The setting is shared by every bar and saved.
  - **Auto**: casts on the thing you have selected (left click a tile, item, wall, creature, player or wound), or on an item highlighted in blue in your Inventory window or an open bag. If both are selected, the one you selected more recently wins.
  - **Self**: every cast targets yourself, so you can heal or buff yourself without losing your selection.
  - **Tile**: casts on the tile under your feet, whatever is selected. In caves this is the cave floor; on a bridge or a finished house floor, it is the floor you are standing on.
  - **Smart tile fallback** in Auto: a tile-only spell uses the clicked world tile when that is the target. Otherwise (an inventory item, creature, player, wall, or nothing selected) it uses the tile under your feet.
- **Prayer charm protection**: a prayer charm is never used as a KSpells target, and KSpells never casts with a prayer charm as the active item. If a prayer charm is the current target, the strip marks it as protected and the click does not cast.
- **108 unique deity spell icons**, including Fo's **Refresh**. Hover a spell icon, on a bar or in the Add spell list, to see its name, deity, category and a short summary of what it does.
- **Skloso and Ivan on Sklotopolis**: two extra tabs in the Add spell window, with 38 spells for Skloso and 36 for Ivan, including Refresh. Both gods use a Magranon statuette. `sklotopolisMode=auto` in `mods\kspells.properties` detects Sklotopolis servers; use `true` to always show these tabs or `false` to hide them.
- **Your own god tabs**: add gods and their standard or custom spells to `mods\kspells\gods.properties`. They appear on any server. See **GUIDE.md**.
- **Custom server spells**: spells added or renamed by a modded server are learned automatically from the **Spells** submenu and appear in a **Custom** tab in the Add spell window. The tab stays hidden on standard servers.
- **Automatic statuette**: if you click a spell and no statuette is active, KSpells looks through your inventory and bags for one (it prefers the statuette of the spell's deity if you carry several), activates it, and casts on that same click.
- **Show / hide persistence**: each bar remembers whether you left it shown or hidden, across Wurm restarts. On the first run, before you have chosen, `showOnLogin` decides. The **KSpells** button in the Options menu stays lit while the Main bar is shown and dimmed while it is hidden. Bars, spells, names, orientation, icon size and strip choice are saved per character.

![KSpells features](promo/kspells-features.jpg)

![KSpells icons by deity](promo/kspells-deities.jpg)

## Right click a bar
- On a spell: **Cast on self**, move the spell, **Remove from bar**, **Add spell...**, **Switch to Horizontal** / **Switch to Vertical**, icon size, **Hide / Show Active/Target strip**, then the bar entries.
- On an empty spot: **Add spell...**, orientation, icon size, **Auto-fit bar**, **Reset position**, **Hide / Show Active/Target strip**, then the bar entries.
- Bar entries: **New spell bar**, **Rename bar**, **Bars**, and either **Close KSpells** (Main) or **Hide** / **Delete** (extra bars).

## Add spell window
Filter by **All**, **Fo**, **Magranon**, **Vynora**, **Libila**, **Shared** or **Seen**, and search by name. **Seen** lists the spells the server has offered you this session. **Custom** appears only when a custom server spell is available. **Skloso** and **Ivan** appear on Sklotopolis, and gods defined in `mods\kspells\gods.properties` get their own tabs. Click a spell to add it to the bar, click it again to remove it. Spells already on that bar have a green check mark.

## Install
Close Wurm, then extract the `mods` folder from `KSpells-1.1.0.zip` into `...\Wurm Unlimited\WurmLauncher` (Ago's client mod loader must be installed there). The jar goes in `mods\kspells\kspells.jar` and the settings in `mods\kspells.properties`. Keep `classpath=kspells.jar`.

Upgrading from 1.0.0: back up your existing `mods\kspells.properties` first if you changed any settings, because extracting the new zip can replace that file. Add `sklotopolisMode=auto` if you restore your older settings. KSpells creates `mods\kspells\gods.properties` automatically, and this zip leaves an existing copy untouched.

## Console (F1)
| Command | Does |
|---|---|
| `kspells` | show / hide the Main bar |
| `kspells show [bar]` / `hide [bar]` | show or hide the Main bar, or the named bar |
| `kspells reset` | back to the default place and size |
| `kspells clear` | remove every spell from the bar |
| `kspells add` | open the Add spell window |
| `kspells size <24-64>` | icon size in pixels |
| `kspells target [auto\|self\|tile]` | choose Auto, Self or Tile (no value = cycle to the next mode) |
| `kspells self [on\|off]` | Self, or Auto when off (no value = switch Self on or off) |
| `kspells tile [on\|off]` | Tile, or Auto when off (no value = switch Tile on or off) |
| `kspells bars` | list the bars |
| `kspells new [name]` | create a spell bar |
| `kspells rename <bar> <new name>` | rename a bar |
| `kspells delete <bar>` | delete an extra bar |
| `kspells list` | spells on the bar and current settings |

More detail: **GUIDE.md**.

![KSpells quick start](promo/kspells-quickstart.jpg)

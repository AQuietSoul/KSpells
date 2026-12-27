# KSpells 1.0.0 - frameless spell bars for Wurm Unlimited

## Download

Download KSpells 1.0.0: [GitHub Releases](https://github.com/AQuietSoul/KSpells/releases/tag/v1.0.0)

KSpells is a client mod for Wurm Unlimited (requires Ago's client mod loader). It adds frameless, floating MMO-style spell bars. Put the spells you use on a bar, select a target, and left click a spell icon to cast. Every spell has its own painted icon, framed in its deity's colour, and all 108 icons are included in the mod.

If you click a spell without a statuette active, KSpells finds your statuette in your inventory (or bags) by itself, activates it and casts on that same click.

![KSpells 1.0.0 banner](promo/kspells-banner.jpg)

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
- **Slim Active & Target strip**: an 18 px strip shows `Act: ... | Tgt: ...` on a horizontal bar, or two lines (`A:` / `T:`) on a vertical bar. When **Self** is ON, the target text is highlighted in gold. Show or hide the strip on each bar with right click > **Hide Active/Target strip** / **Show Active/Target strip**.
- **Always Auto, plus one Self toggle**: targeting stays on Auto. The **Self** button on the bar turns Self on or off, and the setting is shared by every bar. There is no Auto button and no cycle of target modes.
  - **Auto** (Self off): casts on the thing you have selected (left click a tile, item, wall, creature, player or wound), or on an item highlighted in blue in your Inventory window or an open bag. If both are selected, the one you selected more recently wins.
  - **Self** on: every cast targets yourself, so you can heal or buff yourself without losing your selection.
  - **Smart tile fallback**: a tile-only spell uses the clicked world tile when that is the target. Otherwise (an inventory item, creature, player, wall, or nothing selected) it uses the tile under your feet.
- **Prayer charm protection**: a prayer charm is never used as a KSpells target, and KSpells never casts with a prayer charm as the active item. If a prayer charm is the current target, the strip marks it as protected and the click does not cast.
- **108 unique deity spell icons**, including Fo's **Refresh**. Hover a spell icon, on a bar or in the Add spell list, to see its name, deity, category and a short summary of what it does.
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
Filter by **All**, **Fo**, **Magranon**, **Vynora**, **Libila**, **Shared** or **Seen**, and search by name. **Seen** lists the spells the server has offered you this session. **Custom** appears only when a custom server spell is available. Click a spell to add it to the bar, click it again to remove it. Spells already on that bar have a green check mark.

## Install
Close Wurm, then extract the `mods` folder from `KSpells-1.0.0.zip` into `...\Wurm Unlimited\WurmLauncher` (Ago's client mod loader must be installed there). The jar goes in `mods\kspells\kspells.jar` and the settings in `mods\kspells.properties`. Keep `classpath=kspells.jar`.

## Console (F1)
| Command | Does |
|---|---|
| `kspells` | show / hide the Main bar |
| `kspells show [bar]` / `hide [bar]` | show or hide the Main bar, or the named bar |
| `kspells reset` | back to the default place and size |
| `kspells clear` | remove every spell from the bar |
| `kspells add` | open the Add spell window |
| `kspells size <24-64>` | icon size in pixels |
| `kspells self [on\|off]` | Self toggle (no value = switch it) |
| `kspells target [auto\|self]` | Auto targeting or Self (no value = show the current setting) |
| `kspells bars` | list the bars |
| `kspells new [name]` | create a spell bar |
| `kspells rename <bar> <new name>` | rename a bar |
| `kspells delete <bar>` | delete an extra bar |
| `kspells list` | spells on the bar and current settings |

More detail: **GUIDE.md**.

![KSpells quick start](promo/kspells-quickstart.jpg)

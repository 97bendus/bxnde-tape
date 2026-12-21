<div align="center">

# bxnde-tape

**Police tape per job that bends when you walk into it and snaps back like a rubber band.**

![version](https://img.shields.io/badge/version-2.2.3-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

Police tape per job: stretch a tape between poles, signs, walls or anything else with two points. every job has its own label and colours (POLICE, SHERIFF, HIGHWAY PATROL, GOVERNMENT by default, with your logo between the labels), printed on both sides and readable from both, the tape sags a little, sways in the wind, bends when someone walks into it and snaps back like a rubber band, and every player sees the same tapes. No config file: everything is set in game and stored in the database.

## Features

- **Placing** (`/tape`): aim with the camera, **E** sets the first point, **E** again places the tape. **G** removes the nearest tape, **X** drops the first point or leaves the mode. After the first point a faded copy of the real tape follows the aim (red where it cannot be placed). A key hints panel (right, left, top or bottom, a setting) shows the keys and the current length. Using the tape item starts placing too.
- **Tapes per job** (Tapes page): job, label, tape colour, label colour, logo on / off, minimum grade, own required item, on / off, with live preview. Only jobs with an enabled tape can place and remove tape. Optional required item (picker from the inventory).
- **Rules**: reach, minimum / maximum length, remove distance, cooldown, whether jobs may remove each other's tape. Every check runs on the server.
- **Physics** (Physics page): walking into a tape bends it at the body and it moves with the player. Pushed far and held still it trembles, then snaps back like a rubber band, swings past its place and settles; the player is thrown back. Max stretch, bounce, hold and tremble time, throw on / off and force are settings. Every client simulates the players near it.
- **Limits**: per player and server-wide, lifetime (0 = never), kept after a restart or not.
- **Look**: width, label size, sag, wind, draw distance, day / night brightness, with a live preview on the panel. Applies to everyone right after saving, placed tapes included.
- **Active tapes**: every placed tape with location, job, player, length and age; waypoint, teleport, remove, remove all.
- In-game settings panel (`/tapeconfig`) with step-by-step tutorial.
- 15 languages.

## Requirements
- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge 0.21.0 or newer
- A framework: QBCore, Qbox, ESX or qs-core
- Optional: bxnde-interface (the bxnde look for notifications, menus, key hints...)

## Installation

1. **Download** `bxnde-tape` from the [Cfx.re portal](https://portal.cfx.re/assets/granted-assets) (Granted assets) and unzip it.
2. **Put the folder** in your resources, for example `resources/[bxnde]/bxnde-tape`. Keep the folder name `bxnde-tape`: exports and events use it.
3. **Install bxnde-bridge** 0.21.0 or newer (free, it connects the script to your framework, inventory, notify...) and [oxmysql](https://github.com/overextended/oxmysql) if you have not yet.
4. **server.cfg**: start it after oxmysql, your framework, your inventory and bxnde-bridge:
   ```cfg
   ensure oxmysql
   ensure qb-core              # your framework: qb-core / qbx_core / es_extended / qs-core
   ensure ox_inventory         # your inventory (any supported one)
   ensure bxnde-bridge
   ensure bxnde-interface      # optional: the bxnde UI
   ensure bxnde-tape
   ```
5. **Permissions**: the settings panel opens for players with the `command` ACE (usually admins); the `bxnde-tape.admin` ACE always has full access:
   ```cfg
   add_ace group.admin command allow
   add_principal identifier.fivem:1234567 group.admin   # you
   ```
   Who can do what is then set in game. Locked out? Server console: `bxnde-tape:resetperms`.
6. **Items**: register the items in your inventory, see [Items](#items) below.
7. **Start the server.** No SQL import: the `bxnde_tape_*` tables are created automatically. The console shows `[bxnde-tape] started (v2.1.3)`.
8. **Set it up in game**:
   - `/tapeconfig`: one tape per job (label, colours, logo, item), placing rules.
   - Players: `/tape` or use the tape item.

**Updating**: download the new version, replace the `bxnde-tape` folder and restart it. Settings and data stay in the database (older data is converted on the first start). The server console tells you when an update is out.

## Items

Optional: one tape item per job, picked per tape on the **Tapes** page, or one shared item on the **Placing** page. Using the item starts placing mode.

| Item | Label | Weight | Usable | Note |
|---|---|---|---|---|
| `police_tape` | Police tape | 300 | yes | Police barrier tape |
| `sheriff_tape` | Sheriff tape | 300 | yes | Sheriff barrier tape |
| `sahp_tape` | Highway Patrol tape | 300 | yes | Highway patrol barrier tape |
| `gov_tape` | Government tape | 300 | yes | Government barrier tape |

Item images (PNG, 256×256) are in the `install/` folder of `bxnde-tape`. Copy them into the image folder of your inventory (paths below).

The script talks to the inventory only through bxnde-bridge, so any inventory the bridge supports works. Pick yours:

<details>
<summary><b>qs-inventory</b></summary>

Either add them in game with the **Item Creator** of qs-inventory (name, label, weight, image, description as in the table), or in `qs-inventory/shared/items.lua`:

```lua
['police_tape'] = { name = 'police_tape', label = 'Police tape', weight = 300, type = 'item', image = 'police_tape.png', unique = false, useable = true, shouldClose = true, description = 'Police barrier tape' },
['sheriff_tape'] = { name = 'sheriff_tape', label = 'Sheriff tape', weight = 300, type = 'item', image = 'sheriff_tape.png', unique = false, useable = true, shouldClose = true, description = 'Sheriff barrier tape' },
['sahp_tape'] = { name = 'sahp_tape', label = 'Highway Patrol tape', weight = 300, type = 'item', image = 'sahp_tape.png', unique = false, useable = true, shouldClose = true, description = 'Highway patrol barrier tape' },
['gov_tape'] = { name = 'gov_tape', label = 'Government tape', weight = 300, type = 'item', image = 'gov_tape.png', unique = false, useable = true, shouldClose = true, description = 'Government barrier tape' },
```

Images: `qs-inventory/html/images/` (2.x) or `qs-inventory/web/dist/images/` (3.x). Restart qs-inventory after adding items.

</details>

<details>
<summary><b>ox_inventory</b> (also Qbox / qbx_core)</summary>

`ox_inventory/data/items.lua`:

```lua
['police_tape'] = { label = 'Police tape', weight = 300, stack = true, close = true, description = 'Police barrier tape' },
['sheriff_tape'] = { label = 'Sheriff tape', weight = 300, stack = true, close = true, description = 'Sheriff barrier tape' },
['sahp_tape'] = { label = 'Highway Patrol tape', weight = 300, stack = true, close = true, description = 'Highway patrol barrier tape' },
['gov_tape'] = { label = 'Government tape', weight = 300, stack = true, close = true, description = 'Government barrier tape' },
```

Images: `ox_inventory/web/images/`. Usable items are registered by the script, no `server.export` needed.

</details>

<details>
<summary><b>qb-inventory / QBCore</b></summary>

`qb-core/shared/items.lua`:

```lua
police_tape = { name = 'police_tape', label = 'Police tape', weight = 300, type = 'item', image = 'police_tape.png', unique = false, useable = true, shouldClose = true, description = 'Police barrier tape' },
sheriff_tape = { name = 'sheriff_tape', label = 'Sheriff tape', weight = 300, type = 'item', image = 'sheriff_tape.png', unique = false, useable = true, shouldClose = true, description = 'Sheriff barrier tape' },
sahp_tape = { name = 'sahp_tape', label = 'Highway Patrol tape', weight = 300, type = 'item', image = 'sahp_tape.png', unique = false, useable = true, shouldClose = true, description = 'Highway patrol barrier tape' },
gov_tape = { name = 'gov_tape', label = 'Government tape', weight = 300, type = 'item', image = 'gov_tape.png', unique = false, useable = true, shouldClose = true, description = 'Government barrier tape' },
```

Images: `qb-inventory/html/images/`.

</details>

<details>
<summary><b>ESX</b> (es_extended default inventory)</summary>

Run once in your database:

```sql
INSERT IGNORE INTO `items` (`name`, `label`, `weight`, `rare`, `can_remove`) VALUES
  ('police_tape', 'Police tape', 1, 0, 1),
  ('sheriff_tape', 'Sheriff tape', 1, 0, 1),
  ('sahp_tape', 'Highway Patrol tape', 1, 0, 1),
  ('gov_tape', 'Government tape', 1, 0, 1);
```

Images: the image folder of your inventory UI.

</details>

<details>
<summary><b>codem-inventory</b></summary>

`codem-inventory/config/itemlist.lua` (same fields as QBCore):

```lua
['police_tape'] = { name = 'police_tape', label = 'Police tape', weight = 300, type = 'item', image = 'police_tape.png', unique = false, useable = true, shouldClose = true, description = 'Police barrier tape' },
['sheriff_tape'] = { name = 'sheriff_tape', label = 'Sheriff tape', weight = 300, type = 'item', image = 'sheriff_tape.png', unique = false, useable = true, shouldClose = true, description = 'Sheriff barrier tape' },
['sahp_tape'] = { name = 'sahp_tape', label = 'Highway Patrol tape', weight = 300, type = 'item', image = 'sahp_tape.png', unique = false, useable = true, shouldClose = true, description = 'Highway patrol barrier tape' },
['gov_tape'] = { name = 'gov_tape', label = 'Government tape', weight = 300, type = 'item', image = 'gov_tape.png', unique = false, useable = true, shouldClose = true, description = 'Government barrier tape' },
```

Images: the item image folder of codem-inventory.

</details>

<details>
<summary><b>tgiann-inventory, core_inventory, origen_inventory, ak47_inventory</b></summary>

These use the item list of your framework (or their own list in the same format). Add the items in the **QBCore** format above on QBCore / Qbox, in the **ox_inventory** format where the inventory reads ox items, or with the **ESX** SQL on ESX, then copy the images into the image folder of the inventory.

</details>

## Commands

| Command | Description |
|---|---|
| `/tape` | Placing mode (name configurable) |
| `/tapeconfig` | Settings panel and active tapes (name configurable) |
| `bxnde-tape:clear [id]` | Console / admin: removes one tape, or every tape without an id |
| `bxnde-tape:resetperms` | Server console: resets the panel permission |

## Permissions

Every action has its own rule on the **Permissions** page of the panel: ACE permissions, framework groups and jobs (`police` = every grade, `police:2` = grade 2 and up). A player matching any part of a rule may do the action. By default every rule allows the `command` ACE (older single rules are copied to every action on the first start).

| Action | What it allows |
|---|---|
| `config` | Open and save the settings window. |
| `manage` | Remove any tape and clear all. |

The `bxnde-tape.admin` ACE and the server console may always do everything. `bxnde-tape:resetperms` (server console) restores the defaults.

```
add_ace group.admin bxnde-tape.admin allow
```

## Security

Every request from a client is checked by the server before it runs (settings on the **Security** page):

- session token per player on every callback and server event
- rate limit per player and smallest gap per request type (spam)
- payload checks: types, size, nesting, numbers
- unknown requests, wrong tokens and actions without any permission are violations
- violations are logged to the console, fire `bxnde-tape:server:violation` (src, kind, detail, count) and the `OnSecurityViolation` hook, and kick the player after a number of them (default 5 in 10 minutes)

## Customisation

`client/custom.lua` and `server/custom.lua` are not escrowed. Returning `false` from a `Can*` / `Before*` hook cancels the action.

| Hook | Side | Description |
|---|---|---|
| `Custom.CanPlaceTape(src, job)` | server | extra check after job and grade; `false` = no placing / removing |
| `Custom.BeforePlaceTape(src, tape)` | server | `false` blocks the tape |
| `Custom.OnTapePlaced(tape, src)` | server | after a tape was placed |
| `Custom.OnTapeRemoved(tape, reason, src)` | server | reason: `removed`, `admin`, `expired` |
| `Custom.OnSecurityViolation(src, kind, detail, count)` | server | after a security violation (kind: `token`, `rate`, `payload`, `unknown`, `permission`) |

Labels are drawn by `textures/tape.html` (in a DUI) from the text and colours of the Tapes page, with `textures/wf_logo.png` between them (replace the file to change the logo). `textures/police_tape.png` is only the fallback while a label loads.

## Server exports

```lua
exports['bxnde-tape']:GetSettings()              -- current settings
exports['bxnde-tape']:OpenSettings(source)       -- opens the panel (permission checked)
exports['bxnde-tape']:GetTapes()                 -- every tape with details, newest first
exports['bxnde-tape']:GetTape(id)                -- one tape or nil
exports['bxnde-tape']:CanPlace(source)           -- job, grade and custom hook
exports['bxnde-tape']:PlaceTape(source, a, b)    -- every check; returns ok, error
exports['bxnde-tape']:RemoveTape(id)             -- no checks
exports['bxnde-tape']:ClearTapes()               -- returns how many were removed
```

## Client exports

```lua
exports['bxnde-tape']:IsOpen()                   -- a window of this resource is open
exports['bxnde-tape']:Close()
exports['bxnde-tape']:IsPlacing()
exports['bxnde-tape']:StartPlacing()             -- permission checked by the server
exports['bxnde-tape']:StopPlacing()
exports['bxnde-tape']:GetTapes()                 -- public tape data
```

## Events

Server (`AddEventHandler`):

```lua
AddEventHandler('bxnde-tape:server:settingsSaved', function(settings) end)
AddEventHandler('bxnde-tape:server:placed', function(tape, src) end)
AddEventHandler('bxnde-tape:server:removed', function(id, reason, src) end)   -- id -1 + 'cleared' = every tape
```

Client (`AddEventHandler`):

```lua
AddEventHandler('bxnde-tape:client:menuOpened', function(view) end)   -- config
AddEventHandler('bxnde-tape:client:menuClosed', function(view) end)
AddEventHandler('bxnde-tape:client:refresh', function() end)          -- settings synced
AddEventHandler('bxnde-tape:client:tapesUpdated', function(id) end)   -- id nil = full sync
AddEventHandler('bxnde-tape:client:placingStarted', function() end)
AddEventHandler('bxnde-tape:client:placingStopped', function() end)
AddEventHandler('bxnde-tape:client:snapped', function() end)          -- a tape snapped back and threw the local player
```

## Update check

A few seconds after start the resource asks the bxnde store for its newest version and prints the answer in the server console (up to date, or the versions and changes you are missing with the download link). Only the resource name and the running version are sent. Turn it off for every bxnde resource with `set bxnde_versioncheck 0`.

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>

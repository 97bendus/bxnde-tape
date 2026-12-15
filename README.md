<div align="center">

# bxnde-tape

**Police tape per job that bends when you walk into it and snaps back like a rubber band.**

![version](https://img.shields.io/badge/version-2.1.0-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-15-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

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
- bxnde-bridge >= 0.17.0 (framework, inventory, notify, permissions, theme)

## Installation

1. Put the `bxnde-tape` folder in your resources.
2. `server.cfg`:
   ```
   ensure oxmysql
   ensure bxnde-bridge
   ensure bxnde-tape
   ```
3. Optional items: one tape item per job (images in `install/`), picked per tape on the Tapes page, or one shared item on the Placing page. Using the item starts placing mode.
   ```lua
   ['police_tape']  = { label = 'Police tape',         weight = 300, stack = true, close = true, description = 'A roll of police barrier tape' },
   ['sheriff_tape'] = { label = 'Sheriff tape',        weight = 300, stack = true, close = true, description = 'A roll of sheriff barrier tape' },
   ['sahp_tape']    = { label = 'Highway Patrol tape', weight = 300, stack = true, close = true, description = 'A roll of highway patrol barrier tape' },
   ['gov_tape']     = { label = 'Government tape',     weight = 300, stack = true, close = true, description = 'A roll of government barrier tape' },
   ```
4. In game: `/tapeconfig`.

Updating from the version released as `matiasz-szalag`: the old `matiasz_szalag_*` tables are renamed on the first start, tapes and settings are kept. Events and exports now use the `bxnde-tape` name.

No SQL import is needed, the `bxnde_tape_*` tables are created automatically.

## Commands

| Command | Description |
|---|---|
| `/tape` | Placing mode (name configurable) |
| `/tapeconfig` | Settings panel and active tapes (name configurable) |
| `bxnde-tape:clear [id]` | Console / admin: removes one tape, or every tape without an id |
| `bxnde-tape:resetperms` | Server console: resets the panel permission |

## Permissions

By default anyone with the `command` ACE or in the groups `owner`, `superadmin`, `admin`, `god` can open the panel; this can be changed on the panel. The `bxnde-tape.admin` ACE always has access:

```
add_ace group.admin bxnde-tape.admin allow
```

Placing is not an admin permission: it depends on the tapes (job + minimum grade) of the Tapes page.

## Customisation

`client/custom.lua` and `server/custom.lua` are not escrowed. Returning `false` from a `Can*` / `Before*` hook cancels the action.

| Hook | Side | Description |
|---|---|---|
| `Custom.CanPlaceTape(src, job)` | server | extra check after job and grade; `false` = no placing / removing |
| `Custom.BeforePlaceTape(src, tape)` | server | `false` blocks the tape |
| `Custom.OnTapePlaced(tape, src)` | server | after a tape was placed |
| `Custom.OnTapeRemoved(tape, reason, src)` | server | reason: `removed`, `admin`, `expired` |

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

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>

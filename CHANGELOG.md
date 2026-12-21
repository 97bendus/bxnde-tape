# Changelog

## [2.2.3] - 2026-12-21

### Changed
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [2.2.2] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [2.2.1] - 2026-12-18

### Changed
- Requires bxnde-bridge 0.21.0 or newer.

### Fixed
- Tape could be placed while dead or downed; dying now stops the placing mode.
- Missing translations of the settings panel in every language.
- The Integrations page of the settings shows the alert, context, dispatch, input, skill check and weather modules translated in every language.

### Files
- `CHANGELOG.md`
- `client/modules/placing.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `README.md`

## [2.2.0] - 2026-12-18

### Added
- Server side security with its own settings page (Security): session token on every request, rate limit and spam protection, payload checks, unknown trigger detection, permission checks on every admin request. Violations are logged, fire `bxnde-tape:server:violation` and the `OnSecurityViolation` hook, and kick after a number of them.
- Permissions per action: every action (`config`, `manage`) has its own rule with ACE permissions, framework groups and jobs (`police` or `police:2`). The old single rule is copied to every action on the first start.

### Files
- `CHANGELOG.md`
- `README.md`
- `client/modules/nui.lua`
- `client/modules/placing.lua`
- `client/modules/state.lua`
- `fxmanifest.lua`
- `locales/*.json`
- `server/custom.lua`
- `server/main.lua`
- `server/modules/admin.lua`
- `server/modules/settings.lua`
- `server/modules/tapes.lua`
- `server/permissions.lua`
- `server/security.lua`
- `shared/defaults.lua`
- `shared/utils.lua`
- `web/*`

## [2.1.3] - 2026-12-18

### Added
- Item pictures from the inventory in the item pickers. Long names stay on one line and end with "...".

### Fixed
- The look (layout and accent colour) is now the same in every bxnde script. Saving it in the settings of any bxnde script changes it everywhere, so all windows open with the look you picked.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `client/modules/nui.lua`
- `server/modules/admin.lua`
- `server/modules/settings.lua`
- `web/*`

## [2.1.2] - 2026-12-16

### Added
- Update check: a few seconds after start the server console shows if a newer version is out, with the changes you are missing and the download link. Only the resource name and the running version are sent. `set bxnde_versioncheck 0` turns it off.

### Files
- `CHANGELOG.md`
- `fxmanifest.lua`
- `README.md`
- `server/modules/version.lua` (new)
- `web/*`

## [2.1.1] - 2026-12-16

### Changed
- Faster: tapes that are not on screen are not drawn (their physics still runs).
- Faster: player positions for the tape physics are read once per frame, not once per tape.

### Files
- `CHANGELOG.md`
- `client/modules/render.lua`
- `fxmanifest.lua`

## [2.1.0] - 2026-12-15

### Added
- Own required item per tape (Tapes page): every job can have its own tape item, because every tape looks different. Empty = the item of the Placing page.
- Item images for the 4 default tapes in `install/`: `police_tape.png`, `sheriff_tape.png`, `sahp_tape.png`, `gov_tape.png`.

### Fixed
- Using the tape item now really starts placing mode (the bridge had no usable item function). Using the tape of another job shows an error.

### Files
- `CHANGELOG.md`
- `README.md`
- `fxmanifest.lua`
- `install/*.png`
- `locales/*.json`
- `server/modules/settings.lua`
- `server/modules/tapes.lua`
- `shared/defaults.lua`
- `types/tape.lua`
- `web/src/types.ts`, `web/src/views/Config.tsx`

## [2.0.0] - 2026-12-15

### Added
- Physics: walking into a tape bends it at the body and it moves with the player. Pushed far and held still, it trembles, then snaps back like a rubber band and throws the player back. New Physics page: on / off, max stretch, bounce, hold time, tremble time, throw on / off, throw force.
- Preview while placing: after the first point a faded copy of the real tape (with sag) follows the aim, red where it cannot be placed. Setting for on / off and opacity.
- Key hints position setting (right, left, top, bottom). Default: right side, middle, so a HUD at the bottom does not hide it.
- Item image `install/police_tape.png` and item example in the README.
- Client event `bxnde-tape:client:snapped`.

### Changed
- New name: `bxnde-tape` (was `matiasz-szalag`). Tables are renamed on the first start (`matiasz_szalag_*` -> `bxnde_tape_*`), tapes and settings are kept. Events, exports and the ACE use the new name.
- Default commands: `/tape` and `/tapeconfig` (saved commands stay).
- Labels keep running across the bend of a pushed tape.

### Files
- `CHANGELOG.md`
- `README.md`
- `client/modules/placing.lua`
- `client/modules/render.lua`
- every file (renamed resource)
- `install/police_tape.png` (new)
- `locales/*.json`
- `server/modules/database.lua`
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `types/tape.lua` (was `types/szalag.lua`)
- `web/src/App.tsx`, `web/src/mock.ts`, `web/src/types.ts`, `web/src/views/Config.tsx`, `web/src/views/Overlays.tsx`

## [1.1.0] - 2026-12-15

### Changed
- New tape colours for the WF logo: dark two-colour gradient background, diagonal stripes and coloured edge bands.
- Police: blue + cyan, Sheriff: brown + gold, Highway Patrol: blue + yellow, Government: green + mint.
- Per style on the panel: background colour 1, background colour 2, stripe colour, label colour.
- Saved old (yellow / white) styles get the new colours on start.

## [1.0.0] - 2026-12-15

### Added
- Tape per job: own label, tape colour, label colour, minimum grade and on / off on the new Tapes page, with live preview. Defaults: POLICE (police), SHERIFF (sheriff), HIGHWAY PATROL (sahp), GOVERNMENT (government).
- Labels drawn in a DUI (`textures/tape.html`), the tile length follows the label.
- Placing mode with key hints panel (E point, G remove, X cancel) and current length.
- Active tapes page: waypoint, teleport, remove, remove all.
- Exports and events for other scripts (see README).

### Changed
- Built in the bxnde layout: bxnde-bridge for every integration, modules, React settings panel, 15 languages.
- Settings are stored in `matiasz_szalag_settings`, tapes in `matiasz_szalag_tapes`.
- Look: *Label length* replaced by *Label size* (%).

### Files
- `CHANGELOG.md` (new)
- `README.md` (new)
- `client/*` (new)
- `fxmanifest.lua` (new)
- `locales/*` (new)
- `server/*` (new)
- `shared/*` (new)
- `textures/police_tape.png` (new)
- `textures/tape.html` (new)
- `textures/wf_logo.png` (new)
- `types/szalag.lua` (new)
- `web/*` (new)

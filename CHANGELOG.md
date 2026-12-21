# Changelog

## [0.3.0] - 2026-12-21

### Added
- Items for everything: 26 items with their own images (tools, wear parts, crafting materials). The script creates the missing ones in the inventory by itself, with the images (can be switched off).
- Self check page in the settings: missing items, props resource, 3D texts, workshop points, jobs and Discord webhooks, with a fix button where possible. The console shows the result at start, and staff get a notice when something is wrong.

### Changed
- Commands are now `/mechanic_tablet` and `/mechanic_call`. Old saved names are moved over by themselves.
- Lighter, denser look for the player windows (tablet, tuning, counter, crafting): thin lines, flat lists, smaller headings and less padding. The settings windows keep the full look.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `items/*.png` (new, 26 images)
- `shared/items.lua` (new), `shared/defaults.lua`
- `server/modules/selfcheck.lua` (new), `server/modules/admin.lua`, `server/modules/settings.lua`
- `client/modules/actions.lua`, `client/modules/nui.lua`
- `locales/hu.json`, `locales/en.json`
- `web/*` (self check page, dense look)

## [0.2.0] - 2026-12-21

### Added
- Real parts: every work order line is carried and fitted piece by piece. The old part comes off, goes to the old parts point, the new one comes from the parts shelf.
- Wheels, brakes and suspension go wheel by wheel. Each place on the car has its own animation, tool, door or hood opening and sound.
- Cinematic camera while removing and fitting. Real recorded tool sounds (CC0, see SOUNDS.md) that nearby players hear too.
- Paint zones: the car stands in a spray booth, all 4 sides are sprayed with the spray gun, coloured mist, drying.
- Task panel on the right side: it always says what to do now and shows the steps, the items of the order and the keys.
- Install tutorial: every step is explained in the task panel until the mechanic did it once (can be switched off).
- Tuning cart: put many parts in the cart, then check them on the cart page (grouped, subtotal, discount, estimated work time) and pay.
- The tablet is a real tablet in your hands with an animation. The camera turns to you and the page opens on the right side of the screen.
- Rig lab (`/mechanic_rig`): try every prop in the hands, every work animation and every sound, move the prop with sliders and save it for everyone.
- New points: parts shelf, old parts, paint zone, monitor. One point can have more functions (menu).
- Mandatory points: a workshop cannot be saved without them (set in the settings).
- Monitors and dyno screens show the latest run, a leaderboard and the numbers of the day.
- Two panels: `/mechanic_config` (settings) and `/mechanic_creator` (workshops with statistics).

### Changed
- Carried parts, the tablet and the spray can use base game props with hand placements tested in game: tyres are carried as a tyre, every other part in a parts box. Work animations without guessed tool props. Older rig lab values are reset.
- No GTA markers any more: the vehicle, the shelf, the old parts point and the editor points get 3D texts.
- New look for the player windows; parts counter with a basket, workbench with recipe cards.
- Smoother click animation: it always plays to the end and pressed buttons come back softly.
- Props moved to their own resource: bxnde-mechanic-creator-props (no brand text on any prop, 20 new props).
- Requires bxnde-bridge 0.29.0 or newer.

### Fixed
- "Too fast" errors: the server now checks real time, not CPU time.
- The mechanic stands exactly on the place, faces the part and cannot be turned while working (movement is locked and the character is frozen). Turn and distance of each work can be tuned in the rig lab.

### Files
- `CHANGELOG.md`, `README.md`, `SOUNDS.md` (new), `fxmanifest.lua`
- `client/modules/actions.lua`, `client/modules/device.lua` (new), `client/modules/dyno.lua`, `client/modules/editor.lua`
- `client/modules/install.lua` (new), `client/modules/nui.lua`, `client/modules/riglab.lua` (new), `client/modules/world.lua`
- `locales/en.json`, `locales/hu.json`
- `scripts/locales_src.py`
- `server/modules/admin.lua`, `server/modules/orders.lua`, `server/modules/service.lua`, `server/modules/settings.lua`, `server/modules/shops.lua`
- `shared/defaults.lua`, `shared/parts.lua` (new), `shared/rigs.lua` (new)
- `stream/*` (deleted, now in bxnde-mechanic-creator-props)
- `web/*`

## [0.1.0] - 2026-12-20
- First version: in game workshop creator with 17 kinds of points and 56 own props.
- Job, player owned (can be bought), public or closed workshops with grade rights.
- Tuning menu with live preview, work orders with commission, fixed or percentage pricing.
- Engine swaps with the hoist, extra parts, nitrous, anti-lag, drift chip, ECU tuning and a dyno.
- Wear and mileage of 10 parts, OBD diagnosis, service history, breakdowns.
- Stance, neon light controller, wheel loss, brake heat, moving car lifts.
- Tablet with orders, calls, engines, invoices, staff and finance.
- Crafting, parts counter, storages, garage, car wash, scrapyard, NPC customers, flatbed towing, radial menu.
- Languages: Hungarian, English.

### Files
- `CHANGELOG.md`, `README.md`, `fxmanifest.lua`
- `client/custom.lua`, `client/main.lua`, `client/modules/*.lua`
- `server/custom.lua`, `server/discord.lua`, `server/main.lua`, `server/permissions.lua`, `server/security.lua`, `server/modules/*.lua`
- `shared/defaults.lua`
- `locales/en.json`, `locales/hu.json`
- `stream/*`
- `types/mechanic-creator.lua`
- `web/*`

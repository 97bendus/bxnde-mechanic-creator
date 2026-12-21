<div align="center">

# bxnde-mechanic-creator

**Mechanic workshops built in game: tuning cart, real part installation, engine swaps, dyno, wear, lifts and a tablet.**

![version](https://img.shields.io/badge/version-0.3.0-3b82f6?style=for-the-badge) ![FiveM](https://img.shields.io/badge/FiveM-resource-f97316?style=for-the-badge) ![frameworks](https://img.shields.io/badge/frameworks-QBCore%20%2F%20Qbox%20%2F%20ESX-22c55e?style=for-the-badge) ![languages](https://img.shields.io/badge/languages-HU%20%2F%20EN-a855f7?style=for-the-badge) ![config](https://img.shields.io/badge/config-in%20game-0ea5e9?style=for-the-badge)

</div>

> [!NOTE]
> This repository is the public documentation of the resource. The resource itself is distributed through the Cfx.re asset escrow; its source code is not public.

A full mechanic workshop system for FiveM. Workshops, points, prices, engines and every feature are built in game on `/mechanic_config` and `/mechanic_creator`, with no config file. The script brings 95 own props (lifts, engine hoist, dyno, workbench, tool chests, engines...), so no extra map is needed.

## Features

- **Workshop creator**: place any number of workshops and their points in game, with a ghost preview of the prop:
  tuning bay, car lift, dyno + screen, ECU laptop, engine bench, storage, parts counter (with a clerk), workbench, garage,
  wardrobe, duty, office, car wash, scrapyard, NPC customer spot and free decoration props
- **Ownership**: job workshops (framework jobs and grades), player owned workshops that can be bought, public or closed
- **Grades with rights**: tablet, orders, install, service, engines, invoices, storage, garage, crafting, purchasing, finance, staff, settings
- **Tuning menu** on the right side with a live preview and camera: every body / interior mod, performance, wheels (all types),
  RGB + base paint + pearl, xenon, neon, tint, plate, livery, extras, repair and wash; a **cart** for many parts at once
  (grouped by category, subtotal, discount, estimated work time, confirm page)
- **Real installation**: the mechanic carries every part (old part off, to the old parts point, new part from the shelf, fit),
  wheel by wheel, with animations, tools, sounds and a cinematic camera; paint jobs with the spray gun in a paint zone
- **Task panel** on the right side that always says what to do now, with the steps, the items of the order, the keys and a
  tutorial for every step until the mechanic did it once; 3D texts show the vehicle, the shelf and the old parts point
- **Pricing**: fixed, percentage of the vehicle value (class or model value), or both; level multiplier, discount, price multiplier, tax
- **Work orders**: automatic (self service when there are not enough mechanics), always mechanic or always instant;
  the customer pays first, the workshop gets the money when the mechanic finishes; refund on cancel or expiry; commission
- **Engine swaps**: 6 engines by default (I4, V6, I6, V8, V12, electric), ordered on the tablet, delivered on a pallet,
  installed with the hoist in 4 steps; own power, torque, top speed and engine sound
- **Extra parts**: intake, exhaust, stage 1-3, turbos, tyres, big brakes, gearbox, AWD / RWD / FWD swap, weight reduction,
  nitrous (with purge), anti-lag, drift chip; all editable
- **ECU tuning** at the laptop: power, torque, rev limit, shift speed, drive bias; more power = faster wear
- **Dyno**: real power and torque curve from the vehicle handling, shown on the screen prop (DUI) and on the side panel
- **Wear and mileage**: 10 parts (oil, spark plugs, air filter, brakes, tyres, clutch, battery, coolant, suspension, gearbox),
  effects on driving, breakdowns, warnings, service history per vehicle
- **OBD diagnosis** for mechanics and with the OBD scanner item, part replacement with an item or from the workshop money
- **Stance** (ride height, track width, camber, wheel size) and **neon light controller** (static, pulse, rainbow, strobe, police, beat)
- **Driving**: wheel loss in hard crashes, brake heat, nitrous HUD on the right side
- **Car lifts** that move, synced for everyone
- **Tablet** in the hands with an animation, the camera turns to the player and the page opens on the right side: overview with charts, work orders, calls, engines, invoices, history, staff (hire / grade / fire), finance and ledger, workshop settings
- **Items**: tablet, repair kit, advanced repair kit, tyre kit, duct tape, sponge, nitrous bottle, OBD scanner, light controller, stance kit, spare wheel
- **Crafting**, **parts counter** (default goods or own list per workshop), **storages**, **work vehicle garage**, **car wash**, **scrapyard**
- **NPC customers** with damaged cars, **mechanic calls** (`/mechanic_call`), **invoices**, **flatbed towing**, **mechanic radial menu**
- **Rig lab** (`/mechanic_rig`): move every prop in the hands, try every work animation and sound, save it for everyone
- Discord logs with 12 categories, permissions per action, request security
- 6 layouts, accent colours and a custom logo
- Languages: Hungarian, English

## Requirements

- [oxmysql](https://github.com/overextended/oxmysql)
- bxnde-bridge 0.30.0 or newer (and bxnde-interface 0.7.0 for the 3D texts)
- bxnde-mechanic-creator-props (the props of the script)
- A framework: QBCore, Qbox, ESX or qs-core
- OneSync

## Installation

1. Put the folder in your resources, for example `resources/[bxnde]/bxnde-mechanic-creator`. Keep the folder name.
2. `server.cfg`, after the framework and the inventory:
   ```cfg
   ensure oxmysql
   # lets the bridge create the items and their images in your inventory (ox_inventory, qs-inventory or qb-inventory)
   add_filesystem_permission bxnde-bridge write ox_inventory
   ensure bxnde-bridge
   ensure bxnde-mechanic-creator-props
   ensure bxnde-mechanic-creator
   ```
3. Start the server. The script creates its 26 items (with images) in your inventory by itself and tells you in the console
   when the inventory needs a restart to load them. Turn it off on the Items page of `/mechanic_config` if you add items by hand
   (the images are in the `items` folder).
4. Open `/mechanic_config` → **Self check**: it lists what is still missing (items, props, workshop points, jobs, Discord webhooks)
   with a fix button where possible. Staff with config rights also get a notice when they join while something is wrong.
5. Open `/mechanic_creator` in game, make a workshop and place its points.

The tables are created by the script: `bxnde_mechanic_creator_settings`, `bxnde_mechanic_creator_shops`, `bxnde_mechanic_creator_vehicles`,
`bxnde_mechanic_creator_orders`, `bxnde_mechanic_creator_history`, `bxnde_mechanic_creator_ledger`.

## Commands

| Command | What it does |
|---|---|
| `/mechanic_config` | Settings, self check |
| `/mechanic_creator` | Workshops and their points |
| `/mechanic_rig` | Prop and animation lab |
| `/mechanic_tablet` | Mechanic tablet |
| `/mechanic_call` | Call a mechanic |
| `/fixvehicle` | Admin: repairs the vehicle you sit in and resets its wear |
| `bxnde-mechanic-creator:resetperms` | Server console: resets the permissions |

Every chat command can be renamed in the panel. The `bxnde-mechanic-creator.admin` ACE always allows everything.

## Server exports

```lua
local mc = exports['bxnde-mechanic-creator']
mc:GetSettings()                       -- copy of the settings
mc:OpenSettings(src)                   -- opens /mechanic_config (permission is checked)
mc:OpenTablet(src)                     -- opens the tablet
mc:GetShops()                          -- list of { id, label, mode, center }
mc:GetShop(id)                         -- full workshop data
mc:GetShopAt(src)                      -- id of the workshop the player stands in
mc:IsMechanic(src, id?)                -- works in this (or any) workshop
mc:GetRights(src, id)                  -- { tablet = true, ... }
mc:GetMechanicsOnDuty(id)              -- number of mechanics on duty
mc:GetBalance(id)                      -- workshop balance
mc:AddBalance(id, amount, reason?)     -- adds (or takes, negative) money; false if it would go below 0
mc:GetVehicleState(plate)              -- engine, upgrades, tune, stance, lights, nitrous, wear, mileage
mc:GetMileage(plate)                   -- km
mc:SetWear(plate, part, value)         -- 0-100
mc:SetEngine(plate, engineId|nil)      -- nil = stock engine
mc:AddUpgrade(plate, upgradeId)
mc:RemoveUpgrade(plate, group)
mc:GetHistory(plate, limit?)           -- service history
mc:AddHistory(plate, text, amount?)
mc:GetOrders(id)                       -- open work orders of a workshop
mc:GetVehicleValue(class, model?)      -- value used by the percentage pricing
```

## Client exports

```lua
local mc = exports['bxnde-mechanic-creator']
mc:GetVehicleState(vehicle)   -- state bag data of a vehicle
mc:GetShopHere()              -- workshop the player stands in, or nil
mc:Diagnose()                 -- opens the OBD view for the closest vehicle
mc:OpenRadial()               -- mechanic radial menu
mc:ToggleFlatbed()            -- load / unload the vehicle behind the flatbed
mc:IsOpen()                   -- a window of the script is open
mc:GetDynoCurve(vehicle)      -- { rpm, hp, nm, peakHp, peakNm, top }
```

## Events

Server (local, `AddEventHandler`):

| Event | Arguments |
|---|---|
| `bxnde-mechanic-creator:server:tuned` | src, shopId, plate, total |
| `bxnde-mechanic-creator:server:orderCreated` | orderId, shopId, plate, total |
| `bxnde-mechanic-creator:server:orderFinished` | orderId, shopId, mechanicSrc, total, commission |
| `bxnde-mechanic-creator:server:serviced` | src, shopId, plate, part |
| `bxnde-mechanic-creator:server:engineSwapped` | src, shopId, plate, engineId, oldEngineId |
| `bxnde-mechanic-creator:server:itemUsed` | src, kind, plate |
| `bxnde-mechanic-creator:server:scrapped` | src, shopId, plate, loot |
| `bxnde-mechanic-creator:server:called` | src, callId |
| `bxnde-mechanic-creator:server:shopBought` | src, shopId |
| `bxnde-mechanic-creator:server:settingsSaved` | |

Client: `bxnde-mechanic-creator:client:menuOpened` (view), `bxnde-mechanic-creator:client:menuClosed` (view).

## Custom hooks

`server/custom.lua` and `client/custom.lua` are not encrypted. `Custom.CanCheckout(src, shop, plate, lines, total)` can block a tuning payment (return `false, 'reason'`).

## Web development

```sh
cd web && npm install && npm run dev
# http://localhost:5173/?view=config | tablet | tuning | obd | ecu | stance | lights | craft | counter | hud | dyno
```

---

<div align="center"><sub><b>bxnde</b> · FiveM scripts · no config files, everything in game</sub></div>

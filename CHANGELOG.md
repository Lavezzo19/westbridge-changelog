# WestBridge Roleplay — Changelog

Official update history and release notes for **WestBridge Roleplay** (`open.mp`).

---

## [v1.21.1] — 2026-12-26
### Gas Station Auto-Linking, Crate Rebalancing, Weapons/Mechanic Fixes & Performance Audit

#### Economy, Trucking & Gas Stations
- **Auto-Link Gas Stations (`/autolinkpumps`):** Admins can now automatically cluster all nearby gas pumps (35m radius) into unified Gas Stations sharing a single **5,000L** tank and single Trucker delivery point.
- **Station-Wide `/unloadfuel`:** Expanded delivery check to **25m** from any linked dispenser in the target station so Roadtrain + Petrol Trailer (`584`) can unload comfortably without getting stuck.
- **`/commodities` Fuel Sync:** The `Fuel` row in `/commodities` now displays live **Fuel Depot Warehouse** stock (`max 10,000L`), and cleaned up the Fuel Depot 3D label.
- **Rebalanced Crate Supply Ratios:**
  - **Farmer:** `1,000g` = `10 Food Crates` → Trucker Unload = `+5 Food Stock`
  - **Fishing:** `250 lbs` = `10 Fish Crates` → Trucker Unload = `+5 Food Stock`
  - **Miner:** `10 Ores` = `10 Component Crates` → Trucker Unload = `+100 Component`
- **Component Capacity Increased:** Raised max `Component` inventory & `/buycomponent` limit from `250` to **`1,000`**.

#### Weapons, Mechanic & Quality-of-Life Fixes
- **Custom `/createammo` Input Dialog:** Selecting an ammo type (`Normal`, `Surplus`, `Hollow Point`) now opens an input dialog to craft any custom ammo amount (`1` to max weapon capacity) using live `/bmconfig` rates.
- **Full Ammo Type HUD Names:** Ammo HUD TextDraw now displays full names (`Normal`, `Surplus`, `Hollow Point`, `Armor Piercing`, `Rubber`) instead of abbreviations.
- **Direct Weapon Serial Card in `/items`:** Clicking any weapon in `/items` now directly opens the **Weapon Serial Card** with `Show` and `Close` buttons.
- **Mechanic `/service` & `/repairtires` Fix:** Blocked repeated tire repairs on undamaged vehicles (`tires == 0`) and required the engine to be off; `/service` now displays `No Damage` when tires are intact.
- **Baggage & Trucker Menu Fixes:** Fixed Baggage sidejob vehicles disappearing on completion/cancel and fixed the **Back** button inside Trucker Crate dialogs returning to `/gps` instead of `Trucker Crate`.
- **Performance & Safety Audit:** Implemented 30s dirty-flag SQL flush for Gas Pumps & Crate stocks, optimized Fishing minigame TextDraws (`PlayerTextDrawSetPos`, 130ms tick, 25s auto-timeout, death cleanup), switched startup `market_economy` table creation to async `mysql_tquery`, increased `Trucker_AutoRequestCheck` to 15s, and added full Petrol Trailer & Crate cleanup on disconnect/death/vehicle destruction.

---

## [v1.21.0] — 2026-12-26
### Gas Station Restock, Food Crate, Farmer/Fishing Rework & Arms Dealer Overhaul

#### New Interior
- **Las Venturas Police Station Interior:** Added new open.mp-safe custom police interior with updated `LAS VENTURAS POLICE STATION` signage.

#### Economy, Trucking & Gas Station Supply Chain
- **Separate Gas Station Stock & Linked Pumps (`/editpump linkid`):** Each Gas Station now maintains its own fuel tank (**max 5,000L**). Admins can link multiple dispensers at the same station via `/editpump [id] linkid [group_id]` so they share one tank and one Trucker delivery point.
- **Fuel Depot Warehouse & Trucker Gas Station Restock (Lv.5):**
  - **Oilman** (`/selloil`) now supplies `+250L` per batch into the **Fuel Depot Warehouse** (`247.85, 1371.51, 10.58`, max `10,000L`, manageable via `/setstock fueldepot`).
  - **Trucker Lv.5** (`Linerunner / Tanker / Roadtrain`) can accept **Gas Station Restock** missions in `/missions` for any station below `50%` stock (`< 2,500L`), automatically attach **Petrol Trailer (584)** via `/loadfuel` (`2,500L`), and deliver via `/unloadfuel` (salary configurable in `/economy` → `Gas Station Restock`).
- **4 New Non-Fuel Freight Hauling Routes:** Replaced legacy Oil/Gas Hauling routes with 4 pure freight routes (`Ocean Docks To Blueberry Depot`, `Easter Basin To Los Santos Port`, `Foster Valley To Montgomery Hub`, `LV Freight To Bayside Terminal`) using Box Freight Trailer `591`.
- **New Food Crate Supply Chain:** Farmer (`/sellplant`, `/unloadplant`, `/sellforage`) and Breeder now supply **Food Crate** pickup stock (`-408.39, -1426.39, 26.02`), which Truckers haul to `(2215.34, -2269.98, 13.55)` (`10 crates = +100 Food Stock`, configurable via `/economy` → `Trucker Crates (4 Types)` & `/setstock foodcrate`).
- **Production Global Stock:** `/createproduct` for all 3 categories (`Food & Beverage`, `Apparel & General`, `Hardware & Tech`) now pulls raw materials directly from global `/commodities` stock for balanced production.
- **Skill-Gated `/missions` & Streamlined `/gps`:** `/missions` now displays all Trucker tiers (Lv.1–5) with locked tiers highlighted in red, adds a **Trucker Crate** submenu (`Component`, `Materials`, `Food`, `Fish`), and simplifies `/gps` → `My Mission` for Truckers to `Trucker Missions (/missions)` and `Trucker Cargo Warehouse`.
- **Vending Machines in `/properties`:** Player-owned Vending Machines now appear in `/properties` (`/myproperties`, `/mp`) with stock and waypoint support.
- **Vehicle Insurance 2-Hour Wait + Paid Instant Claim:** Insurance wait time increased to **2 hours** (free claim when ready), with a new **Instant Claim** express option scaled by vehicle class (`$500`–`$1,500`, 100% routed to State Treasury).

#### Farmer, Fishing & Arms Dealer Overhaul
- **Farmer Rework:** Added **Potato** and **Basil** (`Potato Seeds` / `Basil Seeds` in `/buyseeds`, `/plant`, `/harvest`, `/sellplant`, `/storeplant`, `/dboard` plant board). Updated Lv.1–5 progression (`Lv.1 Cucumber $0.85 / 5`, `Lv.2 Pumpkin & Eggplant $0.95 / 7`, `Lv.3 Tomato & Mushroom $1.05 / 9`, `Lv.4 Potato & Marijuana $1.15 / 11`, `Lv.5 Basil & Coca $1.25 / 15`). Removed public Marijuana Field; illegal plants are now **Farmer-only inside Private Farms**.
- **Fishing Rework:** Fishing Rod durability set to **15 uses** (up to **5 rods** carried), added **20% junk/trash catch chance**, random early rod break on heavy bites (`4% / 8% / 12%`), and tighter/faster minigame bars on **Medium** and **High** fishing spots.
- **Arms Dealer Overhaul:**
  - Added **Arms Dealer Skills (Lv.1–5)** with live unlocks (`Lv.1 Colt + Normal Ammo`, `Lv.2 SLC`, `Lv.3 MP5 + Surplus`, `Lv.4 Shotgun`, `Lv.5 DE + Hollow Point`).
  - Added **`/createschematic`** desk (`329.57, 1119.95, 1083.89`) and red-tagged **`Schematic`** item required for weapon crafting.
  - Added **Hollow Point Ammo (`1.12x DMG`)** between Normal (`1.0x`) and Surplus (`1.25x`).
  - Upgraded **`/bmconfig`** so all Blackmarket crafting (`/creategun`, `/createammo`, `/createschematic`, `/buyvest`) supports `Materials + Component + Cash` (plus `Schematic` for guns).
- **Weapons Integrated into `/items`:** Retired standalone `/weapons`; player weapons now appear directly inside `/items` in red (e.g., `Desert Eagle 500ammo [Surp]`) with a full **Weapon Information** & **Show Serial** dialog.
- **Admin & Stability Improvements:** Added ammo type selection submenu to `/givewep`, restricted `/setjob1` & `/setjob2` to active jobs only, and fixed the dynamic object editor auto-cancel bug (streamer eviction protection, priority boost, AFK skip, and reduced `EDIT_RESPONSE_UPDATE` disk I/O).

---

## [v1.20.1] — 2026-12-26
### Interactive Job Skills Preview, Live Skill Bonuses, All-Beach Fishing & Trashmaster 10-Bin Rework

#### Job Skills Preview & Real Gameplay Bonuses
- **Interactive `/skills` Preview Dialog:** Clicking any job skill in `/skills` now opens a color-coded **Lv.1–5 WestBridge Progression** preview (`Job Skill > <Job>`) along with your current level and EXP progress.
- **Fishing Skill Bonuses (Live):** Fish weight now scales dynamically with your Fishing level (`Lv.2` +10%, `Lv.3` +20% + Boat Fish Net `/buyfishnet` & `/fishnet`, `Lv.4` +30%, `Lv.5 MAX` +45%).
- **Lumberjack Skill Bonuses (Live):** Chainsaw cutting speed scales per level (`Lv.1` 25s → `Lv.2` 20s → `Lv.3` 17s → `Lv.4` 15s → `Lv.5 MAX` 11s) and automatically awards `+2 EXP` per tree cut.
- **100% Synced Previews:** Mechanic, Trucker, Farmer, Breeder, Production, and Builder previews accurately reflect all live server unlocks and bonuses.

#### Fishing & Trashmaster Improvements
- **All-Beach Fishing:** Players can now `/fish` from any beach, pier, marina, bay, or coastline across San Andreas (`3.0 – 8.0 lbs` base catch). Deep-water boat fishing spots remain significantly more rewarding (`10.0 – 40.0 lbs`).
- **Trashmaster 10-Bin Shift:** Trashmaster now counts **10 garbage bins** per shift (`1 bin = +1/10`, regardless of inner garbage capacity), empties bins back to `0/100 garbage`, prevents collecting the same empty bin twice in a row, and adjusts the default payout to `$8.00 / bin` in `/economy`.

---

## [v1.20.0] — 2026-12-26
### Miner & Breeder Rework, Dynamic Self-Treatment, Garbage Disposal & Storage Overhaul

#### Jobs, Sidejobs & Economy Rework
- **Miner Sidejob Overhaul:**
  - Ore node respawn cooldown increased to **1 hour** per node.
  - Removed the 10-ore per session cap (players can mine freely while energy > 20 and ore nodes are available).
  - New **Gacha Ore Type × Gacha Quality** payout formula (`price = quality × base_price`) powered dynamically by `/economy` (Coal, Iron, Copper, Gold, Diamond × Poor to Flawless).
  - Miner now supplies **Hunter Quarry Component Crate Stock** (`+150` / `+200` stock, max `10,000`) for Truckers to haul to the Component Warehouse (`/buycomponent`).
- **Breeder Job Rework:**
  - Tiered salaries and cooldowns per skill level, fully integrated with `/economy` and `/setcooldown`:
    - **Lv.1 (Clean The Cowshed):** `$50.00` (8m delay)
    - **Lv.2 (Feed The Cows):** `$82.00` (10m delay)
    - **Lv.3 (Milk The Cows):** `$117.00` (12m delay)
    - **Lv.4 (Combo Job — All Tasks):** Combined Lv.1–3 task payouts + Combo Bonus (`$51.00`, total `$300.00`) with a longer cooldown (20m).
- **Garbage Disposal & Trashmaster Integration:**
  - Players can now dispose of inventory items into garbage bins (`/creategarbage`) via **`/trashitem`** (aliases: `/dispose`, `/buangsampah`) with live 3D label capacity (`XX/100 garbage`).
  - **Trashmaster Sidejob** now prioritizes routing checkpoints to filled bins first; collecting trash (`/takebag`) resets the bin back to `0/100 garbage`.
- **Admin & Economy Cleanup:**
  - Removed `/setcommodity` (fully replaced by `/setstock`, now supporting `compcrate`).
  - Updated `/economy` and `/setcooldown` menus to reflect all active jobs and sidejobs in clean English.

#### Medical & Self-Treatment Update
- **On-Duty EMS Detection:** `/treatment` now checks only for **On-Duty** Medic/Fire personnel instead of all online faction members.
- **Dynamic Itemized Medical Billing:** Removed the fixed price from `/treatment` 3D labels and introduced dynamic itemized billing based on actual injuries (embedded bullets, light/severe bleeding, broken bones, bruises/minor wounds, illnesses, injured stabilization, and missing HP) with a confirmation bill dialog before payment.

#### Storage & Trunk Overhaul
- **Vehicle Trunk & Boat Storage Rework:**
  - **Small Cars & Boats:** `3` slots (max `1,000` items/slot) | Boat Fish Storage: `3` slots.
  - **Small Trucks / Pickups / Vans:** `5` slots (max `1,000` items/slot).
  - **Large Trucks:** `7` slots (max `1,000` items/slot).
  - **`/trunk`** (and `/v storage`) now automatically opens the physical trunk and opens the vehicle storage menu in one command.
- **Property Storage Caps:**
  - **House & Flat Storage:** Capped at `1,000` items per slot.
  - **Tenant Storage:** `2` slots (max `500` items/slot) and **automatically wiped/reset** when tenancy expires or is removed.

#### Bug Fixes & QoL
- Fixed **`/gps` → Jobs** (removed invalid `None` entries, duplicate `Production` rows, and colliding IDs).
- Fixed **Package Sorter** and **Breeder** cooldown formatting (`min:sec`) and prevented free bonus payouts when cancelling `/sorting` with 0 packages delivered.
- Added **`/lic`** (`/licenses`) and **`/showlic`** (`/showlicenses`) command aliases.
- Updated **`/help` → Keyboard Shortcut** with all keybinds (`N` Inventory, `Y`, `ALT`, `2`/`MMB`, `LMB+C`, `H`, `C`, `SPACE`, etc.).

---

## [v1.19.0] — 2026-12-26
### Industrial Supply Chain, 100% Treasury-Backed Economy & Stability Update

#### Industrial Supply Chain & Production
- **New Job: Production** — Manufacture goods at the Ocean Docks Production Factory (`/createproduct` -> `/sellproduct`) with **Production Skill Lv.1–5** (`$70 / $100 / $130 / $160 / $190` per batch) supplying 3 Product Warehouses right beside the factory:
  - **Food & Beverage Warehouse** -> Supplies Market, Fast Food, Bar, & Vending Machines.
  - **Apparel & General Warehouse** -> Supplies Clothes, Furniture, & GYM.
  - **Hardware & Tech Warehouse** -> Supplies Weapons, Electronics, & Equipment.
- **3 Raw Material Crate Chains (Trucker Lv.1, `+10/crate`, `+100` full 10-crate truck):**
  - **Component Crate:** Hunter Quarry -> Component Unload -> `COMMODITY_COMPONENT` (`/buycomponent`).
  - **Materials Crate:** Lumberjack (`/unloadtree`) -> Wood Crate Pickup -> Materials Unload -> `COMMODITY_MATERIALS` (`/buymaterials`).
  - **Fish Crate:** Fishing (`/sellfish`) -> Fish Crate Pickup -> Fish Unload -> `COMMODITY_FOOD`.
- **Trucker Skill Tier Rework (`/skills`):**
  - **Lv.1:** Component, Materials, & Fish Crates (`Benson`, `Yankee`)
  - **Lv.2:** Business Restock & Vending Restock (`Benson`, `Yankee`)
  - **Lv.3:** Workshop Supply (`Benson`, `Yankee`)
  - **Lv.4:** Container (`DFT-30`)
  - **Lv.5:** Hauling (`Roadtrain`, `Tanker`, `Linerunner`)
- **Unified Market Overview (`/commodities`)** — Displays all 4 raw commodities (`Component`, `Materials`, `Food Stock`, `Fuel`) and 3 `[PRODUCT]` warehouses in one menu (Max capacity: **10,000** each). Removed legacy `/getwood` & `/deliverywood`.

#### New Sidejobs & Vending Restock
- **New Sidejob: Oilman** — Extract, refine, and deliver fuel (`/getoil` -> `/refineoil` -> `/selloil`) directly into global `Fuel` stock (no job slot required).
- **New Sidejob: Airport Baggage Handler** — Operate Baggage vehicles (`485`) with Trailers (`606`/`607`) across LS International Airport (`/startbg`, `/cancelbg`).
- **New Sidejob: Mower** — Mow Glen Park using Mowers (`572`) without using a job slot (`/cancelmower`).
- **Vending Machine Restock Orders** — Vending owners can request Trucker deliveries via `/vm` (`Request Trucker Restock`), connected directly to `/missions` -> `Vending Restock`.

#### 100% Treasury-Backed Economy & Balance
- **Zero Money Printing** — All job and sidejob wages across the server are backed by the **State Treasury (`g_TaxVault`)**, while Business, Vending, and Workshop deliveries are paid from their respective owner vaults.
- **State Revenue Overhaul** — Paycheck taxes, parking fees, business sales tax (15%), driving tests, vehicle insurance, bank account fees, unowned property purchases, `/buycomponent`, `/buymaterials`, and factory/oil/crate fees flow directly into the State Treasury.
- **Dynamic Warehouses (`/buycomponent` & `/buymaterials`)** — Both display live stock and real-time dynamic pricing synced with `/commodities`.
- **Admin Economy Controls** — Integrated new jobs, sidejobs, wages, cooldowns, and treasury management into `/createjob`, `/economy`, `/setcooldown`, `/setskills`, `/cekkas`, and `/addkas`.

#### Bug Fixes & Performance (PC & Android)
- **Fixed World Render / Split-Sky Bug** — Reworked all vehicle respawn & destroy flows across jobs, sidejobs, garages, and admin commands (`/respawncar`, `/rac`, etc.) so players on PC & Android are safely ejected with `Streamer_UpdateEx` before vehicle respawn.
- **Server CPU & I/O Optimization** — Throttled treasury disk writes (dirty-flag flush), zero blocking runtime queries, native gamemode progress bars, and complete timer/trailer cleanup on death & disconnect.

---

## [v1.18.2] — 2026-12-24
- Separated Family System from legacy Faction & Locker (`/createfamily`, `/editfamily`, Unofficial/Official).
- Dynamic Family Safe (`/createfamilysafe`, `/familysafe`, `Y` key), reworked `/fmenu`, `/famonline`, `/famlist`.
- VIP automatic Discord Booster (1x/2x: 2x faster paycheck, +10%/+25% salary bonus) & custom Global OOC tag (`/settag`).
- West Coin Store (`/westcoin`), Anti-Property Purge (+7/+14/+30 days), Vehicle Upgrade Lv.1-3, & AFK 10-minute auto-detection.


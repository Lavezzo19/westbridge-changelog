# WestBridge Roleplay — Changelog

Official update history and release notes for **WestBridge Roleplay** (`open.mp`).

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

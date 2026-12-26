# WestBridge Roleplay — Changelog

Official update history and release notes for **WestBridge Roleplay** (`open.mp`).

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

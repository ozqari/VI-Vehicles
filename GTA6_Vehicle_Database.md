# Grand Theft Auto VI — Vehicle Database & Field Reference

**Research snapshot:** 28 November 2026  
**Scope:** GTA VI / Leonida story-mode vehicle information publicly indexed by fan databases. This is not an official Rockstar data export.

> **Data-integrity note:** The public databases do not agree on one total because they count base vehicles, custom “Standout” variants, police/service variants, leak-only entries and data-file models differently. The richest currently accessible general catalog found for this file is GTA Town's **560-vehicle** catalog. GTADB indexes 597 entries, GTABase 599, while GTA Scoop reports an in-game Progress Database count of 557 (277 base models + 280 Standout vehicles). Do not add those totals together.
>
> The file includes a sourced, location-oriented table of the 33 vehicles currently itemized by the vehicle/trunk reference below, a verified-stat sample, field definitions, and links to the full 560/597/599-entry catalogs and downloadable CSV/JSON. It does **not** invent unreported buy prices, sale values, tracker states or per-car trunk-slot counts. The complete 560-row dataset is available from the linked JSON/CSV endpoint because the raw download cannot be reproduced as an embedded table here.

## 1. Full catalogs and downloadable datasets

| Database | Current indexed count | What it is useful for | Link |
|---|---:|---|---|
| GTA Town | 560 | Vehicle list, in-game performance bars, maker/class, free-spawn/acquisition labels, individual vehicle pages | [Vehicle catalog](https://gtatown.com/garage/vehicles) |
| GTA Town CSV | 560 | Downloadable vehicle dataset | [vehicles.csv](https://gtatown.com/creators/data/vehicles.csv) |
| GTA Town JSON | 560 | Downloadable structured dataset/API | [vehicles.json](https://gtatown.com/creators/data/vehicles.json) |
| GTADB | 597 | Manufacturer, class, real-world inspiration, seats, mass, drivetrain, speed/acceleration ratings, registration fee and stolen resale value where known | [All GTADB vehicles](https://gtadb.gg/vehicles/) |
| GTABase | 599 | Large vehicle and Standout-variant catalog, vehicle classes, real-life counterparts, speed/road/off-road scores | [GTABase vehicle database](https://www.gtabase.com/gta-6/vehicles/) |
| GTA Scoop | 368 named entries | In-game names, manufacturer, class, real-world inspiration, returning/new and confirmed/leak status; also documents the 557 Progress Database count | [GTA Scoop vehicle list](https://gtascoop.com/wiki/vehicles/) |
| GTA6AllCars | 361 | Vehicle name, maker, class, reported appearance/location, confirmation/leak labels; currently leaves purchase price and top speed unknown | [GTA VI vehicle index](https://www.gta6allcars.com/gta6) |
| GTA 6 Heist Guide | 33 vehicle entries | Location-oriented examples and a limited trunk/cargo-capacity summary | [33-vehicle location & storage reference](https://www.gta6heistguide.com/vehicles) |

**Dataset licence:** GTA Town says its CSV/JSON datasets are published under CC BY 4.0; credit GTA Town when reusing the downloadable dataset. Other databases have their own terms. GTABase explicitly restricts copying/scraping or republishing all or a substantial part of its database; link to it rather than republishing its full table.

## 2. Vehicle table — location, WAiNK fields, price and storage

The location names below are the regions/areas stated by the linked location reference. They are **not always exact street addresses or guaranteed spawn coordinates**. Some names are descriptive labels rather than a confirmed manufacturer/model. See the evidence notes column.

Legend:
- `Not published` = no reliable per-vehicle figure was found in the cited public references.
- `Not applicable` = the field does not sensibly apply to that vehicle type.
- `Reported` = community guide/database claim; not presented as an independently measured exact value.
- WAiNK is the in-game vehicle scanner; its values can be specific to the exact vehicle being scanned.

| Vehicle | Maker | Class / type | Reported area or appearance | WAiNK tracker / security | Sell value | Buy price | Register cost | Storage / trunk | Performance stats | Evidence / notes |
|---|---|---|---|---|---:|---:|---:|---|---|---|
| Grotti Cheetah Classic | Grotti | Sports | Vice City; Vice Beach | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | Listed outside Pegassi Residences South Tower in the cited reference |
| Vapid Ganado (434ci) | Vapid | Muscle | Leonida Keys; Port Gellhorn | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | Described in the reference as Jason's coupe-utility pickup |
| Vapid Stanier Classic | Vapid | Muscle | Vice City; Vice Beach | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | 1950s-style two-tone vehicle; location is an appearance area |
| Albany Buccaneer Custom (Donk) | Albany | Muscle | Vice City; Port Gellhorn | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | Custom/Donk appearance listed at Rideout Customs |
| Sirius Classic Muscle Coupe | Unverified | Muscle | Port Gellhorn; Ambrosia | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | Manufacturer and model identification are not fully verified |
| Johansen GT Classic (#36 Race Spec) | Johansen | Sports | Port Gellhorn; Vice City | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | Race-spec appearance; model naming from the reference |
| Vapid Riata | Vapid | SUVs & Pickups | Mount Kalaga National Park; Grassrivers; Ambrosia | Not published | Not published | Not published | Not published | Pickup/hauler cargo space; category-level capacity only (see storage notes) | Not published in this location table | Off-road pickup appearance in the cited guide |
| Canis Lifted 4x4 Pickup | Canis | SUVs & Pickups | Grassrivers; Mount Kalaga National Park; Ambrosia | Not published | Not published | Not published | Not published | Pickup/hauler cargo space; exact per-model slots not published | Not published in this location table | Descriptive name; exact in-game model name may differ |
| Vapid #6 Off-Road Mud Coupe | Vapid | SUVs & Pickups (guide grouping) | Grassrivers; Port Gellhorn | Not published | Not published | Not published | Not published | Physical cargo space; exact slots not published | Not published in this location table | Descriptive mud-build entry |
| Declasse Yosemite 1500 | Declasse | SUVs & Pickups | Port Gellhorn; Ambrosia; Mount Kalaga National Park | Not published | Not published | Not published | Not published | Pickup bed / hauler storage; exact slots not published | Not published in this location table | Listed as a utility hauler in the reference |
| Dinka Enduro | Dinka | Motorcycle | Leonida Keys; Mount Kalaga National Park | Not published | Not published | Not published | Not published | No car trunk; saddlebags or none depending on bike | Not published in this location table | Off-road motorcycle |
| Shitzu Squalo | Shitzu | Boat | Vice City; Leonida Keys | Not published | Not published | Not published | Not published | Open-deck / marine stowage; slot count unconfirmed | Not published in this location table | Speedboat appearance |
| Crest Kayak | Crest | Boat / kayak | Leonida Keys; Grassrivers | Not published | Not published | Not published | Not published | Bow dry-hatch compartment; exact capacity not stated | Not published in this location table | The reference labels the dry hatch as confirmed |
| Grassrivers Swamp Airboat | Unverified | Boat / airboat | Grassrivers | Not published | Not published | Not published | Not published | Open deck / marine stowage; slot count unconfirmed | Not published in this location table | Manufacturer not verified in the cited entry |
| Buckingham Private Jet (Shamal / Nimbus class) | Buckingham | Aircraft | Vice City; Leonida Keys | Not published | Not published | Not published | Not published | Cabin stowage; exact capacity not confirmed | Not published in this location table | Class-level identification; exact model name needs in-game check |
| Weazel News Helicopter (Maverick) | Buckingham | Aircraft / helicopter | Mount Kalaga National Park; Vice City | Not published | Not published | Not published | Not published | Cabin stowage; exact capacity not confirmed | Not published in this location table | Broadcast helicopter appearance |
| Declasse Tulip | Declasse | Muscle | Vice City; Port Gellhorn; Leonida Keys | Not published | Not published | Not published | Not published | Physical trunk storage; exact slot count not confirmed | Not published in this location table | Reference says it appears with physical trunk/gear storage |
| Bravado Gauntlet Hellfire | Bravado | Muscle | Vice City; Port Gellhorn | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | Returning muscle car |
| Vapid Dominator | Vapid | Muscle | Vice City; Port Gellhorn; Ambrosia | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | Reported around Vice Beach and highway intersections |
| Bravado Banshee | Bravado | Sports | Vice City; Vice Beach | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | Returning sports coupe |
| Pfister Comet | Pfister | Sports | Vice City; Vice Beach | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | Returning sports car |
| Invetero Coquette D10 | Invetero | Sports | Vice City; Vice Beach | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | Mid-engine sports car |
| Grotti Furia | Grotti | Super | Vice City; Vice Beach | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | Reported around hotels and beachfront clubs |
| Pegassi Zorrusso | Pegassi | Super | Vice City; Vice Beach | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | Coastal-avenue appearance |
| Pegassi Tempesta | Pegassi | Super | Vice City | Not published | Not published | Not published | Not published | Physical vehicle storage; exact slots not published | Not published in this location table | Returning supercar |
| Vapid Caracara 4x4 | Vapid | SUVs & Pickups | Grassrivers; Ambrosia; Mount Kalaga National Park | Not published | Not published | Not published | Not published | Pickup/hauler storage; exact slots not published | Not published in this location table | Off-road pickup |
| Albany Cavalcade XL | Albany | SUVs & Pickups | Vice City; Port Gellhorn | Not published | Not published | Not published | Not published | SUV rear-trunk storage; exact slots not published | Not published in this location table | Full-size luxury SUV |
| VCPD Cruiser / Pursuit Interceptor | Bravado / Vapid | Police / Sports grouping | Vice City; Port Gellhorn; Leonida Keys | Not published | Not published | Not published | Not published | Not published | Not published in this location table | Police vehicle names/makers grouped together by the source |
| Western Final Chapter Cruiser | Western Motorcycle Company | Motorcycle | Ambrosia; Port Gellhorn | Not published | Not published | Not published | Not published | No car trunk; saddlebags or none depending on bike | Not published in this location table | Custom biker-club cruiser |
| Sportbike (Bati / Double-T class) | Principe / Pegassi / Dinka | Motorcycle | Vice City; Vice Beach | Not published | Not published | Not published | Not published | No car trunk; saddlebags or none depending on bike | Not published in this location table | Generic grouping; screenshot note identifies a Principe Alvino VI fairing badge |
| Speedophile Seashark | Speedophile | Personal watercraft | Vice Beach; Leonida Keys | Not published | Not published | Not published | Not published | Marine stowage; slot count unconfirmed | Not published in this location table | Personal watercraft |
| Mammoth Dodo Seaplane | Mammoth | Aircraft / seaplane | Leonida Keys; Lake Leonida | Not published | Not published | Not published | Not published | Cabin stowage; exact capacity not confirmed | Not published in this location table | Amphibious seaplane |
| VCPD Air Support Helicopter | Buckingham | Aircraft / helicopter | Vice City; Grassrivers; Port Gellhorn | Not published | Not published | Not published | Not published | Cabin stowage; exact capacity not confirmed | Not published in this location table | Police air-support helicopter |

**Source for the 33 rows and cargo summary:** [GTA 6 Heist Guide — Vehicles database](https://www.gta6heistguide.com/vehicles). The site states that it indexes 33 vehicles and distinguishes confirmed, reported and not-yet-confirmed cargo information. Its location labels should be treated as area-level sightings, not precise spawn pins.

## 3. WAiNK scanner — what each field means

WAiNK (the in-game vehicle-scanning phone app) is reported to show the following information. The scanner reports values for the **individual vehicle being scanned**; a generic database entry does not automatically establish that every example of the same model has identical security or condition.

| WAiNK section | Field | Meaning | Stored in this file? |
|---|---|---|---|
| Protection & Price | Access | Locked/unlocked access state | Not published per vehicle |
| Protection & Price | Security / Alarm | Whether the vehicle has an alarm or other security | Not published per vehicle |
| Protection & Price | Tracker | Whether a tracker is fitted; exact operational meaning is not fully documented | Not published per vehicle |
| Protection & Price | Sell Value | Amount shown by the scanner for selling the vehicle | Not published per vehicle, except database-specific resale values where cited |
| Protection & Price | Cost to Register | Amount required to register the vehicle as a personal vehicle | Known for a small number of GTADB entries only |
| Protection & Price | Specialist | Specialism/category shown by the scanner | Not published per vehicle |
| Further Details | Vehicle Type | Vehicle category/type | Available for many entries in catalogs |
| Further Details | Era | Vehicle-era classification | Available for selected GTADB entries |
| Further Details | Seats | Number of seats | Available for many GTADB entries |
| Further Details | Storage | Storage/cargo detail | Exact per-vehicle capacity mostly not published |
| Further Details | Body Condition | Current condition of the scanned vehicle | Not published per vehicle |
| Vehicle Stats | Speed | In-game speed bar, 0–10 | Available for many vehicles in GTA Town/GTADB |
| Vehicle Stats | Acceleration | In-game acceleration bar, 0–10 | Available for many vehicles in GTA Town/GTADB |
| Vehicle Stats | Asphalt Handling | Road-handling bar | Available for selected vehicles |
| Vehicle Stats | Off-Road Handling | Off-road-handling bar | Available for selected vehicles |
| Vehicle Stats | Strength | Strength/durability bar | Available for selected vehicles |

WAiNK controls and pages: [GTA6.house — How to check vehicle stats with WAiNK](https://gta6.house/guides/gta-6-check-vehicle-stats-waink-app). The guide reports that the performance page becomes available after entering the vehicle and starting its engine. The exact practical meaning of tracker and specialist labels remains incompletely documented.

## 4. Published performance data — useful verified examples

### 4.1 GTADB's fastest vehicles by in-game speed rating

These are the database's 0–10 **speed ratings**, not measured mph/km/h top speeds. GTADB says its top-ten list is drawn from the 451 of 597 entries that have a speed rating.

| Rank | Vehicle | Class | Speed / 10 | Acceleration / 10 |
|---:|---|---|---:|---:|
| 1 | Truffade Andrew Node's Thrax | Super | 9.2 | 8.9 |
| 2 | Progen Black Widow Emerus | Super | 8.9 | 8.6 |
| 3 | Progen Honeycomb Emerus | Super | 8.9 | 8.6 |
| 4 | Progen Seaspray Emerus | Super | 8.9 | 8.6 |
| 5 | Grotti Status RSX | Super | 8.7 | 8.7 |
| 6 | Truffade Thrax | Super | 8.7 | 8.6 |
| 7 | Grotti Dolce Vita RSX | Super | 8.6 | 8.7 |
| 8 | Pegassi Dante's Vitello | Super | 8.6 | 8.9 |
| 9 | Progen Royal Ruby Emerus | Super | 8.6 | 8.4 |
| 10 | Pfister Class Act Comet | Sports | 8.5 | 8.4 |

Source: [GTADB — all vehicles and fastest-by-rating table](https://gtadb.gg/vehicles/).

### 4.2 Detailed example: Truffade Andrew Node's Thrax

| Field | Published value |
|---|---|
| Manufacturer / class | Truffade / Super |
| Variant | Standout — Ultra-Luxe |
| Real-world inspiration | Bugatti Divo; Italdesign Zerouno |
| Seats | 2 |
| Weight | 1,960 kg |
| Drivetrain / gears | AWD / 7 |
| Speed | 9.2 / 10 |
| Acceleration | 8.9 / 10 |
| Asphalt handling | 7.5 / 10 |
| Off-road handling | 3.8 / 10 |
| Strength | 3.0 / 10 |
| Road score / off-road score | 847 / 292 |
| Registration fee | **$70,000** |
| Security | Advanced (Key Cloner) |
| Location / acquisition | Andrew Nodes' luxury home, Starfish Island; reported as a free one-off spawn |
| Sell value | Not published in the cited page |
| Buy price | Not published; the cited source describes this variant as a free spawn |
| Trunk/storage | Not published |
| Tracker state | Not confirmed by the cited GTADB entry |

Sources: [GTADB — Andrew Node's Thrax](https://gtadb.gg/vehicles/truffade-andrew-node-s-thrax/) · [GTA Town — Andrew Node's Thrax location and stats](https://gtatown.com/garage/vehicles/andrew-nodes-thrax).

### 4.3 Another example: Obey 8F Drafter

| Field | Published value |
|---|---|
| Manufacturer / class | Obey / Coupes |
| Speed | 5.3 / 10 |
| Road score / off-road score | 576 / 370 |
| Seats | 2 |
| Acceleration, handling, strength | Not verified in the cited entry |
| Fixed spawn location | Not confirmed by the cited entry |
| Buy / sell / registration prices | Not published in the cited entry |
| Storage / tracker | Not published in the cited entry |

Source: [GTA Scoop — 8F Drafter](https://gtascoop.com/wiki/vehicles/8f-drafter/).

## 5. Storage / trunk capacity — what is and is not known

| Vehicle group | What the cited storage guide reports | Confidence / limit |
|---|---|---|
| SUVs and pickups | Personal haulers are reported to offer **4+ weapon/gear slots**; pickup-bed or SUV rear-trunk storage | Category-level report only; do not assign the same exact slot count to every SUV/pickup |
| Muscle, sports and supercars | Physical trunk stowage is reported | Exact per-model slot counts are not independently confirmed |
| Kayak | Bow dry-hatch compartment | Listed as confirmed by the cited guide; exact volume/slot count not supplied |
| Other boats / airboats | Open deck or marine stowage | Slot count unconfirmed |
| Motorcycles | No car trunk; some may have saddlebags | Depends on the motorcycle; no per-bike capacity table published |
| Aircraft | Cabin stowage | Exact per-aircraft capacity not confirmed |

Source: [GTA 6 Heist Guide — vehicle trunk & cargo storage](https://www.gta6heistguide.com/vehicles).

## 6. Important distinctions for price and security data

- **Buy price** is a dealership/store purchase price. Do not substitute a GTA V/GTA Online price, a real-world price or a registration fee.
- **Sell value** is the value shown by WAiNK for selling that scanned vehicle. It may differ from any “stolen resale value” field in a third-party database.
- **Registration cost** is the fee to register a found/stolen vehicle as a personal vehicle. It is not the vehicle's purchase price.
- **Tracker** and **alarm/security** are separate scanner fields. A car may have a tracker, an alarm, both or neither; do not infer the tracker from the vehicle's performance, price or security rating.
- **Storage** is not equivalent to the vehicle's passenger-seat count or vehicle class. Exact trunk/gear slot counts need per-vehicle evidence.
- **Performance** values are in-game bars/ratings, not necessarily real-world or instrumented top speeds. GTADB specifically says it does not convert the game's 0–10 speed rating into mph.
- A location such as “Vice City” or “Port Gellhorn” is a broad area. Use the individual source page/map pin for a precise spawn, and distinguish “seen in footage” from “reliably respawns here.”

## 7. Count differences and inclusion rules

| Source | Count stated by source | Explanation given by source |
|---|---:|---|
| GTA Town | 560 | Its current catalog and downloadable creator dataset |
| GTADB | 597 | Includes many individual vehicle variants and entries across 20 classes |
| GTABase | 599 | Includes 281 Standout vehicles in 25 sets |
| GTA Scoop / in-game Progress Database | 557 | 277 base models + 280 Standout vehicles; GTA Scoop's named/spec table itself lists 368 entries |
| GTA6AllCars | 361 | Its confirmed-information catalog; excludes unconfirmed prices and top-speed estimates |

These totals are snapshots and use different inclusion rules. They should not be interpreted as evidence that one database contains exactly the number of vehicles in the game.

## 8. Research sources

1. [GTA Town — full 560-vehicle catalog](https://gtatown.com/garage/vehicles)
2. [GTA Town — downloadable CSV](https://gtatown.com/creators/data/vehicles.csv)
3. [GTA Town — downloadable JSON](https://gtatown.com/creators/data/vehicles.json)
4. [GTADB — 597-vehicle database](https://gtadb.gg/vehicles/)
5. [GTADB — Andrew Node's Thrax detail page](https://gtadb.gg/vehicles/truffade-andrew-node-s-thrax/)
6. [GTABase — 599-vehicle database](https://www.gtabase.com/gta-6/vehicles/)
7. [GTA Scoop — named vehicles and Progress Database count](https://gtascoop.com/wiki/vehicles/)
8. [GTA6AllCars — location-oriented vehicle index](https://www.gta6allcars.com/gta6)
9. [GTA 6 Heist Guide — 33 entries and storage overview](https://www.gta6heistguide.com/vehicles)
10. [GTA6.house — WAiNK scanner fields](https://gta6.house/guides/gta-6-check-vehicle-stats-waink-app)
11. [GTA6Atlas — WAiNK evidence record](https://gta6atlas.world/en/database/waink)

---

**Update recommendation:** Re-check the live CSV/JSON and the individual WAiNK screenshots after major game updates. Fill a numeric cell only when a source identifies the exact vehicle variant and shows the relevant in-game value. Keep `unknown` distinct from `0` and from `not applicable`.

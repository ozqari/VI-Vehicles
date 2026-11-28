# Grand Theft Auto VI — Vehicle Database & Field Reference

**Research snapshot:** 28 November 2026  
**Scope:** GTA VI / Leonida story-mode vehicle information publicly indexed by fan databases. This is not an official Rockstar data export.

**Expanded research update:** 28 November 2026. This revision adds a price register for 82 vehicles, a cross-referenced 170-vehicle table source, a 240-model index, additional acquisition locations, more scanner readings, tracker distribution notes, and vehicle-specific storage-slot examples. The 82-row price register is the largest consolidated per-vehicle price list found in this research pass.

> **Data-integrity note:** The public databases do not agree on one total because they count base vehicles, custom “Standout” variants, police/service variants, leak-only entries and data-file models differently. The richest currently accessible general catalog found for this file is GTA Town's **560-vehicle** catalog. GTADB indexes 597 entries, GTABase 599, while GTA Scoop reports an in-game Progress Database count of 557 (277 base models + 280 Standout vehicles). Do not add those totals together.
>
> The file retains the original 33-entry location/trunk reference and now adds a separate 82-vehicle registration/sell-price register, detailed WAiNK scan examples, verified storage-slot samples, additional named spawn locations, and links to larger 170-, 240-, 277-, 560-, 597- and 599-entry catalogs. The public sources still do **not** provide reliable dealer buy prices or exact trunk capacity for every vehicle. The expanded 82-row price table includes an explicit `Buy price` field; it remains unreported in those rows. Missing data is intentionally left blank/unknown.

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
| GTA Addict | 240 of 277 base models | Searchable model list, WAiNK Speed, reported sale/register figures, tracker state, location notes, source-count confidence | [240-model index](https://gtaaddict.com/gta-6/vehicles/) |
| Evergamer / IGN cross-check | 170 vehicles named by 2 sources; 77 additional one-source names | 5 WAiNK ratings, tracker, sell/register for subsets, edition/story unlocks and location notes | [170-vehicle table and research notes](https://gta6.evergamer.com/vehicles) |
| GTAFinder | 82 price records | Registration fees and WAiNK sell estimates, with condition ranges and separate buyer offers | [82-vehicle price register](https://www.gtafinder.com/gta-6/guides/car-prices) |
| Vice City Tracker | 280 listed entries; 236 confirmed by 2+ sources | Class, make, registration and sell estimates where evidenced, location notes, source cross-checks | [Vehicle tracker](https://www.vicecitytracker.com/vehicles) |
| SixNG (GitHub) | 373 model records in its reported extraction output | Extracts game assets/model records from the user's own game installation; useful for modding/datamining, not an in-game ownership list | [SixNG extractor](https://github.com/holdmysocks/SixNG) |
| NotHGM GTA6 hash database | 1.1m+ hash/name records | JOAAT hashes and game-data metadata; not a clean vehicle-only catalog | [Hash database](https://github.com/NotHGM/gta6-hash-database) |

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

## 2A. Expanded price register — 82 vehicles

This is a **separate register from the earlier 33-row location guide**. GTAFinder lists 82 Story Mode cars, vans and pickups with a documented **registration fee** and/or WAiNK **sell estimate**. Amounts are in-game dollars. A dash means that the source did not establish that field. A range means that multiple observed scans or condition states produced different estimates. Some fan databases classify the same model differently; class labels below are therefore descriptive, not canonical.

**Critical distinction:** the `Register fee` is the cost to make a stolen/found vehicle yours. It is **not** a dealer purchase price. The `WAiNK sell estimate` is not necessarily the final amount paid by Moses, Randy or another buyer. GTAFinder says offers can vary with condition and mission-specific buyer rules. As of this research snapshot, no reliable list of dealer purchase prices for ordinary vehicles was found; keep `Buy price` as `Not published` rather than copying registration fees into it.

| Vehicle | Class (sources may differ) | Buy price | Register fee | WAiNK sell estimate | Notes |
|---|---|---:|---:|---:|---|
| Grotti Cheetah '95 | Sports / Super | — | 32,750 | 16,775 | — |
| Albany Buccaneer '65 | Muscle | — | 9,400 | 2,805 | — |
| Albany DeVanity '59 | Coupe / Muscle* | — | 21,750 | 6,490 | — |
| Albany Emperor '85 | Sedan | — | 5,650 | 450–1,705 | Condition-dependent range |
| Albany Hermes '50 | Coupe / Muscle* | — | 21,650 | 6,435 | — |
| Albany Manana '77 | Sports classic / Muscle* | — | 4,900 | 1,430 | — |
| Annis Elegy '90 | Sports | — | 14,250 | 4,235 | — |
| Annis Hellion '95 | Off-road | — | 4,400 | 1,320 | — |
| Benefactor Dubsta | SUV | — | 20,750 | 3,350 | — |
| Benefactor Schafter S | Sedan | — | 3,650 | — | Separate buyer figures on profile; no standard WAiNK sell figure in index |
| Benefactor Schafter V12 | Sedan / Sport* | — | 10,650 | 1,700 | Another scan example reports a different value/state; see scanner section |
| BF Bandito '77 | Off-road | — | 4,750 | 1,430 | — |
| BF Greta | Sedan | — | 2,900 | 450 | — |
| BF Injection '73 | Off-road | — | 4,650 | 1,430 | — |
| Bravado Bison | Pickup | — | 9,000 | 1,450 | — |
| Bravado Bison 900 '95 | Pickup | — | 7,400 | 2,200 | — |
| Bravado Bison 900 '95 (Lifted) | Off-road | — | — | 3,080 | Registration price not reported |
| Bravado Buffalo '07 | Sports / Sedan* | — | 8,000 | 2,365 | — |
| Bravado Buffalo '19 | Muscle / Sedan* | — | 11,250 | 3,555 | — |
| Bravado Gauntlet Custom '69 | Muscle | — | 23,750 | 7,095 | — |
| Bravado Youga '74 | Van | — | 5,400 | 1,595 | — |
| Bravado Youga XL '79 | Van | — | 10,650 | 3,190 | — |
| Canis Crawler '82 | Pickup / SUV* | — | 7,900 | 2,365 | — |
| Canis Mesa | SUV | — | 8,000 | 1,300 | — |
| Classique Stallion '68 | Muscle | — | 10,650 | 3,190 | — |
| Declasse Akane | Compact | — | 5,250 | 1,595 | — |
| Declasse Bobcat 500 '55 | Muscle | — | 14,750 | 4,400 | — |
| Declasse Bobcat XL '84 | Pickup | — | 7,250 | 2,145 | — |
| Declasse Burrito '98 | Van | — | 8,000 | 2,365 | — |
| Declasse Granger | SUV | — | 6,400 | 1,050 | — |
| Declasse Impaler '20 | Sedan | — | 5,400 | 1,595 | — |
| Declasse Impaler '80 | Muscle / Sedan* | — | 3,500 | 1,045 | — |
| Declasse Impaler SZ '95 | Muscle / Sedan* | — | 5,400 | 1,595 | — |
| Declasse Parkland '71 | Sedan | — | 10,500 | 3,135 | — |
| Declasse Picador '72 | Muscle | — | 9,900 | 2,970 | — |
| Declasse Rancher '86 | Off-road | — | 4,750 | 1,180 | Separate buyer figures on profile |
| Declasse Tulip '72 | Muscle | — | 9,400 | 2,805 | — |
| Declasse Tulip M-100 '78 | Muscle | — | 8,200 | 2,420 | — |
| Declasse Vamos '74 | Muscle | — | 6,000 | 1,760 | — |
| Declasse Walton '81 | Off-road | — | 3,400 | 550–1,045 | Condition-dependent range |
| Declasse Yosemite '67 | Muscle | — | 6,250 | 1,870 | — |
| Declasse Yosemite 1500 | Pickup / Off-road | — | — | — | Separate Moses offer observed at $1,850; not a standard WAiNK value pair |
| Dinka Blista '85 | Sports / Coupe* | — | 2,750 | 825 | — |
| Dundreary Arcturus '93 | Coupe | — | 3,250 | 990 | Separate buyer figures on profile |
| Dundreary Chino '65 | Muscle | — | 17,750 | 5,335 | — |
| GranForma Zorrusso | Super | — | 87,400 | 21,250 | Separate buyer figures on profile |
| Grotti Itali RSX | Sports | — | 40,650 | 9,800 | — |
| Imponte Phoenix '77 | Muscle | — | 11,900 | 3,575 | — |
| Imponte Ruiner '82 | Muscle / Coupe* | — | 6,400 | 1,925 | — |
| Invetero Coquette '64 | Sports classic | — | 29,150 | 12,320 | — |
| Karin Allander | SUV | — | 2,650 | 770 | — |
| Karin Asterope GZ | Sedan | — | 1,650 | 495 | — |
| Karin Feroci '98 | Sedan | — | 3,150 | 935 | — |
| Karin Futo '85 | Sports | — | 4,750 | 1,430 | — |
| Karin Rebel '84 | Off-road | — | 6,750 | 2,035 | — |
| Maibatsu Penumbra FF '97 | Sports | — | 6,750 | 2,035 | — |
| Mammoth Patriot '92 | Off-road | — | — | 10,835 | Registration price not reported |
| Obey 8F Drafter | Sports | — | 18,650 | 5,555 | — |
| Obey Animus | Sedan | — | 8,650 | 2,585 | — |
| Pegassi Infernus '96 | Sports classic | — | 34,750 | 17,160 | — |
| Pegassi Vitello | Super | — | 43,750 | 10,100 | — |
| Pfister Astron | SUV | — | 15,500 | 4,620 | — |
| Pfister Comet '88 | Sports | — | 34,250 | 17,050 | Advanced tracker reported |
| Schyster PMP 700 | Sedan | — | — | 3,200 | Registration price not reported |
| Schyster Woodland '85 | Sedan | — | 7,400 | 2,200 | — |
| Sirius Sungrazer '61 | Coupe / Sedan* | — | 15,500 | 4,620 | — |
| Sirius Transgressor '67 | Muscle | — | 21,500 | 6,060 | — |
| Übermacht Apoc | Coupe | — | 6,000 | 1,760 | — |
| Übermacht Sentinel '85 | Sports classic | — | 6,000 | 1,760 | — |
| Vapid Aleutian | SUV | — | 8,150 | 2,420 | — |
| Vapid Caracara 4x4 | Off-road / Pickup* | — | 5,550 | — | Separate buyer figures on profile |
| Vapid Dominator '65 | Muscle | — | 6,900 | 2,035 | — |
| Vapid Ganado | Pickup | — | 6,500 | 1,980 | — |
| Vapid Hustler '32 | Coupe | — | 21,900 | 6,545 | — |
| Vapid Montagne | SUV | — | 2,650 | 450 | — |
| Vapid Montagne XL | SUV | — | 3,400 | 550 | — |
| Vapid Reclaimer '70s | Off-road / Pickup* | — | 7,500 | 2,255 | Separate buyer figures on profile |
| Vapid Slamvan '56 | Muscle | — | 17,500 | 5,225 | — |
| Vapid Speedo | Van | — | — | — | Separate Moses offer observed at $2,700; not a standard WAiNK value pair |
| Vapid Stanier '98 | Sedan | — | 3,400 | 1,045 | Separate buyer figures on profile |
| Willard Grouse '92 | Sedan | — | 1,400 | 125–440 | Condition-dependent range |
| Willard Lasso '90 | Coupe | — | 13,750 | 4,125 | — |

*Class labels marked with `*` can differ by source. See the Evergamer comparison for the side-by-side IGN and GTABase class columns. Source: [GTAFinder — 82 vehicle registration and sell values](https://www.gtafinder.com/gta-6/guides/car-prices), checked 28 November 2026. The source says first registration during Moses' introduction is free; later registration and garage purchases are separate costs.*

## 2B. Expanded WAiNK scan examples

These are direct scan/readout examples rather than inferred data. They demonstrate why a model name alone is not enough: alarm, tracker, condition and sell estimate can be specific to the individual vehicle instance.

| Vehicle | Access | Security | Tracker | Sell estimate | Register fee | Speed | Acceleration | Asphalt | Off-road | Strength | WAiNK rating |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Vapid Montagne XL | Locked | Alarmed | None | $605 | $3,400 | 3.4 | 3.5 | 3.2 | 6.7 | 3.0 | 519 |
| Vapid Moses' Riata | Key Cloner | Alarmed | Standard | $1,980 | $11,250 | 4.4 | 5.7 | 3.8 | 6.6 | 6.2 | 631 |
| Willard '92 Grouse | Locked | None | None | $150 | $1,400 | 4.1 | 3.8 | 3.1 | 3.6 | 3.0 | Not shown |
| Benefactor Schafter V12 (third-page sample) | — | — | — | $1,870 | $10,650 | — | — | — | — | — | Not shown |
| Benefactor Schafter V12 (in-car menu sample) | Unlocked | Deactivated | None | $3,070 | $10,650 | — | — | — | — | — | Not shown |

The two Schafter V12 readings are deliberately kept as two separate observations. The source does not establish whether the discrepancy is due to condition, vehicle instance, update state or a correction; do not choose one as a universal model value. Source: [AllThingsHow — WAiNK car scan guide](https://allthings.how/gta-6-waink-car-scan/). The scanner's first page lists access, security, tracker, sell value and registration cost; R3 cycles through the performance page and then the type/era/seats/storage/body-condition/specialist page.

## 2C. Tracker distribution and how trackers affect ownership

Evergamer's cross-check reports tracker values for 35 vehicles: **23 None, 9 Standard, 2 Advanced and 1 Military (the APC)**. The two Advanced examples specifically named are the **Pfister Comet '88** and **Grotti Cheetah '95**. This is a partial sample, not a complete 277-model tracker census.

| Tracker label | Reported count in the 35-entry sample | Practical meaning reported by guides |
|---|---:|---|
| None | 23 | No tracker reported; still check each scanned vehicle individually |
| Standard | 9 | Can block mod-shop work until registration; Moses generally refuses tracked vehicles |
| Advanced | 2 | Can alert police / expose your position; registration becomes possible after the relevant Randy story progression |
| Military | 1 | APC tracker category; do not treat it as a normal civilian tracker |
| Unknown / not sampled | Remaining catalog entries | No inference should be made from model class or price |

Evergamer also reports a standard tracker prevents modification until the car is registered, while an Advanced tracker can call police and pinpoint the player unless the player keeps moving quickly. Story progression changes when certain tracked vehicles can be registered; the Mamba GT / Randy sequence is cited as the unlock route for Advanced-tracker registration. Sources: [Evergamer vehicle database and tracker notes](https://gta6.evergamer.com/vehicles) · [GTA Addict vehicle index](https://gtaaddict.com/gta-6/vehicles/).

## 2D. Additional vehicle locations and acquisition evidence

These locations add exact streets, named garages, mission rewards and specific landmark descriptions missing from broad region-only lists. Treat them as reported spawn/appearance or acquisition points, not a guarantee that the vehicle will be present on every visit.

| Vehicle | Reported location / acquisition | Extra detail / confidence note |
|---|---|---|
| Pegassi Infernus '96 | Level 7 of the parking structure at Crosstown Police Station, NW 9th Street, Crosstown, Vice City | GTA Addict gives the most precise address; Advanced tracker is reported; register $34,750; WAiNK sell $17,160 |
| Pegassi Infernus (modern) | Seventh floor of a Vice City parking garage; Randy's Wish List also points to the Crosstown Police Station lot | Keep distinct from the Infernus '96; reported Speed 8.6/10 in a Nov 22 scan video |
| Progen Emerus | Guarded junkyard robbery in Vice Dale County | Reported Speed 8.3/10; no tracker in the cited scan; can be registered early according to the guide |
| Truffade Thrax | On a truck trailer beside Boone Speedway | Reported Speed 8.7/10; source warns the trailer spawn can be absent |
| Pegassi Vitello | Reported outside a hotel on Ocean Drive; another index lists a mansion garage at the northeast tip of Starfish Island | Conflicting reported locations; Advanced tracker; $43,750 registration, $10,100 sell estimate |
| Bravado Gauntlet Hellfire | Junkyard in Hamlet near Boone Speedway | Reported Speed 7.8/10 |
| Piccia Furia | Garage of the corner mansion in Peacock Estates | Reported Speed 7.8/10; manufacturer attribution differs across sources |
| Pegassi Tempesta | Valet spaces at a beachfront hotel garage | Reported Speed 7.6/10; another video reports Acceleration 7.8/10 |
| Grotti Itali RSX | Guarded mansion garage on the Rialto Islands; another index lists a mansion garage on Starfish Island | Location wording differs between sources; Advanced tracker; registration $40,650; sell estimate $9,800 |
| Granforma Zorrusso | Driveway on the peninsula below Waning Sands | Reported Speed 7.5/10; registration $87,400; sell estimate $21,250 |
| Invetero Coquette D10 | Guarded waterside junkyard just outside Vice City | Reported Speed 7.5/10; another scan source reports it has a tracker |
| Ocelot Jugular | Highway between Hamlet and South Vice Dale County | Nov 20 scan: Speed 6.6, Acceleration 7.4, no tracker; key cloner needed |
| Western Nightblade | Final Chapter motorcycle-club area in Ambrosia; orange bike on lower floor of central garage building | GTA Addict reports Moses payout $6,310 |
| Declasse Yosemite 1500 | Bastion St, southwest Port Gellhorn; driveway in eastern part of search area, reportedly being towed away | GTA Addict reports Moses payout $1,850; keep that separate from a WAiNK sell value |
| Karin Futo '85 | Lockup at Draper Island Docks, south edge of Draper Island | GTA Addict reports Moses payout $1,500 |
| BF Bandito '77 | Buckskin Swamp, southeastern Kelly County | GTA Addict reports Moses payout $3,350 |
| Jason's Vapid Ganado '70 | Parked outside Jason's safehouse | Rockstar-named personal pickup; Ultimate Edition adds Ganado Retro Build styling kit |
| Vapid Stanier '55 | Shore Court personal garage near Ocean Beach | Pre-order / Vintage Vice City Pack vehicle; Rockstar-named two-tone sedan |
| Grotti Cheetah '95 | Later-stage / Ultimate Edition content | Listed by Rockstar as a signature mid-1990s car; register $32,750; tracker Advanced in cross-referenced table |
| Vapid Dominator Buggy '67 | Paradise Garage, Watson Bay | Ultimate Edition vehicle; Rockstar describes it as a Mud Club off-road vehicle |
| Dinka Enduro | Jason's safehouse | Ultimate Edition motorcycle; also described as part of Jason's safehouse vehicle collection |
| Crest Kayak | Jason's safehouse | Ultimate Edition kayak; orange model |
| Shitzu Squalo | Docked at Washington Beach | Ultimate Edition speedboat; reported to contain an explosives-laden weapons crate |

Sources: [GTA Addict — vehicle index and location notes](https://gtaaddict.com/gta-6/vehicles/) · [Evergamer — fastest cars and named Rockstar vehicles](https://gta6.evergamer.com/vehicles) · [Vice City Tracker — model/location index](https://www.vicecitytracker.com/vehicles).

## 2E. Storage capacity — vehicle-specific scanner examples

The WAiNK field is labelled **STORAGE** and is reported as a numerical capacity/slot count. Do not describe it as trunk volume in litres or cubic feet. Available examples include:

| Vehicle | Seats | WAiNK storage | Additional performance sample (Speed / Accel / Asphalt / Off-road / Strength) | Source note |
|---|---:|---:|---|---|
| Benefactor Schafter V12 | 4 | 4 | Not available in this scan table | AllThingsHow third-page scan |
| Albany Emperor '85 | 4 | 4 | Not available in this scan table | AllThingsHow third-page scan |
| Pfister Comet S2 | Not stated | 2 | 7.8 / 8.0 / 7.2 / 3.6 / 3.0 | Evergamer company-car scan summary |
| Pfister Comet '88 | Not stated | 2 | 6.2 / 6.4 / 6.1 / 4.6 / 3.0 | Evergamer company-car scan summary |
| Canis Kamacho | Not stated | 6 | 3.7 / 4.7 / 3.4 / 6.7 / 6.2 | Evergamer company-car scan summary |
| Gallivanter Baller ST-D | Not stated | 6 | 5.3 / 6.4 / 4.2 / 5.0 / 3.0 | Evergamer company-car scan summary |
| Grotti Carbonizzare | Not stated | 2 | 6.3 / 7.1 / 6.0 / 3.6 / 3.0 | Evergamer company-car scan summary |

A separate report says a Vapid Caracara 4x4 bed can hold six duffel bags. That is a **bag-capacity observation**, not necessarily the same metric as the WAiNK STORAGE number; do not merge them into one field. Source links: [AllThingsHow — WAiNK page 3](https://allthings.how/gta-6-waink-car-scan/) · [Evergamer — company-car/storage examples](https://gta6.evergamer.com/vehicles).

## 2F. Performance ratings — current interpretation and sample leaders

The five WAiNK values are **in-game rating bars out of 10**: Speed, Acceleration, Asphalt Handling, Off-road Handling and Strength. They are not measured mph/km/h figures. No reliable instrumented top-speed table was found in this research. A Nov 22, 2026 player scan comparison lists these stock-car Speed ratings and locations:

| Rank in cited scan list | Vehicle | Speed / 10 | Reported location |
|---:|---|---:|---|
| 1 | Truffade Thrax | 8.7 | Truck trailer beside Boone Speedway |
| 2 | Pegassi Infernus (modern) | 8.6 | Seventh floor of Vice City parking garage; Randy's Wish List points to Crosstown Police Station lot |
| 3 | Progen Emerus | 8.3 | Guarded junkyard robbery in Vice Dale County |
| 4 | Pegassi Vitello | 8.2 | Outside hotel on Ocean Drive |
| 5 | Bravado Gauntlet Hellfire | 7.8 | Junkyard in Hamlet near Boone Speedway |
| 6 | Piccia Furia | 7.8 | Garage of corner mansion in Peacock Estates |
| 7 | Pegassi Tempesta | 7.6 | Valet spaces at beachfront hotel garage |
| 8 | Grotti Itali RSX | 8.1 | Guarded mansion garage on Rialto Islands |
| 9 | Granforma Zorrusso | 7.5 | Driveway on peninsula below Waning Sands |
| 10 | Invetero Coquette D10 | 7.5 | Guarded waterside junkyard just outside Vice City |

The ordering is reproduced from the cited video/database comparison and is **not a pure descending Speed sort**: the source notes that it weighs Speed and Acceleration together, which explains why the Itali RSX (8.1) appears eighth. Do not use this as a mathematically sorted Speed leaderboard. Source: [Evergamer — fastest cars, scan values and spawn notes](https://gta6.evergamer.com/vehicles).

## 2G. More research/data sources and how to reuse them

| Source | New information from this research pass | Best use |
|---|---|---|
| [GTA Addict 240-model index](https://gtaaddict.com/gta-6/vehicles/) | 240/277 base models; 94 confirmed by 2+ lists; 139 cars, 22 bikes, 21 watercraft, 10 aircraft, 35 service records; includes WAiNK Speed, tracker and location notes for some rows | Model cross-checking, source counts and precise location leads |
| [Evergamer vehicle research](https://gta6.evergamer.com/vehicles) | 170 names with two-source agreement; five WAiNK ratings for 55 rows and partial prices/tracker data; 77 extra one-source names | Best combined table for class, performance, tracker and acquisition research |
| [GTAFinder car prices](https://www.gtafinder.com/gta-6/guides/car-prices) | 82 car/van/pickup registration and sell-value records | Price reference; open individual profile for buyer-specific offers |
| [Vice City Tracker](https://www.vicecitytracker.com/vehicles) | 280 listed; 236 claims backed by at least two sources; checked Nov 24, 2026 | Vehicle checklist, class and acquisition cross-check |
| [GTA Town vehicle database](https://gtatown.com/garage/vehicles) | 560 rows; maker, class, 0–10 stat bars, prices and map-linked free-spawn information; downloadable CSV/JSON under CC BY 4.0 | Large structured index; credit GTA Town when reusing its data |
| [SixNG extractor](https://github.com/holdmysocks/SixNG) | Reports extraction of 373 vehicle model records from a user's own installed game data, including model/configuration data | Technical model/file research; not a player-facing confirmed vehicle count |
| [NotHGM GTA6 hash database](https://github.com/NotHGM/gta6-hash-database) | JOAAT/hash database and game-data metadata, including area/zone tables | Datamining, asset identification and matching internal names; many records are not vehicles |

The counts are not additive and do not use one shared inclusion rule. GTA Addict says its 368 figure is an in-progress discovery log rather than the game total; its 240 index is a partial list of the 277 base models. Vice City Tracker lists 280, Evergamer's cross-referenced table has 170 two-source records, and GTA Town's creator dataset lists 560 broader catalog rows. See each source's inclusion rules before comparing totals.

## 3. WAiNK scanner — what each field means

WAiNK (the in-game vehicle-scanning phone app) is reported to show the following information. The scanner reports values for the **individual vehicle being scanned**; a generic database entry does not automatically establish that every example of the same model has identical security or condition.

| WAiNK section | Field | Meaning | Stored in this file? |
|---|---|---|---|
| Protection & Price | Access | Locked/unlocked or key-cloner access state | Shown for the three direct scan examples in section 2B |
| Protection & Price | Security / Alarm | Whether the scanned vehicle has an alarm / active security | Shown for the three direct scan examples in section 2B |
| Protection & Price | Tracker | None, Standard, Advanced or Military in published records | Partial tracker sample: 35 vehicles in section 2C |
| Protection & Price | Sell Value | Scanner estimate; buyer payout may differ | 82-vehicle GTAFinder register plus direct WAiNK examples |
| Protection & Price | Cost to Register | Fee to register a found/stolen vehicle as personal | 82-vehicle GTAFinder register; not a purchase price |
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

These are the database's 0–10 **speed ratings**, not measured mph/km/h top speeds. GTADB says its top-ten list is drawn from the 451 of 597 entries that have a speed rating. Some entries in this ranking are special Standout variants, not stock base models; compare them with the stock scan sample in section 2F only after checking the exact variant.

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
| SUVs and pickups | Some individual scanned vehicles show 4 or 6 STORAGE slots; one Caracara 4x4 report describes six duffel bags in its bed | Model-specific only; WAiNK slots and bag capacity are not necessarily the same unit |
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

Additional sources checked for the 28 November 2026 update:
12. [GTA Addict — 240-model index, tracker and location notes](https://gtaaddict.com/gta-6/vehicles/)
13. [Evergamer — 170 cross-referenced vehicles, WAiNK stats, trackers and acquisition guide](https://gta6.evergamer.com/vehicles)
14. [GTAFinder — 82 vehicle registration and WAiNK sell values](https://www.gtafinder.com/gta-6/guides/car-prices)
15. [Vice City Tracker — 280-entry vehicle list and cross-checks](https://www.vicecitytracker.com/vehicles)
16. [AllThingsHow — WAiNK scanner first/second/third page examples](https://allthings.how/gta-6-waink-car-scan/)
17. [SixNG — open-source asset extractor for a local GTA VI install](https://github.com/holdmysocks/SixNG)
18. [NotHGM — GTA6 hash and game-data database](https://github.com/NotHGM/gta6-hash-database)

---

**Update recommendation:** Re-check the live CSV/JSON and the individual WAiNK screenshots after major game updates. Fill a numeric cell only when a source identifies the exact vehicle variant and shows the relevant in-game value. Keep `unknown` distinct from `0` and from `not applicable`.

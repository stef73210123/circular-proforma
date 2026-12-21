# Livingston Farm resort development budget (takeoff workbook)

Current: **Gen 5.2a, Dec 21, 2026** (`Livingston-Farm_Resort-Budget_Gen5.2a_arch-r4.10_2026-12-21.xlsx`).

- Gen 5.2a (arch r4.10, owner plan review 12-21): Main Inn elevator removed (2 stories; every accessible key and public room on the ground floor, BCNYS 1104.4 exc. 2 / ADA 206.2.3 exc. 1, code official to confirm); spa third treatment room in the same 1,736 SF; farm stand widened to 20 x 28.3 ft (567 SF on posts, 823 SF under roof, lock v1.9.14). Workbook TDC -$0.32M L.

- Gen 5.0 syncs lock v1.9.11: greenhouse slid 20 ft SW with a 1,900 SF greenhouse plaza (farm plaza 5,251 SF) and BR-5B bed, pod paving -689 SF, campground residence rotated (evergreens 716), and earthwork at grading r1.9.11 (cut 15,882 / fill 6,993 CY). Sitework +$64k on Gen 4.9. Gens 4.8 (Main Inn r8) and 4.9 (lock v1.9.10) are in the circular repo's eis/budget_work/v2 README.

- Gen 4.7 syncs lock v1.9.8: dense buffer continued along the 25 Hoag edge (+32 evergreens, +29 shrubs), tall ornamental grasses (2,011 #1), the Aux Inn pond-side covered patio (887 SF bluestone) under an oak balcony (689 SF, outside the 100 ft pond setback) with 7 lift-slide doors, and the lay-by stair / ramp landings. Sitework +$109k; TDC +$475k on Gen 4.6.

- Gen 4.6 syncs the lock v1.9.7 site changes (owner viewer review): evergreens 643, shade trees 89, Pond E tall grasses and cabin-road curve meadow (1,189 plants), market garden plot paths +208 LF, two zebra crosswalks, field-drive trim at the moved amphitheater; farm stand line text matches the final A215 shed roof. Sitework +$33k; TDC +$44k.

- Every building is priced at its A001 r4.1 plan area: Main Inn 11,480, hotel 10,827, Aux Inn 10,620, spa 1,748, barn 7,684, greenhouse 4,027, wash & pack 3,204, root cellar 612.
- All 29 cabins sit on helical pile ground screws, with a glazed deck door per key.
- Gen 5.1 (lock v1.9.12, arch r4.8): the 14 duplexes are 33 x 26 ft with an 8 ft open breezeway between the keys (site-built roof, oak deck, posts; 16 piles), lift-slide view doors per duplex key, piped brook 497 LF with 4 bends. Cabins +$1.15M direct-to-all-in at luxury (of which lift-slide doors about $0.45M); workbook TDC +$1.51M L.

Feeds the Google Sheet "Circular Pro Forma 12.2026", tab **Resort Budget Gen3** (tier columns C:E, carried column G -> Budget tab section totals). Tab **Resort Budget Detail** holds the per-building build-up.

| | Upscale | Upper upscale | Luxury (carried) |
|---|---|---|---|
| Workbook all-in TDC | $74.61M | $79.91M | $85.43M |
| Event barn + FF&E | $3.41M | $3.65M | $3.89M |

Pro forma (luxury): TDC $85.34M, yield on cost 11.67%, levered IRR 22.92%.

Source scripts: `stef73210123/circular`, `eis/budget_work/v2/` (run `make_site_v2 -> make_bld_v2 -> ve_gen3 -> gen35 ... gen51 -> gen52a_r410 -> build_site_v2 -> build_bldg_v2`, recalc with LibreOffice). Generation log in that folder's README.

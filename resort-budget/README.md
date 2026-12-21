# Livingston Farm resort development budget (takeoff workbook)

Biochar unit added 12-21 (tab Biochar; see ../biochar/README.md): model luxury TDC $84.86M, yield 11.71%, levered IRR 23.05%.

Current: **Gen 5.2d, Dec 21, 2026** (`Livingston-Farm_Resort-Budget_Gen5.2d_site-lock_2026-12-21.xlsx`).

- Gen 5.2d (site plan locked 12-21 05:08Z): breezeway growth out of cabin pads (-4,032 SF) and roofs (-2,912 SF); pods A/B and farm plaza in gridded gravel instead of pavers; suite 16 x 12 patio + 2-car gravel parking; one monument sign (S1); 103 stalls. Sitework -$0.33M. Workbook TDC U/UU/L $72.83M / $77.96M / $83.30M; model luxury TDC $83.19M, yield 11.99%, levered IRR 23.94%.
- Gen 5.2c (lock v1.9.14 final): ONE suite cabin (cabin 33, on the old residence site). Cabin keys 44, program keys 80. Workbook TDC -$0.98M L vs 5.2b.

- Gen 5.2b (arch r4.11, lock v1.9.14, owner 12-21): the 14 double cabins go back to shared-wall 26 x 25 ft with landings + steps (breezeway, lift-slide doors and view decks dropped; 12 piles each); campground residence removed; three 650 SF 2-BR suite cabins added (factory price assumed equal to the double cabin quote). Cabin keys 46, program keys 82. Workbook TDC -$0.70M L. Site-side patios and pads come from the lock v1.9.14 site generation.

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
| Workbook all-in TDC | $73.28M | $78.40M | $83.75M |
| Event barn + FF&E | $3.41M | $3.65M | $3.89M |

Pro forma (luxury): TDC $83.65M, yield on cost 11.92%, levered IRR 23.72%.

Source scripts: `stef73210123/circular`, `eis/budget_work/v2/` (run `make_site_v2 -> make_bld_v2 -> ve_gen3 -> gen35 ... gen51 -> gen52a_r410 -> gen52b_v1914 -> gen52c_onesuite -> build_site_v2 -> build_bldg_v2`, recalc with LibreOffice). Generation log in that folder's README.

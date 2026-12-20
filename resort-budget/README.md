# Livingston Farm resort development budget (takeoff workbook)

Current: **Gen 4.6, Dec 20, 2026** (`Livingston-Farm_Resort_Budget_Gen4.6_lock-v1.9.7-sync_2026-12-20.xlsx`).

- Gen 4.6 syncs the lock v1.9.7 site changes (owner viewer review): evergreens 643, shade trees 89, Pond E tall grasses and cabin-road curve meadow (1,189 plants), market garden plot paths +208 LF, two zebra crosswalks, field-drive trim at the moved amphitheater; farm stand line text matches the final A215 shed roof. Sitework +$33k; TDC +$44k.

- Every building is priced at its A001 r4.1 plan area: Main Inn 11,480, hotel 10,827, Aux Inn 10,620, spa 1,748, barn 7,684, greenhouse 4,027, wash & pack 3,204, root cellar 612.
- All 29 cabins sit on helical pile ground screws, with a glazed deck door per key.

Feeds the Google Sheet "Circular Pro Forma 12.2026", tab **Resort Budget Gen3** (tier columns C:E, carried column G -> Budget tab section totals). Tab **Resort Budget Detail** holds the per-building build-up.

| | Upscale | Upper upscale | Luxury (carried) |
|---|---|---|---|
| Workbook all-in TDC | $72.54M | $77.65M | $82.97M |
| Event barn + FF&E | $3.41M | $3.65M | $3.89M |

Pro forma (luxury): TDC $82.77M, yield on cost 12.05%, levered IRR 24.15%.

Source scripts: `stef73210123/circular`, `eis/budget_work/v2/` (run `make_site_v2 -> make_bld_v2 -> ve_gen3 -> gen35 ... gen46 -> build_site_v2 -> build_bldg_v2`, recalc with LibreOffice). Generation log in that folder's README.

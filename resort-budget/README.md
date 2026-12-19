# Livingston Farm resort development budget (takeoff workbook)

Current: **Gen 4.5, Dec 19, 2026** (`Livingston-Farm_Resort_Budget_Gen4.5_plan-tie-out_cabin-piers_2026-12-19.xlsx`).

- Every building is priced at its A001 r4.1 plan area: Main Inn 11,480, hotel 10,827, Aux Inn 10,620, spa 1,748, barn 7,684, greenhouse 4,027, wash & pack 3,204, root cellar 612.
- All 29 cabins sit on helical pile ground screws, with a glazed deck door per key.

Feeds the Google Sheet "Circular Pro Forma 12.2026", tab **Resort Budget Gen3** (tier columns C:E, carried column G -> Budget tab section totals). Tab **Resort Budget Detail** holds the per-building build-up.

| | Upscale | Upper upscale | Luxury (carried) |
|---|---|---|---|
| Workbook all-in TDC | $72.50M | $77.60M | $82.92M |
| Event barn + FF&E | $3.41M | $3.65M | $3.89M |

Pro forma (luxury): TDC $82.73M, yield on cost 12.06%, levered IRR 24.17%.

Source scripts: `stef73210123/circular`, `eis/budget_work/v2/` (run `make_site_v2 -> make_bld_v2 -> ve_gen3 -> gen35 ... gen45 -> build_site_v2 -> build_bldg_v2`, recalc with LibreOffice). Generation log in that folder's README.

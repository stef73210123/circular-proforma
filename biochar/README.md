# Biochar unit (owner direction 12-21-2026)

Live in the Google Sheet "Circular Pro Forma 12.2026", new tab **Biochar** (sheetId 909090903). This folder holds a values-resolved copy of that tab.

## What it is
- ARTi 1-train containerized pyrolysis unit. A $700k quote came via Peat (Feb 2023) and is escalated to a 2028 purchase.
- Runs Oct-Apr (heating season) at ~50% of capacity: 467.5 dry t/yr of feed.
  - All site wood goes in first (20 rising to 30 dry t/yr).
  - Off-site clean wood (tree-service chips) fills the balance.
- Output is ~117 t char/yr:
  - 15 t is kept for farm soils.
  - 5 t is sold bagged at the farm stand.
  - The rest is sold in bulk.
- Net carbon removal is ~280 t CO2e/yr, credited at 85% and $150/t.
- Waste heat goes to the greenhouse through a 900 LF pre-insulated loop, replacing ~850 MMBtu/yr of propane.

## Capex and financing
| Item | $ |
|---|---|
| Reactor, escalated | 851,657 |
| Freight, set, commissioning | 60,000 |
| Drying / bagging shed | 110,000 |
| Heat link to greenhouse (600 LF) | 150,000 |
| Electrical + controls | 35,000 |
| Loader | 75,000 |
| Air permit, stack test, engineering | 50,000 |
| Contingency 10% | 133,166 |
| **Gross** | **1,464,823** |
| USDA REAP grant (25% of eligible, Farm tab rate) | -301,581 |
| **Net to Budget X158 (Agriculture)** | **1,163,242** |

The net capex sits in TDC and is financed like the rest of the project: the USDA B&I senior loan ("Rural TEA senior lender") plus equity. The model's soft-cost, contingency and interest layers take TDC up by $1.67M in total.

## Wiring
- `Farm!H6:Y6` (revenue) adds `Biochar!60`.
- `Farm!H43:Y43` (expense) adds `Biochar!69`.
- `Farm!H54:Y56` (maintenance/insurance/utilities at % of revenue) now exclude biochar revenue, because the tab carries its own costs.
- `Budget!X158` = `'Resort Budget Gen3'!G13 + Biochar!C19`.

## Result (luxury, 2035 exit)
| | Before | After |
|---|---|---|
| TDC | $83.19M | $84.86M |
| Yield on cost | 11.99% | 11.71% |
| Unlevered IRR | 16.93% | 16.45% |
| Levered IRR | 23.94% | 23.05% |
| Equity multiple | 4.29x | 4.12x |
| Farm NOI 2035 | $144k | $109k (biochar -$35k) |

Biochar 2035: revenue $88k, net opex $122k. Opex is operator 0.75 FTE $70k, maintenance $40k, MRV $14k, insurance/testing $17k and electricity $10k, less $34k of propane avoided.

Sensitivity: year-round at 100% (same staff) gives levered IRR 23.20% and biochar NOI +$49k. Running year-round needs more labor, though, so treat that as an upper bound.

Site (12-21 update): behind (west of) the ag services building, sharing the farm yard; heat loop ~600 LF.

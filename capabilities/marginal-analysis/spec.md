---
type: spec
capability: marginal-analysis
engagement: perfect-competition
date: 2026-11-26
status: draft            # draft | built | audited
built_with: 
---

# Marginal Analysis — model specification

## Purpose
The farmer is choosing between which mix of tomatoes, carrots and mesclun will maximize season profit within the land and labor limits.
It must be able to answer which mix of crops, given the inputs and qualified constraints will produce the most profit in the season.
Solver's job is to find the most profitable feasible mix across all three crops.

## Inputs — the named contract

| Name | Value | Unit | Source |
|---|---|---|---|
| `TOM_PRICE` | 8800 | USD per bed | Case scenario, crop table |
| `TOM_HRS` | 2.5  | hours per week per bed | Case scenario, crop table |
| `TOM_MAX_BEDS` | 20 | beds | Case scenario, crop table |
| `TOM_FERT_COST` | 880 | USD per bed | Case scenario, crop table |
| `TOM_DIM_PCT` | 10% | percent | Case scenario, crop table |
| `CAR_PRICE` | 2094 | USD per bed | Case scenario, crop table |
| `CAR_HRS`   | TOM_HRS / 3  | hours per week per bed | Case scenario, crop table |
| `CAR_MAX_BEDS` | 20 | beds | Case scenario, crop table |
| `CAR_FERT_COST` | 440 | USD per bed | Case scenario, crop table |
| `CAR_DIM_PCT` | 2.5% | percent | Case scenario, crop table |
| `MES_PRICE` | 2700 | USD per bed | Case scenario, crop table |
| `MES_HRS`   |  TOM_HRS / 2  | hours per week per bed | Case scenario, crop table |
| `MES_MAX_BEDS` | 30 | beds | Case scenario, crop table |
| `MES_FERT_COST` | 880 | USD per bed | Case scenario, crop table |
| `MES_DIM_PCT` | 1.25% | percent | Case scenario, crop table |
| `WEEKS` | 36 | Weeks per season | Case scenario, farm table, Season row |
| `FIXED_SEASON_COST` | 20000 | USD per season | Case scenario, farm table, Fixed costs row |
| `OWNER_FIELD_HRS_CAP` | OWNER_HPW * WEEKS * OWNER_FIELD_HRS_PCT | Field hours per season | Case scenario, farm table, your own field hours |
| `TEMP_HRS_CAP` | TEMP_HPW * WEEKS | Field hours per worker per season | Case scenario, farm table, Temporary workers row |
| `MAX_TEMP_FIELD_HRS` | TEMP_HRS_CAP * MAX_TEMP_WORKERS | Field hours per season | Case scenario, farm table, Temporary workers row |
| `TOT_FIELD_CAP` | OWNER_FIELD_HRS_CAP + MAX_TEMP_FIELD_HRS | Field hours per season | Case scenario, farm table, your own field hours and Temporary workers row |
| `TOT_BEDS` | 64 | beds | Case scenario, farm table, Beds available row |
| `OWNER_PAY` | 50000 | USD per season | Case scenario, farm table, Your own pay and hours row |
| `OWNER_HPW` | 40 | hours per week | Case scenario, farm table, Your own pay and hours row|
| `OWNER_FIELD_HRS_PCT` | 50% | percent | Case scenario, farm table, Your own pay and hours row |
| `MAX_TEMP_WORKERS` | 4 | workers | Case scenario, farm table, Temporary workers row |
| `TEMP_PAY`| 25000 | USD per worker per season | Case scenario, farm table, Temporary workers row |
| `TEMP_HPW` | 40 | hours per worker per week | Case scenario, farm table, Temporary workers row |
| `OWNER_HOURLY_RT` | OWNER_PAY / (OWNER_HPW * WEEKS) | USD per paid hour | Case scenario, farm table, Your own pay and hours row  |
| `TEMP_HOURLY_RT` | TEMP_PAY / TEMP_HRS_CAP | USD per hour | Case scenario, farm table, Temporary workers row |

## Structure
Create each section in a different sheet in a single excel document. 
The DASHBOARD sheet contains the measurable differences between the true optimal mix and my initial optimal 
mix prediction of 20 tomatoes / 14 carrots / 30 mesclun. The metrical differences measured should be bed counts by crop, total labor hours, 
feasibility and season profit. Label the original prediction as infeasible when it fails the labor check,
so any displayed profit for that mix is clearly hypothetical.

The INPUTS sheet contains where the named crop and farm inputs from the table will live, plus derived values. 
In this section, refer to the named table for case facts and derived values.

The COST STRUCTURE sheet describes what someone should see for one proposed mix. Include revenue and 
fertilizer costs by crop, the farm-wide split between owner and temporary labor, how labor cost is 
shown in the crop P&L, and total season profit after fixed cost.

The MARGINAL-COST SCHEDULES section contains a separate schedule for each crop. Use price versus marginal
cost for the individual crop schedules. Each crop schedule displays the bed count, cost of adding the next
bed, and revenue per bed for the comparison. The calculations appear in the Calculation logic.

In the fifth section titled `Optimization` identify the three values Solver changes: tomato, carrot, and mesclun bed counts. State that it maximizes 
season profit, using whole, nonnegative bed counts and respecting the per-crop caps, the 64-bed farm limit, and temporary labor capacity. 

In the sixth section titled `Checks` say where someone can see whether a mix passes the land and labor limits and whether the workbook matches the expected results. Your 
original 20 tomato / 14 carrot / 30 mesclun mix is one test you'll describe in detail under validation rules.

## Calculation logic
In named-range notation, never cell addresses:

  LABOR_HRS(q) = q x HRS_PER_BED x WEEKS x (1 + DIM_PCT)^q

q is defined as the number of beds of one crop. 

### Decision variables and crop labor

`TOM_BEDS`, `CAR_BEDS`, and `MES_BEDS` are the numbers of tomato, carrot,
and mesclun beds planted. Calculate the total beds planted and the season
labor hours required by each crop. Each crop's bed count is also the
exponent in its labor formula.

```text
FARM_BEDS = TOM_BEDS + CAR_BEDS + MES_BEDS

TOM_LABOR_HRS = TOM_BEDS * TOM_HRS * WEEKS * (1 + TOM_DIM_PCT)^TOM_BEDS
CAR_LABOR_HRS = CAR_BEDS * CAR_HRS * WEEKS * (1 + CAR_DIM_PCT)^CAR_BEDS
MES_LABOR_HRS = MES_BEDS * MES_HRS * WEEKS * (1 + MES_DIM_PCT)^MES_BEDS

FARM_TOT_LABOR_HRS = TOM_LABOR_HRS + CAR_LABOR_HRS + MES_LABOR_HRS
```

### Worker split and labor cost

Use the owner's available field hours first across the whole farm.
Any remaining hours are temporary hours required. Report the full
requirement and the labor shortfall, even when a mix exceeds capacity.

```text
OWNER_HRS_USED = MIN(FARM_TOT_LABOR_HRS, OWNER_FIELD_HRS_CAP)
TEMP_HRS_REQUIRED = FARM_TOT_LABOR_HRS - OWNER_HRS_USED
LABOR_SHORTFALL_HRS = MAX(0, TEMP_HRS_REQUIRED - MAX_TEMP_FIELD_HRS)
LABOR_FEASIBLE = TEMP_HRS_REQUIRED <= MAX_TEMP_FIELD_HRS

OWNER_LABOR_COST = OWNER_HRS_USED * OWNER_HOURLY_RT
TEMP_LABOR_COST = TEMP_HRS_REQUIRED * TEMP_HOURLY_RT
FARM_LABOR_COST = OWNER_LABOR_COST + TEMP_LABOR_COST

BLENDED_LABOR_RT = IF(FARM_TOT_LABOR_HRS = 0, 0,
                      FARM_LABOR_COST / FARM_TOT_LABOR_HRS)

TOM_LABOR_COST = TOM_LABOR_HRS * BLENDED_LABOR_RT
CAR_LABOR_COST = CAR_LABOR_HRS * BLENDED_LABOR_RT
MES_LABOR_COST = MES_LABOR_HRS * BLENDED_LABOR_RT
```

Charge labor by the hour. For an infeasible mix, price all required
hours to show the hypothetical cost of that mix. Label its season
profit as hypothetical on the Dashboard and exclude the mix from
Solver's feasible choices.

### Revenue, fertilizer, and season profit

```text
TOM_REVENUE = TOM_BEDS * TOM_PRICE
CAR_REVENUE = CAR_BEDS * CAR_PRICE
MES_REVENUE = MES_BEDS * MES_PRICE
FARM_REVENUE = TOM_REVENUE + CAR_REVENUE + MES_REVENUE

TOM_FERTILIZER_COST = TOM_BEDS * TOM_FERT_COST
CAR_FERTILIZER_COST = CAR_BEDS * CAR_FERT_COST
MES_FERTILIZER_COST = MES_BEDS * MES_FERT_COST
FARM_FERTILIZER_COST = TOM_FERTILIZER_COST + CAR_FERTILIZER_COST
                       + MES_FERTILIZER_COST

SEASON_PROFIT = FARM_REVENUE - FARM_FERTILIZER_COST - FARM_LABOR_COST
                - FIXED_SEASON_COST
```

Show each crop's margin as its revenue less fertilizer and allocated
labor. Subtract `FIXED_SEASON_COST` once at the farm level. Use
`FARM_LABOR_COST` once in the season profit calculation.

### Standalone marginal-cost schedules

For each crop, evaluate whole bed counts from zero through its crop
cap with the other two crops at zero. At each count `q`, calculate
that crop's labor hours and price them using the same owner-first
labor rules. Add fertilizer to get the standalone variable cost.
Use the applicable crop's named hours, rate, fertilizer cost, and
price inputs in each schedule.

```text
STANDALONE_VARIABLE_COST(q) = STANDALONE_LABOR_COST(q)
                              + q * CROP_FERT_COST_PER_BED

MARGINAL_COST(q) = STANDALONE_VARIABLE_COST(q)
                   - STANDALONE_VARIABLE_COST(q - 1), for q >= 1
```

The zero-bed row provides the baseline. Leave its marginal cost blank.
For each positive bed count, display marginal cost and the crop's
revenue per bed side by side. Use the actual calculated marginal costs
to identify where they cross the crop price. Keep the season fixed cost
out of the marginal-cost calculation.

### Solver objective and constraints

Use Excel Solver with the GRG Nonlinear method. Maximize `SEASON_PROFIT`
by changing `TOM_BEDS`, `CAR_BEDS`, and `MES_BEDS`, subject to these
constraints.

- `TOM_BEDS`, `CAR_BEDS`, and `MES_BEDS` are nonnegative integers.
- `TOM_BEDS <= TOM_MAX_BEDS`
- `CAR_BEDS <= CAR_MAX_BEDS`
- `MES_BEDS <= MES_MAX_BEDS`
- `FARM_BEDS <= TOT_BEDS`
- `TEMP_HRS_REQUIRED <= MAX_TEMP_FIELD_HRS`

The temporary labor constraint also keeps total field hours at or
below `TOT_FIELD_CAP` because the owner covers up to
`OWNER_FIELD_HRS_CAP` first.

## Conventions

Use the owner's field hours first across the whole farm, then assign the remaining hours 
required to temporary labor. Charge both types of labor for the hours used at their respective hourly 
rates. Allocate total farm labor cost to each crop in proportion to its field hours using the 
farm-wide blended labor rate. When total field hours are zero, set the blended rate and all allocated 
labor costs to zero.

Keep full precision in all calculations and feasibility checks. Round hours and dollar amounts for
display only. Bed counts must be whole, nonnegative numbers. Retain the full labor requirement when 
a mix exceeds capacity, flag the mix as infeasible, and label any displayed profit for that mix as 
hypothetical.

Subtract the season fixed cost once at the farm level. For each standalone marginal-cost schedule, 
set the other two crops to zero and apply the same labor-costing rules. Report the marginal cost of 
the qth bed as the increase in variable cost from q − 1 to q beds. Use zero beds as the starting point 
and leave its marginal cost blank.

## Validation rules
Use full-precision values for all checks. For each numerical test,
pass when `ABS(actual − expected) <= tolerance`. Use exact pass/fail
checks for constraint and workbook requirements.

### Hand calculations and labor capacity

| Test | Expected result | Tolerance or pass rule |
|---|---|---|
| One tomato bed | `1 * 2.5 * 36 * (1 + 10%)^1 = 99` field hours | Within 0.01 hours |
| One carrot bed | `1 * (2.5 / 3) * 36 * (1 + 2.5%)^1 = 30.75` field hours | Within 0.01 hours |
| One mesclun bed | `1 * (2.5 / 2) * 36 * (1 + 1.25%)^1 = 45.5625` field hours | Within 0.01 hours |
| Original prediction: 20 tomato, 14 carrot, and 30 mesclun beds | 64 total beds and 14,662.63 field hours required | Exactly 64 beds and within 0.01 hours. All crop caps and the farm bed limit pass. The 6,480-hour labor limit fails. |
| Zero beds of all three crops | Zero field hours, zero labor cost, zero blended rate, and a season loss of $20,000 | Zero values within 0.01 of their respective units, season profit within $0.01 of −$20,000, and no formula errors |

Run the original-prediction test first after building the workbook.
Confirm that the full labor demand remains visible and the Dashboard
labels the mix as infeasible and any displayed profit as hypothetical.

### Published results and independent cross-checks

| Test | Expected result | Tolerance or pass rule |
|---|---|---|
| Optimal bed mix, in tomato / carrot / mesclun order | 10 / 20 / 30, or 60 total beds | Exact counts |
| Optimal season profit | $42,762 | Within $5 |
| Standalone price–marginal-cost crossing, in tomato / carrot / mesclun order | Approximately 10 / 10 / 6 beds | Within one bed for each crop, using the same bed-count convention |
| Farm Profit Lab comparison | At least one intermediate marginal cost agrees with the Lab for the same crop and bed increment | Within $1 per bed |
| Solver from two starting mixes | Run from 0 / 0 / 0 and 20 / 0 / 0. Record the final mix, profit, and feasibility from each run. | Compare both runs against the optimal-mix and profit targets above. Record any disagreement as an audit finding. |

### Constraint and workbook checks

- Confirm the optimized mix uses whole, nonnegative bed counts,
  respects all three crop caps, uses no more than 64 beds, and
  requires no more than 5,760 temporary field hours. All constraint
  checks must pass.
- Confirm every calculated cell contains a formula. Spot-check that
  formulas reference the relevant named inputs and that derived inputs
  use their underlying formulas.
- Confirm that the workbook contains no Excel error cells, including
  `#REF!`, `#DIV/0!`, and `#NAME?`.
- Deliberately change one input so an acceptance check fails. Confirm
  that the workbook flags the failure, restore the original input,
  and verify that the baseline check passes again.
- Locate and note the dip in tomato marginal cost around six beds.
  Save the explanation for Stage 1.3.
- Keep the Solver solution, save the Solver model into the worksheet,
  and save the workbook from desktop Excel. Download the committed
  workbook from GitHub and confirm the saved solution and Solver model
  are still present.

## Outputs

| Worksheet | Results to report |
|---|---|
| `Dashboard` | Display the original prediction (20 tomato, 14 carrot, and 30 mesclun beds) and the Solver-selected mix side by side. Show bed counts by crop, total beds, total field hours required, feasibility, and season profit. Show the differences in bed counts, total field hours, and season profit. Label any profit for an infeasible mix as hypothetical. |
| `Inputs` | Display the named crop and farm inputs and the calculated values for owner and temporary hourly rates, owner field capacity, field capacity per temporary worker, maximum temporary field hours, and total farm field capacity. |
| `Cost Structure` | For the selected mix, display bed counts, revenue, fertilizer cost, field hours, allocated labor cost, and margin by crop. At the farm level, show owner hours used and labor cost, temporary hours required and labor cost, total labor cost, the blended labor rate, total revenue, total fertilizer cost, the fixed season cost, and `SEASON_PROFIT`. |
| `Marginal-cost Schedules` | For each crop evaluated on its own, display bed count, total variable cost, marginal cost of the bed added, and revenue per bed. Identify the approximate bed count where price and marginal cost cross for each crop. |
| `Optimization` | Display the Solver-selected bed counts by crop, total beds planted, season profit, temporary hours required, and whether each land and labor constraint passes. |
| `Checks` | Display the original prediction's land and labor results, including the labor shortfall in hours. For each numerical acceptance check, show the actual result, expected result, tolerance, and pass/fail status. Show pass/fail results for the constraint and workbook integrity checks. |

## Audit findings

| What was checked | What I found | What I did about it | 
|---|---|---|
| Checked original prediction column to verify 20 tomatoes, 14 carrots and 30 mesclun beds | The test passed each row of checks where it should have and failed where it should not have | Element is correct. The workbook calculated each of the expected inputs correctly |
| q=1 by hand | One bed of tomatoes should need (1 x 2.5 x 36 x 1.10) hours | The result should produce 99 hours. After checking the checks tab, row 13 contains the test and correctly predicts 99 hours in the actual and expected rows - and has a PASS status in cell F:13 | 
| Cross check against the Farm Profit Lab | Compared intermediate marginal cost of 5 tomatoes, 5 carrots and 0 mesclun. Under Marginal analysis, the Lab shows that adding the sixth tomato bed contributes $3,894 in additional profit. At the $8,800 price per bed, that implies $4,906 in marginal cost. | Compared that with Checks sheet, cell C37, which shows $4,906.28. The difference is about $0.28, within the $1 tolerance. |
| Two Solver starting points: 0/0/0 and 20/0/0 | For 0/0/0, the scenario was feasible and differs from the target. The 20/0/0 is infeasible. | Neither row shows a successful Solver result. But match the values returned. |

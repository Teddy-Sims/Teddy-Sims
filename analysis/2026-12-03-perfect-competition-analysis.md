---
type: analysis
engagement: perfect-competition
capability: marginal-analysis
date: 2026-12-03
---


## 1) Where does the money crop stop, and why there?

Figure 1, Tomato-mc.png, shows that you should stop planting at 10 tomato beds. Planting 
the 11th bed increases revenue by $8,800, but the marginal cost is $9,390.72 which 
reduces season profit by $590.72. Planting 10 beds has a marginal cost of $8,248.59 
resulting in $551.41 of additional profit for the season. Bed 11 is the first bed where 
marginal cost first crosses above price.

![Figure 1. Tomato marginal cost and revenue per bed](figures/tomato-mc.png)

Carrots have a price of $2,094 per bed. The standalone marginal cost rises from $2,066.12 
for the 10th bed to $2,140.11 for the 11th. That makes the 11th bed unprofitable at that 
point in the standalone schedule. Once lower-cost temporary labor takes over, marginal cost 
falls below price again. By the 20th bed, marginal cost is $1,688.95, leaving $405.05 in 
profit for the season. In the benchmark mix, carrots use all 20 permitted beds. Holding the 
other crops fixed, a hypothetical 21st carrot bed would add about $352.49 to season profit if 
the cap were lifted. That positive contribution shows why the carrot cap binds.

Mesclun has a price of $2,700 per bed. Standalone marginal cost rises from $2,667.33 for the 
6th bed to $2,710.71 for the 7th. The 7th bed would reduce profit by $10.71 at that point, 
but the curve later falls back below price when temporary labor takes over. At the 30th bed,
marginal cost is $2,420.10, so that bed adds $279.90 to profit. A hypothetical 31st bed would 
add about $246.47, holding the other crops fixed. Mesclun also reaches a binding crop cap, with 
an additional bed worth less than an additional carrot bed under the same comparison.

  # Citation, _Workbook Evidence_
  - Tomatoes; Marginal-cost Schedules!B24:F25 for the bed counts, labor hours, marginal costs, and prices.
  - Carrots; Marginal-cost Schedules!I24:M25, I34:M34, and Optimization!B7:G9
  - Mesclun; Marginal-cost Schedules!P20:T21, P44:T44, and Optimization!B7:G9.
    
## 2) Which constraints bind, and what would relaxing one be worth?

At the best mix of 10 tomato, 20 carrot, and 30 mesclun beds, the limits I’d focus on are the 
carrot and mesclun caps. The last carrot bed costs $1,688.95 and brings in $2,094. The last
mesclun bed costs $2,420.10 and brings in $2,700. Both still add to profit, so the caps are 
what keep me from planting more. The farm still has room for 10 more tomato beds under the tomato 
cap, 4 more beds overall, and 1,202.78 more hours of temporary labor. All three crops are above 
zero, and the plan uses whole beds. When the model is reoptimized with one cap raised at a time, 
one more carrot bed adds $352.49 in season profit, and one more mesclun bed adds $246.47. Based on 
those numbers, I’d look for more ground suitable for carrots first. I wouldn’t pay just to 
expand a limit I’m already below. I can check the limits in Optimization!C7:G16 and measure the 
profit gain by comparing Optimization!C13 before and after each change.

## 3) Does any marginal cost curve ever fall, and what would explain it?

Figure 2, labor-transition-marginal-cost.png, shows marginal cost dips in all three standalone 
crop schedules. It falls from $7,660.86 to $4,906.28 between tomato beds 5 and 6, 
from $2,552.10 to $1,589.14 between carrot beds 16 and 18, and from $2,988.40 to $1,983.96 
between mesclun beds 13 and 15. The tomato schedule makes the reason especially clear. The 
sixth bed requires about 232 additional labor hours, up from 198 for the fifth bed. By then,
the farm has used the owner’s 720 field hours, so all of the sixth bed’s additional hours are 
priced at the $17.36 temporary rate, down from $34.72 for owner labor. Diminishing returns 
continue to increase the work required per added bed, but the lower hourly rate temporarily 
outweighs that increase. Marginal cost measures the dollar cost of the next bed, which depends 
on both the labor required and the rate paid for that labor.

![Figure 2. Marginal cost and the transition to temporary labor by crop](figures/labor-transition-marginal-cost.png)

  # Citation - Workbook evidence: 
  - Marginal-cost Schedules!B18:F20 (tomatoes), I30:M32 (carrots), and P27:T29 (mesclun).
  - See Inputs!C26 for owner field capacity and Inputs!C37:C38 for the hourly rates.

## 4) Would each crop make money on its own, and does that matter?

If I planted just one crop, only tomatoes would cover the full $20,000 fixed cost. 
The best tomato-only plan earns $6,173 on 10 tomatoes, while carrots lose $16,489 on 
20 carrot beds and mesclun loses $11,922 on 30 mesclun beds. 
I’d still plant all three because carrots and mesclun sell for more than their average 
variable cost, so they help cover a bill the farm already owes. I compare price with 
average total cost to see if a crop makes money on its own, price with average variable cost 
to see if it helps cover fixed costs, and price with marginal cost to decide if one more bed 
is worth planting. The optimal mixed plan still plants all three. At their standalone caps, 
carrots sell for $2,094 per bed against $1,918.45 in average variable cost, and mesclun sells 
for $2,700 against $2,430.74.

The three comparisons answer different decisions: price versus average total cost tells me whether 
a crop makes a profit on its own, price versus average variable cost tells me whether producing 
contributes toward fixed costs, and price versus marginal cost tells me whether the next feasible
bed adds to profit. For that last decision, I count the extra fertilizer and labor the bed 
requires. The season fixed cost stays the same.

  # Citation - Workbook evidence: 
 - Marginal-cost Schedules!B24:F24, I34:M34, and P44:T44.

## Final Analysis

I originally predicted 20 tomato, 14 carrot, and 30 mesclun beds because I gave too much weight
to how much tomatoes bring in per bed. That mix fit all 64 beds, but it needed 14,662.63 labor 
hours when I only had 6,480. The model’s best feasible mix was 10 tomato, 20 carrot, and 30 mesclun
beds, with $42,761.66 in season profit. What I got wrong was assuming the higher tomato price 
would keep making up for the added labor. By the 11th bed, the extra cost already outweighed 
what that bed would bring in. I’d make the decision one bed at a time, looking at what it adds 
to profit and whether the farm can actually support it.
(Dashboard!C8:D15, Optimization!E16, and Marginal-cost Schedules!B24:F25)

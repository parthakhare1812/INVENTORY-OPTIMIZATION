# Inventory Optimisation Project — Final Management Review

**Portfolio simulation | E-commerce fulfilment scenario | Final release date: 27 December 2026**

## Executive summary

This four-phase Inventory Optimisation project converts the preceding synthetic demand-forecasting work into SKU-level inventory controls, economic order quantities, service-level alternatives, replenishment actions and a management implementation plan.

The model covers three SKUs: Wireless Earbuds (A-X), USB-C Fast Charger (B-X) and Stainless Steel Bottle (C-Y). All demand observations, stock records, lead times, costs, supplier terms and shortage penalties are synthetic or analyst assumptions. The project is an independent portfolio simulation; it does not use Amazon internal information and is not approved for live purchase orders.

### Management decision

Two service-policy alternatives are retained rather than forcing a single unapproved risk preference:

- **Cost-minimum eligible policy: 95% / 95% / 95% CSL** for Earbuds / Charger / Bottle. Under the current Phase 3 assumptions and the inherited 95% floor, this is the lowest-cost eligible service-policy combination. Its modelled annual cost is **22,245.55 CU**.
- **Risk-adjusted overlay: 98% / 95% / 95% CSL**. This raises protection for A-X Earbuds. Its Phase 3 service-policy cost is **22,404.37 CU**, an incremental **158.82 CU/year (0.71%)** versus the uniform 95% option. It is a management risk preference, not the model's cost minimum.

For the separate supplier-speed analysis, **Balanced (2 weeks, 95% CSL)** is the lowest-cost supplier tier that meets the inherited 95% minimum. Standard is cheaper but targets only 90% CSL and is therefore ineligible under that constraint. Expedited targets 98% CSL but carries the highest modelled relevant cost.

### Current replenishment actions

At the current simulated inventory position and Balanced two-week reorder points:

| SKU | Inventory position | ROP at 95% CSL | ROP at risk-adjusted CSL | Current action |
|---|---:|---:|---:|---|
| Wireless Earbuds | 410 | 452.87 | 466.84 | Reorder |
| USB-C Fast Charger | 560 | 578.11 | 578.11 | Reorder |
| Stainless Steel Bottle | 620 | 317.09 | 317.09 | No order |

Under the main **MOQ-as-order-multiple** interpretation, the indicated order lots are 600 Earbuds and 1,200 Chargers; no Bottle order is indicated. If supplier MOQ is only a minimum quantity, the alternative theoretical lots are 533 Earbuds, 1,139 Chargers and 770 Bottles. Supplier terms must be confirmed before operational use.

## 1. Project scope and data basis

The project reuses the previous E-commerce Demand Forecasting simulation and adds four dedicated inventory-optimisation phases:

1. Inventory baseline and ABC-XYZ segmentation.
2. EOQ, MOQ and order-quantity optimisation.
3. Service-level and safety-stock optimisation.
4. Final inventory-policy comparison, action plan and release audit.

The inherited demand history contains 52 weekly synthetic observations for each of three SKUs (156 SKU-week records total). Historical portfolio demand is 29,302 units. The forecasting work selected MA4 for Earbuds and Charger and WMA4 for Bottle based on the recent eight-week holdout; average SKU-level holdout MAPE was approximately 8.81%. The holdout Weeks 45-52 are also included in the expanding backtest Weeks 9-52, so the two evaluations are not independent tests.

All costs are expressed in **CU (unspecified cost units)** because the source model does not identify a currency. Do not relabel CU as INR or USD.

## 2. ABC-XYZ and SKU control priorities

| SKU | Product | Annual usage value (CU) | Share | Demand CV | Class | Control implication |
|---|---|---:|---:|---:|---|---|
| SKU-EB01 | Wireless Earbuds | 226,897.63 | 59.64% | 12.16% | A-X | Highest usage-value exposure; continuous review and tight exception control. |
| SKU-CH03 | USB-C Fast Charger | 94,420.52 | 24.82% | 10.03% | B-X | Predictable demand; routine two-week review. |
| SKU-BT02 | Stainless Steel Bottle | 59,107.64 | 15.54% | 22.12% | C-Y | Lowest usage-value share but highest relative variability; keep a demand-trend alert. |

The classification follows the stated project thresholds: ABC cumulative usage-value cut-offs of 80% / 95%, and XYZ demand-CV boundaries of 15% / 25%. These are analyst-selected thresholds rather than a company policy.

The Bottle's average weekly demand increased from approximately 104.5 units in the first half of the synthetic history to 153.9 in the second half (+47.3%). This is a descriptive level change, not proof of seasonality or a causal driver. The C-Y classification therefore warrants a trend alert rather than automatic relaxation of service protection.

## 3. EOQ and MOQ findings

The continuous economic order quantity uses:

`EOQ = SQRT((2 x annual demand x ordering cost per PO) / annual holding cost per unit)`

Inputs include a 250 CU per PO ordering-cost assumption and annual holding costs of 18.20 CU per Earbud, 5.20 CU per Charger and 6.24 CU per Bottle. MOQ values are 100, 150 and 200 units respectively.

| SKU | Continuous EOQ | MOQ-multiple lot | MOQ-minimum-only lot |
|---|---:|---:|---:|
| Wireless Earbuds | 532 | 600 | 533 |
| USB-C Fast Charger | 1,139 | 1,200 | 1,139 |
| Stainless Steel Bottle | 769 | 800 | 770 |

The source field is labelled MOQ (units), but no supplier contract is available to establish whether it is a required order multiple or simply a minimum. The main case retains the MOQ-multiple interpretation used in the preceding plan; the minimum-only alternative is shown explicitly.

EOQ determines the order lot; the reorder point determines when to place the order. The two decisions must not be conflated.

## 4. Service-level and safety-stock alternatives

Safety stock is calculated using a normal approximation:

`Lead-time demand SD = weekly forecast-error SD x SQRT(lead time)`

`Safety stock = Z factor x lead-time demand SD`

`Reorder point = mean lead-time demand + safety stock`

The method assumes approximately normal, independent and stable weekly forecast errors and fixed lead time. CSL is a cycle-service probability, not a fill-rate target.

| SKU | Class | Safety stock at 95% | ROP at 95% | Safety stock at proposed CSL | Proposed CSL | Proposed ROP |
|---|---|---:|---:|---:|---:|---:|
| Wireless Earbuds | A-X | 56.19 | 452.87 | 70.16 | 98% | 466.84 |
| USB-C Fast Charger | B-X | 59.31 | 578.11 | 59.31 | 95% | 578.11 |
| Stainless Steel Bottle | C-Y | 32.92 | 317.09 | 32.92 | 95% | 317.09 |

At current assumed shortage penalties, the cost curve selects 95% as the lowest-cost eligible service target for all three SKUs. The A-X move to 98% is retained as an optional risk overlay because Earbuds represent 59.64% of annual usage value and carry the highest assumed shortage penalty. The additional modelled cost is 158.82 CU per year within the Phase 3 cost scope.

## 5. Supplier speed and relevant-cost comparison

The supplier scenarios are normalised across all three SKUs:

| Supplier policy | Lead time | Target CSL | Annual relevant cost (CU) | Meets 95% floor? |
|---|---:|---:|---:|---|
| Standard | 3 weeks | 90% | 8,913.67 | No |
| Balanced | 2 weeks | 95% | 15,953.29 | Yes |
| Expedited | 1 week | 98% | 26,915.45 | Yes |

Standard is the unconstrained economic minimum in this scenario, but it does not meet the inherited 95% service floor. Balanced is therefore the lowest-cost eligible option. Expedited should be considered only if verified shortage costs, customer commitments or supplier performance justify the premium.

**Important cost-scope control:** the Phase 3 service-policy comparison includes EOQ relevant cost, safety-stock carrying cost and expected shortage cost. The separate Phase 4 supplier-speed comparison uses holding cost, expedite premium and expected shortage cost; PO administration and in-transit pipeline carrying are set to zero, and procurement spend is excluded as invariant. These different cost scopes must not be added together or directly compared as if they were one fully loaded total-cost model.

## 6. Management control policy and next actions

| Priority | Action | Owner | Gate |
|---|---|---|---|
| Critical | Replace synthetic demand with actual SKU-level orders, shipments, returns and stockout/lost-sales data. | Demand Planning | Before pilot |
| Critical | Reconcile timestamped on-hand, allocations, purchase orders, backorders and in-transit stock by location. | Inventory Control | Before each order run |
| Critical | Confirm contractual and observed lead-time distributions, particularly the Bottle. | Procurement | Before policy approval |
| High | Confirm MOQ as minimum-only or order multiple, plus pack-size and case-pack rules. | Procurement | Before first PO |
| Critical | Replace CU assumptions with approved currency and Finance/Procurement cost inputs; include PO and pipeline costs where applicable. | Finance + Procurement | Before business case |
| High | Approve SKU-specific CSL targets based on actual customer promise, product criticality and shortage economics. | Supply Chain Leadership | Before pilot |
| High | Run an untouched future forecast test and monitor bias, WAPE/MAPE, MAE and RMSE. | Demand Planning / Analytics | Before production forecast |
| Medium | Apply differentiated review cadence and trend alerts, especially for the C-Y Bottle. | Inventory Control | Ongoing |
| High | Run a limited pilot and compare actual service, inventory days and cost before scale-up. | Supply Chain Operations | After gates |
| Medium | Assign a workbook owner, version assumptions and retain monthly model snapshots. | Supply Chain Analytics | Monthly |

## 7. Final release audit and limitations

The cumulative workbook contains **50 worksheets**: all 46 Phase 3 worksheets are retained and four Phase 4 management-release sheets are added. The four new sheets are:

- `IO P4 Executive Summary`
- `IO P4 Policy Compare`
- `IO P4 Action Plan`
- `IO P4 Release Audit`

The exported workbook was reopened and the formula-error scan returned zero detected matches. Previous Phase 1-3 packages are preserved in the final release chain.

The analysis remains subject to these material limitations:

- All demand, inventory, holding cost, ordering cost, supplier terms, expedite premiums and shortage penalties are synthetic / analyst assumptions.
- The Bottle lead-time input is inconsistent across the inherited source and normalised supplier scenario: a prior base assumption is one week while the Balanced scenario uses two weeks. This requires supplier confirmation.
- MOQ interpretation is unconfirmed.
- Currency is unspecified CU.
- Weekly forecast errors are modelled as independent and approximately normal; actual lead-time demand may be skewed, lumpy or autocorrelated.
- The recent eight-week holdout overlaps the longer expanding backtest; a future untouched test is still needed.
- Order administration and pipeline carrying costs are set to zero in the Phase 4 supplier-speed model, and procurement spend is treated as invariant.
- No realised fill rate, cycle service, OTIF, stockout rate, or financial savings can be claimed from this simulation.

## Final disposition

**Portfolio project: Complete with limitations.**

The project demonstrates ABC-XYZ segmentation, EOQ and MOQ reasoning, SKU-specific service-level analysis, reorder-point and replenishment decisions, supplier cost-speed trade-offs, dashboarding, and management action planning.

**Operational deployment: Not approved.** Do not place live purchase orders from this model. Actual demand, inventory, lead-time, supplier, cost and service-target evidence must be validated and approved before implementation.

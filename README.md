# Inventory Order Quantity with Monte Carlo Simulation

**Found the order quantity that maximizes profit for a furniture retailer facing uncertain demand, stockouts, refunds and markdowns.**

Team project for MGT 239, UC Riverside. Built in Excel.

---

## Problem

FurniFlex Inc., a furniture retailer selling office, dining and lounge chairs, kept swinging between stockouts (lost sales, unhappy customers) and overstock (markdowns, storage costs). **What order quantity per sales period maximizes profit while keeping stockouts and refunds low?**

## Approach

A Monte Carlo simulation with stochastic demand and price-uncertainty models, run across a range of order quantities. For each one it measured:

- expected profit
- stockout probability and the resulting customer defection
- refund rates from quality issues and late deliveries
- markdown losses from overstock

## Results

- **Best order quantity: 1,500 to 2,000 chairs per sales period.**
- **Profit peaks at about $125,000 per period** in that range.
- Ordering less raises stockouts and customer defection; ordering more drives markdown losses.

**Recommendations:** set a standing order of 1,500 to 2,000 chairs, adjust by plus or minus 10% based on real-time sales, track supplier performance, and move to data-driven demand forecasting.

## Files

| File | What it is |
|---|---|
| `complex solution of final project.xlsx` | Simulation model |
| `FurniFlex Inc - final report.docx` | Final report |
| `MGT 239 project proposal.docx` | Project proposal |

## Skills

Monte Carlo simulation · Stochastic demand modeling · Inventory optimization · Risk analysis · Excel

# Requesting Additional FBA Capacity

A practical reference for GFI Studios on how Amazon's FBA capacity system works
and how to request more storage space when we need it.

> **Note on figures:** Fee amounts, credit rates, and thresholds below reflect
> Amazon's published system as of 2026 and are consistent across multiple
> sources, but Amazon adjusts them over time. Always confirm the live numbers in
> **Seller Central → Inventory → Capacity Monitor** before acting.

---

## 1. The system in one paragraph

Amazon governs how much inventory we can send to FBA with **monthly capacity
limits**, set separately for each storage type (standard-size, oversized,
apparel, footwear). These limits replaced the older weekly restock limits and
quarterly storage-volume limits. Your base limit is calculated automatically.
When that base limit isn't enough, the **Capacity Manager** lets you *request*
more space by bidding a reservation fee — and that fee is usually refunded
through performance credits as your inventory sells.

Two tools do the work:

| Tool | What it does | Where |
| --- | --- | --- |
| **Capacity Monitor** | Shows your current limit, how much you've used, and estimated limits for the next ~3 months | Inventory → Capacity Monitor |
| **Capacity Manager** | Where you request additional capacity by bidding a reservation fee | Inventory → Capacity Monitor → Capacity Manager |

---

## 2. What sets our base capacity limit

Amazon calculates the base limit from:

- **Sales history** — volume and velocity of our products
- **IPI score** (Inventory Performance Index) — our inventory-health grade
- **Product category / storage type**
- **Available fulfillment-center space**

The single biggest lever we control is the **IPI score**.

### IPI score thresholds (2026)

| IPI score | What it means |
| --- | --- |
| Below **400** | Below threshold — storage limits and restock restrictions apply |
| **400–499** | Meets minimum, but capacity is constrained |
| **500–800** | Healthy zone — full FBA benefits, no capacity penalties |
| **Above 800** | Top tier — may unlock unlimited storage during peak periods (Q4, Prime Day) |

IPI is driven by four inputs: excess-inventory %, sell-through rate,
stranded-inventory %, and in-stock rate for replenishable ASINs. Improving these
raises the base limit **organically** — no reservation fee required — so it's the
cheapest way to gain capacity.

---

## 3. How to request additional capacity (Capacity Manager)

When the base limit is too low for a restock — e.g. building inventory ahead of
peak HVAC season — request more through Capacity Manager:

1. Go to **Inventory → Capacity Monitor → Capacity Manager**.
2. Click **Create new request**.
3. Choose the **storage type** and **time period** you need extra space for.
4. Enter the **volume** you want, in **cubic feet**.
5. Enter the **maximum reservation fee per cubic foot** you're willing to pay
   (this is your bid).
6. Submit.

### How much you can request

Up to **20% of your initial limit, or 2,000 cubic feet — whichever is greater**,
for a given storage type.

### How Amazon decides (the bid mechanism)

- Amazon evaluates requests roughly **every 3–4 days**.
- Requests are ranked by **reservation fee per cubic foot, highest first**, and
  granted until available capacity runs out.
- It's a **uniform-price auction**: every approved seller pays the **lowest
  accepted bid**, not their own bid. Bidding higher improves your odds of
  winning space but you won't overpay relative to the clearing price.
- Approval is based on **sales history and IPI score** in addition to your bid.

### Timeline

Approved capacity is typically granted within **48–72 hours** of the request and
shows up immediately in the Capacity Monitor. New space is available for creating
shipments right away.

---

## 4. Reservation fees and performance credits (why it's usually "free")

The reservation fee is not a sunk cost if the inventory sells:

- You earn **performance credits of $0.15 for every $1 of FBA sales** generated
  using the additional capacity.
- Credits can offset **up to 100% of the reservation fee**.
- **Bottom line:** if the extra inventory sells through, the added capacity
  effectively costs nothing. The reservation fee is really a hedge against
  reserving space you don't use.

**Sell-through is the whole game.** Only request extra capacity for inventory you
expect to move within the period. Reserving space for slow movers means paying
the reservation fee without earning back offsetting credits.

---

## 5. Overage fees — the reason limits matter

If stored inventory exceeds your capacity limit, Amazon charges an **overage fee
per cubic foot** on the excess, on top of normal storage fees. Requesting
capacity *before* a big shipment is far cheaper than blowing past the limit and
paying overages. Confirm the current overage rate in Seller Central.

---

## 6. Playbook for GFI Studios

1. **Watch the Capacity Monitor** — check current utilization and the next-3-month
   estimates before every large restock (especially ahead of peak cooling/heating
   season).
2. **Protect the IPI score first** — clear excess and stranded inventory, keep
   fast movers in stock, and liquidate dead stock. A higher IPI raises the base
   limit for free and improves request-approval odds.
3. **Request early** — submit Capacity Manager requests well ahead of when you
   need the space, given the 3–4 day evaluation cadence and 48–72h grant window.
4. **Bid sensibly** — you pay the lowest accepted bid, so bidding your true max
   protects your odds without risking an inflated cost.
5. **Only reserve space you'll sell through** — performance credits refund the fee
   only when the inventory moves.
6. **Never rely on overages** — the overage fee is punitive; a reservation is the
   controlled, credit-refundable path.

---

## Sources

- [Amazon Seller Central — Capacity Manager (help hub)](https://sellercentral.amazon.com/help/hub/reference/external/GM6SJGQDA625AUCJ?locale=en-US)
- [Amazon Seller Central — FBA capacity limits (help hub)](https://sellercentral.amazon.com/help/hub/reference/external/GAFNWEYTJUV2GBFC?locale=en-US)
- [Amazon — New streamlined FBA capacity management system (announcement)](https://sell.amazon.com/blog/announcements/fba-capacity)
- [Envision Horizons — How to Use the FBA Capacity Manager](https://www.envisionhorizons.com/fba-capacity-limits-how-to-use-the-fba-capacity-manager/)
- [ClearAds — FBA Capacity Manager: Bid For Higher Inventory Limits](https://clearadsagency.com/fba-capacity-manager-bid-for-higher-inventory-limits/)
- [SellerLegend — FBA Capacity Limits: How to Plan, Request More Space, and Avoid Overage Fees](https://sellerlegend.com/blog/index.php/2025/09/15/fba-capacity-limits-in-2025-how-to-plan-request-more-space-and-avoid-overage-fees/)
- [Seller Labs — Amazon IPI Score 2026](https://www.sellerlabs.com/blog/amazon-ipi-score-2026/)
- [amzprep — Amazon FBA Capacity Limits Guide for Sellers in 2026](https://amzprep.com/amazon-fba-capacity-cut-seller-guide/)

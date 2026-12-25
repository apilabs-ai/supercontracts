---
name: sales-and-reconciliation-guide
description: Help an AI agent interpret regional sales summaries and Stripe-to-QuickBooks reconciliation findings from this project's contracts.
---

# Sales and reconciliation guide

Use this guidance when helping someone understand results from either contract in this project. The contracts are independent.

## Regional sales summary

The sales contract groups source rows by `region`, counts rows as `orders`, and sums `amount` as `total_amount`. It orders regions by total amount and returns at most 100 rows.

- Describe `orders` as a row count unless the source data confirms one row per order.
- Check the source data's currency, time range, refunds, and region definitions before comparing revenue across regions.
- Treat an empty result as no returned rows, not proof that no sales occurred.

## Stripe and QuickBooks reconciliation

The reconciliation contract looks for Stripe transactions missing from QuickBooks, gross amount mismatches, fee amount mismatches, and a combined list of differences. It reads transaction and ledger files; it does not post or correct ledger entries.

- Use transaction IDs to investigate missing entries and fee differences. The gross mismatch step joins by `order_id`, so repeated order IDs can produce misleading pairs.
- Compare currency, transaction status, posting date, refunds, and processing lag before calling a difference an accounting error.
- The combined result labels every matched-row difference as `value mismatch`; inspect the gross, fee, net, and status columns to find the actual difference.
- Each query returns at most 100 rows. Do not describe the returned rows as a complete reconciliation when the source may have more matches.
- SQL comparisons with `<>` can miss differences involving null values. Call out that limitation when interpreting a clean result.

## Reporting findings

State which contract and source data the finding came from. Separate observed rows from possible explanations. Give concrete follow-up checks, and avoid claiming that a financial discrepancy is resolved until the underlying records are verified.

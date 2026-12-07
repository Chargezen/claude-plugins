---
name: partner-profile
description: A read-only deep dive on one Spark! partner in Chargezen — their status, tracked links and discount codes with the commission on each, clicks, orders, sales and commission to date, recent credited orders, refunds and clawbacks, and their payouts — as a plain summary of the record. It reports what the record holds; it doesn't rate the partner or recommend a decision about them. Use when they ask what a particular creator's or affiliate's record shows, or before a call with a partner.
argument-hint: "<partner name or email>"
---

# Partner profile

Partner: $ARGUMENTS

Follow the `chargezen` skill for how to reach the tools. **Use only reads.**

## 1. Gather

1. `chargezen.admin_spark_partners.list.v1` with `query`. If several match, ask which one.
2. `chargezen.admin_spark_partners.get.v1` with their `record_id`: membership status, links (each with destination and commission profile), lifetime clicks, unique clicks, QR scans, orders, sales and commission, refund totals and clawbacks (`refund_clawback_open`, `negative_balance`), and payouts.
3. `chargezen.admin_spark_referred_orders.list.v1` with `partner_id` for the last 90 days (every page): orders and commission by month, refunds, disputed or revoked commission.
4. For each commission profile on their links, `chargezen.admin_spark_commission_profiles.get.v1`: rate and customer discount.
5. `chargezen.admin_spark_partner_payouts.list.v1` with `partner_id`: what's been paid, what's waiting.

Lifetime commission leaves out revoked orders; lifetime order counts and sales keep them. Everything is for this workspace only, even if the creator works with other brands.

## 2. Report

- **One-line summary of the record:** e.g. "34 orders in the last 90 days, 12 in the 90 before, earning 15% on a tracked link."
- **Numbers:** orders and sales by month for the last three months; clicks to orders (orders ÷ unique clicks) for their lifetime, as a rough conversion.
- **Links and rates:** each link or code, its commission and customer discount.
- **Money:** paid to date, waiting, and any open clawback they'll owe from refunds.
- **Status and set-up:** their membership status, and any link with no commission profile.

Report the figures as the record holds them. Don't score or label the partner, compare them with other partners, or recommend approving, suspending or changing their rate: that decision is the merchant's. If they ask where such a change is made, it is the Spark! admin's **Partner detail** page (`chargezen.admin_spark_partner_app.guide.v1` with `partner_detail`); say where, never that you'll do it.

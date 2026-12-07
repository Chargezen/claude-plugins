---
name: creator-review
description: Read-only review of the merchant's Spark! creator and affiliate program in Chargezen — the sales credited to partners, what's owed, whether the balance covers it, refunds that clawed back commission, and how many applications are waiting — with clear next steps for the program. It reports the program's figures; it doesn't rank or rate creators. Use when they ask what partners sold, what they owe creators, whether payouts are covered, or how the partner program is doing.
argument-hint: "[days, default 30]"
---

# Creator review

Period: the last $ARGUMENTS days (30 if no number was given).

Follow the `chargezen` skill for how to reach the tools. **Use only reads**; Spark!'s tools here don't change anything. Payouts, approvals and commission changes happen in Chargezen; point the person there.

## Gather

1. **Partners:** `chargezen.admin_spark_partners.list.v1` with `status: "active"`, and again with `status: "pending"` for applications waiting on them.
2. **Sales credited to partners:** `chargezen.admin_spark_referred_orders.list.v1` with `from` and `to` set to the period, reading every page (`pagination.total_pages`). Total each partner's credited orders and earnings in the period, and note orders with a refund impact or a `revoked` or `in_dispute` commission.
3. **Money:** `chargezen.admin_spark_partner_finance.get_balance.v1`: available balance, pending deposits, net pending commissions and committed payouts. Pending deposits aren't available yet.
4. **Payouts:** `chargezen.admin_spark_partner_payouts.list.v1` for recent and upcoming payouts.
5. **Rates, if they ask about them:** `chargezen.admin_spark_commission_profiles.list.v1` and `chargezen.admin_spark_commission_profiles.get.v1` for the program's commission terms.

Amounts are in the workspace's currency. Attribution here is Chargezen's record of credited orders, not live Shopify payment state; say so if someone asks about a specific payment.

## Report

Lead with three lines:

- **Sales:** the orders and sales credited to partners in the period, the commission they earned, and how many partners had a credited order.
- **Money:** whether the available balance covers net pending commissions plus committed payouts, and by how much it's short or over.
- **Needs you:** how many applications are pending, and the period's disputed or revoked commission and refunds that took commission back, as totals.

Then, if they want the detail, a table of the period's credited orders by partner (name, credited orders, earned, commission status) in name order, as the records hold them, and one or two suggestions for the program grounded in the numbers, such as a deposit before the next payout. Don't rank or rate partners, or recommend approving, suspending or changing the rate of a named partner. End by offering the next read they might want.

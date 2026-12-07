---
name: partner-health
description: A read-only health check of the Spark! partner program in Chargezen as a whole — how many applications are waiting, how many active partners made no sales or went quiet, the program's refunded, disputed and revoked commission, links with no commission, and settings worth a second look (approval, attribution window, self-referrals, minimum payout, default commission) — ending with the program fixes that matter most and where to make them. It reports program totals and set-up; it doesn't rate, rank or single out a partner. Use for a program audit, or when they ask how much of the program is inactive or whether its settings look right.
argument-hint: "[days, default 90]"
---

# Partner program health

Window: the last $ARGUMENTS days (90 if no number was given).

Follow the `chargezen` skill for how to reach the tools. **Use only reads.**

## 1. Gather

1. `chargezen.admin_spark_partners.list.v1` for each status: `pending`, `active`, `suspended`. Note how long pending applications have waited (`joined_at`).
2. `chargezen.admin_spark_referred_orders.list.v1` for the window, every page. For the program: orders, sales, commission, refunded orders, and `in_dispute` or `revoked` commission; and how many active partners had a credited order in the window and in its last 30 days.
3. `chargezen.admin_spark_partner_settings.get.v1`: auto-approval, default commission, minimum payout and frequency, attribution window (`cookie_duration_days`), self-referrals, tax info.

Report counts and program totals. Don't score or rank partners, and don't mark a partner as a problem or suggest approving, suspending or changing the rate of a named partner: those decisions are the merchant's, made from the partner's own record.

## 2. What to report

- **Waiting on you:** how many applications are pending and how long the oldest has waited (unless auto-approval is on).
- **No sales:** how many active partners had no credited order in the window.
- **Gone quiet:** how many had sales earlier in the window and none in the last 30 days.
- **Refunds and disputes:** the program's refunded share of credited orders, and its disputed and revoked commission, as totals.
- **Set-up gaps:** links with no commission profile, no default profile, no saved settings at all.
- **Settings to question:** self-referrals allowed, a very short or very long attribution window, no minimum payout, tax info not required if they pay partners who need tax forms.

## 3. Report

Lead with the three fixes that matter most, each one line with the number behind it. Then one line each for the other findings, and a count of partners by status.

All changes are made in the Spark! admin: applications on **Partner detail**, rates on **Commission Profiles**, the rest on **Settings**. Use `chargezen.admin_spark_partner_app.guide.v1` for the exact page and controls. If the person asks about one partner by name, offer `/partner-profile` for that partner's record.

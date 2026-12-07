# Chargezen for Claude

Run your online brand, DTC Shopify store, blog or med spa from Claude with Chargezen: Concierge, Subscriptions, CheckoutOS, SmartyTap and Spark! through one connection, plus skills that do whole jobs the safe way.

## Requirements

- A Chargezen workspace (new? Claude can start your signup when you connect)
- A Chargezen teammate role for the products you want Claude to use

## Install

```
/plugin marketplace add chargezen/claude-plugins
/plugin install chargezen@chargezen
```

Then run `/mcp`, choose `chargezen` and sign in. You'll sign in to Chargezen, pick your workspaces and approve what Claude may do. To disconnect, remove it in Claude, or in Chargezen open **Settings → Connected AI assistants**. Full guide: https://chargezen.com/mcp

## What's included

| Part | What it does |
|---|---|
| `chargezen` MCP server | Connects to `https://mcp.chargezen.com/mcp`, every Chargezen product |
| `chargezen` skill | Teaches Claude how to reach the tools, the safe order for changes (read → draft → preview → go live) and the rules it never breaks |
| `/weekly-brief [days]` | Read-only: shipping, best sellers and stock, subscriptions, customers waiting, campaigns and creator commissions, then the three things that need you |
| `/inbox-triage [count]` | Works through customers waiting on a reply, oldest first: checks their real order and subscription, drafts a reply for you to approve, then sends, assigns, tags or closes |
| `/campaign <brief>` | Builds an email, text or WhatsApp campaign as a draft from a short brief, fixes what Review flags, counts who gets it and what texts cost, sends you a test, and launches when you say so |
| `/win-back [offer]` | Sizes what cancellations cost you, then builds a flow that starts when a subscription is canceled: an email, then a text, with your offer, stopping for anyone who comes back |
| `/payment-recovery` | Builds a flow for failed renewal payments: a kind email and text with a secure link to update the card, plus an alert to your team when retries run out |
| `/subscribe-and-save <product>` | Sets up delivery options and a subscriber discount for a product, shows you exactly what shoppers will see, and creates it in Shopify on your OK |
| `/loyalty-review` | Reviews how customers earn and redeem points, tiers, referrals and rewards emails against real activity, recommends up to three changes and makes the ones you approve |
| `/creator-review [days]` | Read-only: the sales credited to your creators, what you owe them, whether your balance covers it, refunds that took commission back, and applications waiting on you |
| `/subscription-help <customer> [request]` | Any request about one customer's subscription: skip, pause, resume, reschedule, frequency, quantity, swap, address, discount, card link or cancel. Shows what changes and what the customer is told, then acts on your OK |
| `/next-order <customer>` | Shows what their upcoming orders hold and changes the next one only: an item's quantity, a one-time add-on, a skipped order brought back, or shipping it now |
| `/new-subscription <customer> <product>` | Starts a subscription on the customer's saved card from a priced plan, with quantity, first billing date and an optional discount, after you confirm the summary |
| `/cancellations [days]` | Read-only: who canceled and what it cost, the customers worth a personal note, the reasons they gave, and what to do next |
| `/renewals [days]` | Read-only: orders renewing in the coming days with a packing list, recurring revenue and stock warnings |
| `/product-swap <old> [new]` | Moves every active subscriber of a product onto a replacement after you approve the batch, skipping and reporting any that can't be swapped |
| `/plan-audit` | Read-only review of every subscription plan: options, discounts, where it shows and which products carry it, with the gaps worth fixing |
| `/invoice <customer or order>` | Finds an invoice, gets its PDF, or emails it to an address you approve, creating it if the order has none |
| `/points <customer>` | Looks up a customer's points, tier and rewards, and adds, deducts, redeems or undoes points on your OK |
| `/checkout-upsell <offer>` | Adds a product upsell inside checkout: products, discount, who sees it and the layout, live on your OK |
| `/post-purchase <offer>` | Builds a one-click offer or a funnel of up to three steps after payment, checks who it shows to against a real order, then publishes or schedules it |
| `/volume-discount <deal>` | Quantity breaks, automatic product, order or shipping discounts, subscriber-only deals and campaign-link discounts, with the price math shown first |
| `/bundle <bundle>` | Bundles and kits: a bundle product that ships as its parts, or parts merged into one bundle line at a bundle price |
| `/checkout-rules <what to stop>` | Blocks checkouts that would cause trouble: products or subscriptions shipping where they can't, overweight orders, label-breaking addresses, blocked customers |
| `/trust-badges` | Adds secure-payment, shipping and returns badges to checkout, only promising what your store offers |
| `/thank-you-page` | A message after purchase for some or all orders, and an address check that catches typos before they ship |
| `/checkout-widgets <widget>` | Reviews, a rewards progress bar, live chat, gift-message checkboxes, an image banner or a subscribe-and-save upgrade in checkout |
| `/checkout-branding` | Matches checkout to your brand: colors, buttons, fonts, corners and logo, tried on a draft first (Shopify Plus) |
| `/gift-card-design` | Designs your gift card and its purchase form from a template or a copy |
| `/upsell-experiment <offer>` | Sets up an A/B test on one offer |
| `/checkout-audit [days]` | Read-only audit of your checkout with a ranked list of fixes |
| `/welcome-series [list]` | Builds a welcome flow for new email and text subscribers: a first message right away, a follow-up a few days later, leaving out people you imported |
| `/abandoned-cart [checkout, cart or browse]` | Builds abandoned checkout, abandoned cart or browse abandonment flows: an email, then a text, with their items and a link back, stopping when they order |
| `/back-in-stock` | Builds a flow that emails and texts each shopper who asked about a product the moment it's back |
| `/order-follow-up` | A thank-you after an order ships, then a review request or a quick rating by text, with a different path for first-time customers if you like |
| `/order-tag-flow <tag> <action>` | Runs when an order gets a tag in Shopify: message the customer, alert your team, hold the order from shipping or tag it again |
| `/birthday-flow` | A yearly birthday or join-date anniversary message, on the day or days before, and a survey to collect birthdays if you don't have them |
| `/flow-health` | Read-only check of every flow: what's on or off, broken emails and texts, unapproved WhatsApp templates, runs that stopped and why, overlaps and missing journeys, with a ranked list of fixes |
| `/segment <who>` | Builds, reads or changes a live audience (VIPs, lapsed buyers, unengaged, product buyers, survey answers), changing only the rule you ask for, counted with sample names before it's saved; lists who is in it now, shows how it grew and tags it |
| `/list-import <people>` | Imports subscribers with their consent and custom properties, reports who was added or skipped and why, handles single opt-ins and opt-outs (texts, WhatsApp and email), shows how a list grew and one person's timeline, sets custom properties and exports contacts to a file, counted first |
| `/klaviyo-import [list] [SmartyTap list]` | Brings a Klaviyo list or segment into a SmartyTap list straight from your connected Klaviyo account, with each person's consent as Klaviyo recorded it and every Klaviyo unsubscribe applied, sending nothing, then reports what was recorded and skipped |
| `/sender-setup` | Gets texting and email ready: texting set up from nothing (business details, a first toll-free number and its carrier verification, local-texting registration), numbers and countries, and your own email domain, footer, team sender and default sender, each bought or submitted only on your OK |
| `/whatsapp-template <message>` | Writes a WhatsApp marketing template, submits it to Meta on your OK, checks the answer and fixes a rejection |
| `/email-template` | Makes a reusable on-brand email template from a campaign that worked, a copy or a starter design; sends you a test of a template, renames or retires templates, keeps a shared footer in every campaign email and updates it in every email that uses it at once, and adds images from your site |
| `/translate-campaign <campaign> <language>` | Adds a version of a campaign message for customers whose profile language matches, written in that language and counted before launch |
| `/campaign-ab-test <campaign>` | Sets up a subject-line, content or send-time test on a campaign email, or two versions of a text, reads how each version is doing and picks the winner on your OK |
| `/campaign-results [days]` | Read-only review of recent campaigns: delivered, opened, clicked, unsubscribed, orders and revenue, channels compared, then three takeaways |
| `/marketing-report [days]` | Read-only: how email, text and WhatsApp did against the period before, the campaigns and flows behind it, and subscriber growth, text deliverability and plan usage on request |
| `/flow-results [days] [flow]` | Read-only: every flow's results for the period, then each step of the ones that matter for the same days to find the weakest email or text |
| `/event-metrics <question> [days]` | Read-only: one event your storefront recorded (placed orders, add-to-carts, product views) counted, counted by person or added up by day, split by currency or state, or for a segment's people |
| `/audience-cleanup` | Lists segments and lists with their sizes, deletes the ones you confirm by name (the people always stay), frees one a scheduled campaign still uses, takes people off a list, merges two profiles of the same person and deletes a contact you confirm |
| `/signup-form <form>` | Builds a popup, flyout, embedded or back-in-stock sign-up form with its list and offer as a draft, publishes it on your OK, reports how forms convert (all time) and turns one off |
| `/marketing-calendar [month]` | Plans a month of campaigns from past results and your launches and sales, then drafts each one on the campaign calendar for you to launch |
| `/survey <question>` | Builds a survey (how did you hear about us, NPS, feedback, birthdays) with an optional free gift, puts it live on your OK, sends it and reads the results |
| `/direct-message <who> <what>` | Writes one person a text or email from your number or mailbox, saving them as a contact if they're new, now or scheduled for later |
| `/manage-campaign <campaign> <change>` | Pauses, resumes, reschedules, fixes, stops, archives or deletes a scheduled or sending campaign, showing what will still go out |
| `/partner-report [month or days]` | A shareable monthly or period report: credited orders, sales and commission in total and by partner, compared with the period before, new partners, refunds and payouts made |
| `/payout-prep [partner]` | What each partner is owed, payouts waiting or failed, who's under the minimum, refund deductions, and whether your balance covers it, with where to mark payouts paid |
| `/commission-plans [profile or partner]` | Every commission profile's rate, customer discount, limits and schedule, who's on it and what it earned, with the gaps worth fixing |
| `/sale-credit <order, partner or date>` | Did this sale get credited? Which partner, by link or code, the commission, its status, refunds and payout, or the settings that explain a missing credit |
| `/partner-profile <partner>` | One partner in depth: links and rates, clicks, orders and sales by month, refunds and clawbacks, payouts, as the record holds them |
| `/partner-finance [month or days]` | Month-end reconciliation: deposits, payouts, fees and adjustments against the recorded balance, flagging anything that doesn't add up |
| `/partner-health [days]` | Program check in totals: applications waiting, how many partners made no sales or went quiet, refunds and disputes, set-up gaps and settings worth a second look |
| `/spark-help <question>` | How to do something in the Spark! admin, with the exact page and steps, using your real settings |
| `/failed-payments [retrying or ended]` | Whose renewal payment failed, why, when it's retried and what's at risk, then a secure card-update link to the customers you pick |
| `/bulk-change <who> <change>` | One change to many subscriptions: push back or skip a product's next orders, pause until a date, change frequency, apply a code or cancel, after one approval for the batch |
| `/subscriber-report [days]` | Read-only: active and paused subscribers, monthly recurring revenue, top products and frequencies, new versus canceled and failing payments |
| `/upsell-results [days]` | How every checkout and post-purchase offer, funnel and A/B test performed, then picks the winner and ends a finished test on your OK |
| `/checkout-chat [count]` | Answers shoppers chatting from checkout, quickest first, with drafts you approve before they're sent |
| `/order-status <order or customer>` | Answers "where is my order": live status, holds and tracking in plain words, and a reply for you to approve |
| `/customer-profile <customer>` | One customer on one page: orders, every conversation, what the team promised them, and their points |
| `/support-agent [channels]` | Sets up a customer-facing agent for chat, text, WhatsApp, email or phone: instructions, tools, channels, business hours and handoff alerts, saved as a draft and turned on when you say so |
| `/channel-setup [channels]` | Gets each way customers reach you ready and answered: storefront chat, texts, email, WhatsApp and phone, the agent that answers each, business hours and handoff alerts, and the steps that stay with you |
| `/chat-launcher [change]` | Designs the storefront chat launcher in your brand: teaser, greeting, shortcuts, FAQs, colors and position, saved as a draft and published on your OK |
| `/knowledge-setup [website]` | Loads what your agents know: reads your website, writes the FAQs and policies customers ask about from your real settings, publishes on your OK, and tidies stale entries |
| `/agent-tuning <agent>` | Reads what customers asked an agent and where it handed over, then improves its instructions, tools or reply style on your OK |
| `/agent-health` | Read-only check of every agent and channel: channels not ready or nobody answers, drafts never turned on, missing instructions or tools, no handoff alerts, customers waiting, with a ranked list of fixes |
| `/knowledge-gaps [days]` | Finds customer questions your knowledge doesn't answer, drafts the missing answers from real policies and past replies, saves them as drafts and publishes on your OK |
| `/customer-questions [days]` | Read-only: what customers wrote about this week, the main themes and complaints with example quotes, and what to fix |
| `/saved-reply-review` | Checks saved replies against your knowledge, shipping and loyalty settings, drafts corrected and missing replies, and saves, hides or deletes them on your OK |
| `/unshipped-orders [days]` | Read-only: orders that are late, on hold or rejected by the warehouse, by location, with delay notes to customers on your OK |
| `/stock-check [days]` | Read-only: best sellers, stock left across locations, days of cover and a suggested reorder quantity |
| `/shipping-setup [country]` | Read-only: where you ship, rates and free-shipping thresholds, checked against what customers ask and what your knowledge promises |

Claude asks before anything reaches your customers or changes your store.

## Try

- `/weekly-brief`
- `/win-back 20% off your next order`
- `/campaign Holiday bundle to the VIP list, Friday 9am`
- "Which orders from the last week haven't shipped?"
- "Skip Jane Cooper's next subscription order."

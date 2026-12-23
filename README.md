# Etsy Fee Calculator: Every Fee Etsy Takes, Worked Examples, and the Price to Charge for the Profit You Want

Most "Etsy fee calculator" results hand you a box, ask for a price, and spit out a number without telling you what went into it. That number is usually right and still useless, because the fee that decides whether a listing is worth selling — Offsite Ads — never shows up unless you know to look for it.

This page gives you the full math instead. Every US fee, the formulas behind them, worked examples at real prices, the country-by-country differences (the UK version of your bill looks nothing like the US one), and the formula for working backward to the price you should actually charge. Everything here was checked against Etsy's own Fees & Payments Policy in December 2026. And because a calculator can only tell you what Etsy keeps — not whether anyone will pay your price — I'll show you the research tool I use for the other half of that problem.

## The three fees on every US sale

For a US shop paid through Etsy Payments, almost every sale carries three charges:

- **Listing fee: $0.20** per listing, charged whether or not the item sells. A listing runs four months, then renews for another $0.20. If a buyer orders three quantities from one listing, each extra quantity costs another $0.20.
- **Transaction fee: 6.5%** of the item price plus the shipping and gift wrap you charge. Personalization charges count as part of the item price. For US sellers it does not apply to sales tax.
- **Payment processing: 3% + $0.25** of the whole order, including shipping *and* sales tax. This is the fee people forget is calculated on tax you don't even keep.

So on a $30 order (a $25 item with $5 shipping, no tax):

| Line | Amount |
| --- | --- |
| Listing fee | −$0.20 |
| Transaction fee (6.5% of $30) | −$1.95 |
| Payment processing (3% of $30 + $0.25) | −$1.15 |
| **Total Etsy fees** | **−$3.30** |
| You keep before your own costs | $26.70 |

That's 11% of the order. The shortcut version: on a US sale, Etsy's fees run roughly **9.5% of the order plus $0.45**, before tax and before Offsite Ads. There's no monthly fee on the standard plan, but there is a one-time shop setup fee when you open a store (Etsy sometimes waives it).

The formula, if you'd rather run it yourself:


order total        = item price + shipping + gift wrap
transaction fee    = 6.5% × order total
payment processing = 3% × (order total + sales tax) + $0.25
listing fee        = $0.20
you keep           = order total − all fees
profit             = you keep − your item cost − your shipping cost


One distinction worth burning in: **payout is not profit**. The $26.70 above is what Etsy pays you. Subtract your materials, your labor, the label, and any ad spend, and a sale with a healthy payout can still lose money.

## What Etsy takes at different order sizes

Fixed fees hurt small orders. The $0.20 listing fee and the $0.25 processing fee are the same on a $10 sale as on a $500 one:

| Order total (item + shipping) | Etsy fees | Fees as a share |
| --- | --- | --- |
| $10 | $1.40 | 14.0% |
| $30 | $3.30 | 11.0% |
| $50 | $5.20 | 10.4% |
| $100 | $9.95 | 9.9% |
| $200 | $19.45 | 9.7% |
| $500 | $47.95 | 9.6% |
| $1,000 | $95.45 | 9.5% |

On a $5 sale, fees eat 18.6%. This is why experienced sellers either raise the price of cheap items or sell them in bundles — the percentage fees are unavoidable, but the fixed ones aren't.

Also note what free shipping does and doesn't do: because the transaction fee applies to shipping you charge, folding shipping into the item price doesn't remove any fee. It just moves the money around.

## The same math outside the US

The listing fee is US$0.20 everywhere (converted to your currency — about £0.15, C$0.28, A$0.31, or €0.17), and the 6.5% transaction fee is global. Everything else varies:

| Fee | US | UK | Canada | Australia | EU |
| --- | --- | --- | --- | --- | --- |
| Payment processing | 3% + $0.25 | 4% + £0.20 | 3% + C$0.25 (4% for other buyers) | 3% + A$0.25 (4% international) | 4% + €0.30 |
| Regulatory operating fee | None | 0.48% | 0.5% | None | France 1.14%, Italy 0.8%, Spain 0.88%, Hungary 1.97% |
| VAT on Etsy's fees | None | 20% unless VAT-registered | — | — | Your country's rate unless VAT-registered |
| Offsite Ads cap | $100 | ~£75 | ~C$140 | ~A$155 | ~€87 |

Germany pays no regulatory operating fee; France, Italy, Spain and Hungary have had theirs since June 2026. If you list in a currency different from your bank account's, add 2.5% for currency conversion.

A real UK example, because the VAT-on-fees line surprises people. A £30 item with £4 postage, seller not VAT-registered:

| Line | Amount |
| --- | --- |
| Listing fee (~£0.15) | −£0.15 |
| Transaction fee (6.5% of £34) | −£2.21 |
| Payment processing (4% of £34 + £0.20) | −£1.56 |
| Regulatory operating fee (0.48%) | −£0.16 |
| VAT on Etsy's fees (20%) | −£0.82 |
| **Total fees** | **−£4.90** |
| You keep before costs | £29.10 |

And Canada, a C$40 item with C$10 shipping to a Canadian buyer: C$0.28 listing + C$3.25 transaction + C$1.75 processing + C$0.25 regulatory fee = C$5.53 in fees, leaving C$44.47.

## Offsite Ads: the fee that decides your margin

Every calculator above assumed the buyer found you on Etsy. When a sale comes from an Offsite Ad — Etsy advertising your listing on Google, social media and elsewhere — you pay 15% of the order on top of everything else, capped at $100 per order. Shops over $10,000 in sales over the past 365 days pay 12% instead, and once you cross that threshold the ads are mandatory for the life of the shop. Below it, you can opt out in Shop Manager.

The cap only matters on big orders: 15% hits $100 at an order total of $666.67, and 12% at $833.33. A $995 item with $5 shipping would owe $150 at 15% but pays the $100 cap.

What it does to a normal sale. Take the $30 order from earlier, attributed to an Offsite Ad:

| Line | US, 15% | US, 12% (shop over $10k) |
| --- | --- | --- |
| Listing + transaction + processing | −$3.30 | −$3.30 |
| Offsite Ads fee | −$4.50 | −$3.60 |
| Total fees | −$7.80 | −$6.90 |
| Fees as a share of the order | 26% | 23% |

Or the fuller version with a 7.5% sales tax on a $30 item with $5 shipping: fees are $3.86 without an ad, $9.11 with one. On a $100 sale, an Offsite Ad turns $9.95 in fees into $24.95. On the $40 item + $6 shipping + 6% tax example below, profit drops from $23.60 to $16.70 purely because of the ad attribution.

Attribution is worth understanding: if a buyer clicks your Offsite Ad and orders within 30 days, the fee applies. Etsy picks which listings it advertises and sets no spending limit — you pay per attributed sale, not per click.

The offset is **Share & Save**, which works in your favor: when an order comes within 30 days of a buyer clicking a link you shared outside Etsy, Etsy refunds part of the fee. Normally that's 4%, but right now — through January 4, 2027 — Etsy is refunding the full 6.5%, which erases the entire transaction fee on those orders. It's free to join in Shop Manager, and if you promote your shop anywhere (Pinterest, Instagram, a newsletter), it's the cheapest margin improvement available this month.

## The price you should actually charge

Because two of Etsy's fees are percentages of your price, "costs plus the profit I want" always lands short. To end up with a specific amount after fees, work backward:


item price = (target keep + $0.25 + $0.20) / (1 − 0.065 − 0.03 × (1 + tax rate)) − shipping charged


With 6% sales tax and $5 shipping charged, here's what the formula says:

| You want to keep | You need to charge | Etsy's fees |
| --- | --- | --- |
| $10.00 | $6.57 | $1.57 |
| $25.00 | $23.18 | $3.18 |
| $50.00 | $50.86 | $5.86 |
| $100.00 | $106.22 | $11.22 |
| $250.00 | $272.29 | $27.29 |

And a complete profit picture, top to bottom: a $40 item with $6 shipping and 6% tax is a $46 order. Fees are $4.90. Subtract a $12 item cost and a $5.50 label, and you keep $23.60 — a 51.3% margin. That's the number that matters, not the $41.10 payout.

## Where a calculator stops, and the tool I actually use

Notice what the formula above requires: a price the market will accept. The math tells you that charging $50.86 nets you $50. It can't tell you whether buyers pay $50 for things like yours — and that question is worth more than every fee percentage on this page, because pricing $4 too low across a hundred sales costs more than Offsite Ads ever will.

That's the gap between a fee calculator and a research tool, and it's why I keep [👉 EHunt](https://ehunt.ai?fpr=li-da51ac) open in a second tab. It started life as EtsyHunt (the old $3.99 plan was retired in 2026 and replaced by the $9.99 Basic tier, so ignore older reviews quoting $3.99), and it covers the market side: product and keyword research, shop and competitor analysis, ad research, listing optimization, and tracking of how listings perform over time.

Full disclosure: the links here are affiliate links, so I earn a commission if you subscribe. That's exactly why I'd rather start you on the free plan than push you into a paid tier — the free plan needs no credit card, never expires, and gives you 100 product searches and 100 keyword searches a day plus 20 shop analyses, enough to judge the data quality in your own niche before any money changes hands. A few Trustpilot reviewers complain about data accuracy and billing; the honest response to the first is "test it yourself for free," and the second is covered below.

Current plans, checked against EHunt's pricing page in late 2026:

| Plan | Price | What it's for | Link |
| --- | --- | --- | --- |
| Free | $0, no card | 100 product & keyword searches/day, 50 product analyses, 20 shop analyses, 5 connected shops, most Chrome extension features | [ Create a free account](https://ehunt.ai?fpr=li-da51ac) |
| Basic | $9.99/mo ($7.99/mo billed annually) | Occasional research — heavier daily limits, but no data tracking or listing tools | [ Get Basic](https://ehunt.ai?fpr=li-da51ac) |
| Pro | $19.99/mo ($15.99/mo billed annually) | The working tier: ~500 product and keyword searches/day, listing optimization, competitor tracking, inactive-product research, AI review analysis | [ Get Pro](https://ehunt.ai?fpr=li-da51ac) |
| Team | see current price | Multi-seat collaboration with shared research data; annual billing saves roughly 25% | [ See Team pricing](https://ehunt.ai?fpr=li-da51ac) |
| Elite | see current price | Unlimited searches and analyses, 200 connected shops, 100 AI review analyses/day, unlimited historical trends; 50% off annual billing | [ See Elite pricing](https://ehunt.ai?fpr=li-da51ac) |

EHunt also sells a separate AI workspace on credit plans (1,000 / 2,200 / 7,200 credits per month), and paid EHunt subscribers get bonus AI credits — Basic +20%, Pro +40%, Elite +60%. You'll find those on the same site.

**The one billing trap to know before you buy:** EHunt runs a $1 trial that gives three days of full Pro access — then auto-renews at $19.99/month unless you cancel. The $1 isn't refunded, and it's one trial per account. If you take it, put a reminder in your calendar for day two. If you're not going to evaluate it within 72 hours, skip the trial and use the free plan instead.

My honest recommendation by seller type:

- **You price a handful of items now and then.** The formulas in this article plus the free plan cover you. Don't pay for anything yet.
- **You research keywords and competitors weekly and optimize listings.** Pro is the tier built for that — tracking and listing tools only exist there and above. At $15.99/month on annual billing, it pays for itself if it prevents one mispriced product line.
- **You only look things up occasionally.** Basic at $9.99, or stay free.

## Small print that changes your real numbers

**Sales tax.** Etsy calculates, collects and remits sales tax for states on its tax list and charges no admin fee for it. The transaction fee ignores sales tax for US sellers; the processing fee does not — it's taken from the buyer's total including tax. On the $30 order with 6% tax, processing rises by about 6 cents. Small, but it's why a calculator with no tax field will never match your payment account to the cent.

**VAT on fees.** Outside the US, Etsy may add VAT or GST to its own fees depending on your location and tax status — 20% in the UK unless you're VAT-registered, your local rate across the EU. The UK example above shows it adding £0.82 to a £4.08 fee stack.

**What no fee calculator includes.** Etsy Ads spend (you set that budget separately), Etsy Plus at $10/month, shipping labels, deposit fees, Payoneer or bank withdrawal fees, refunds and chargebacks, and the one-time shop setup fee. If your monthly statement shows a $10 charge you didn't expect, that's usually Etsy Plus.

**Digital products** pay the same fees — $0.20 listing, 6.5% transaction, country processing — with shipping set to zero. No postage means no shipping fee line, which is one reason digital sellers' margins look so different.

## Run it yourself in Excel or Google Sheets

Put the item price in A2, shipping in B2, tax rate in C2:


Transaction fee:    =ROUND((A2+B2)*0.065,2)
Payment processing: =ROUND(((A2+B2)*(1+C2))*0.03+0.25,2)
Total US fees:      =0.20 + transaction + processing


Same formulas work in both programs, and they'll match your Etsy receipt as long as no Offsite Ad was involved.

## How Etsy compares to other marketplaces

On a $40 item with $6 buyer-paid shipping, fees run about $4.82 on Etsy, $4.60 on Mercari, $6.66 on eBay, $8.00 on Poshmark, and $1.97 on Depop (US processing, no selling fee). Don't pick a platform on fees alone — the buyer base and traffic differ more than the percentages do. But it does show Etsy sits mid-pack, and that an Offsite Ads sale is what pushes it toward the expensive end.

## Quick answers

**How much does Etsy take from a $100 sale?** With free shipping and no tax: $9.95 ($0.20 + $6.50 + $3.25), leaving $90.05. With 6% sales tax: $10.13. With an Offsite Ad: $24.95.

**Does Etsy take 20% or 30% of a sale?** Not on a normal sale — 10% to 12% is typical. An Offsite Ads sale pushes it to about 25%. You only approach 30% by stacking Etsy Ads spend and label costs on top.

**Can I avoid Etsy fees?** No. But you can cut them: opt out of Offsite Ads while your shop is under $10,000/year, join Share & Save (currently refunding the full 6.5% through January 4, 2027), list in your bank's currency to dodge the 2.5% conversion fee, avoid pointless listing renewals, and price with the fees built in rather than bolted on after.

**Is selling on Etsy free?** No — $0.20 per listing from day one, a one-time setup fee when you open the shop, and fees on every sale.

**Why doesn't my calculator result match my Etsy receipt?** Usually one of: an Offsite Ads attribution you didn't account for, sales tax in the processing fee, VAT on fees outside the US, or a currency conversion. Your Etsy payment account is always the final word.

# Amazon QuickBooks Integration: Is the Free Intuit Connector Enough, and Which Link My Books Plan Do You Need? (Plan Table + Payout Reconciliation Walkthrough)

Amazon's seller side connects to QuickBooks Online through Intuit's own Amazon Seller Connector, and it costs nothing. Every QuickBooks Online customer gets it free, and the app listing says so plainly. One Amazon marketplace on one seller account is the case it was built for: order-level sales, order-level fees, refunds, and a payout you confirm as a single deposit that matches your bank feed.

The second sales channel is where that arrangement runs out. Sellers running Amazon.com alongside Amazon.ca, or Amazon next to eBay, Walmart or TikTok Shop, end up comparing tools that handle payouts across several channels, and Link My Books is the one built around that job. What follows covers how the free connector actually behaves, the five things it leaves on your desk, which Link My Books tier fits which seller, and the payout lines that cause most of the reconciliation pain.

> **Quick pick:** One marketplace, one seller account? Install the free Amazon Seller Connector by QuickBooks and skip the subscription entirely. Selling across several Amazon regions, or Amazon plus eBay, Walmart, Shopify or TikTok Shop? Link My Books is the tool to price out: it posts one entry per Amazon payout with sales, refunds, fees and taxes split out, and Pro covers up to 5 connected accounts while Premium covers up to 10. Billing runs monthly or annually in USD or GBP, and each tier's price, order cap and history window sit on their pricing page.
> 👉 [See Link My Books' Amazon–QuickBooks setup and current plan prices](https://linkmybooks.com/us/integrations/amazon/quickbooks?fpr=li-1b8bfa)

## Link My Books plans at a glance

Link My Books sells four tiers: Lite, Plus, Pro and Premium. All four differ on three things that matter for Amazon sellers: how many orders a month they cover, how many sales channels or accounts you can connect, and how many months of history you can import. Two of those limits are published in plain numbers on the official site, and they are the ones that decide most purchases: Pro allows up to 5 connected accounts and Premium up to 10, counting Amazon, eBay, Shopify and Etsy accounts together. Lite and Plus sit below Pro on channel allowance.

| Plan | Connected accounts | Order limit and history | Price and billing | Get started |
| --- | --- | --- | --- | --- |
| **Lite** | Entry tier, built for a single channel | Lowest order allowance of the four; history window set per tier | Monthly or annual billing in USD or GBP; current price on the pricing page | [See Lite pricing](https://linkmybooks.com?fpr=li-1b8bfa) |
| **Plus** | More channel room than Lite, below Pro's 5-account cap | Higher order allowance than Lite | Monthly or annual billing in USD or GBP; current price on the pricing page | [See Plus pricing](https://linkmybooks.com?fpr=li-1b8bfa) |
| **Pro** | Up to 5 accounts (Amazon, eBay, Shopify, Etsy) | Higher order allowance, longer history than Plus | Monthly or annual billing in USD or GBP; current price on the pricing page | [See Pro pricing](https://linkmybooks.com?fpr=li-1b8bfa) |
| **Premium** | Up to 10 accounts (Amazon, eBay, Shopify, Etsy) | Highest order allowance and longest history | Monthly or annual billing in USD or GBP; current price on the pricing page | [See Premium pricing](https://linkmybooks.com?fpr=li-1b8bfa) |

One detail that saves money: Link My Books does not count individual marketplaces inside a single Amazon region as separate channels. Connect a European seller account and the UK, DE, FR, IT, ES, NL, SE and PL marketplaces all come through on that one connection. A seller on Amazon Europe and Amazon North America needs a plan covering 2 sales channels, not nine.

## How the free Amazon Seller Connector works

The connector lives inside QuickBooks Online, not in Seller Central, and setup is five screens. You need a QuickBooks Online account, your Seller Central user ID and password, and permission inside Seller Central to install third-party apps.

1. Go to **Integrations → Explore integrations**, search for **Amazon Seller Connector by QuickBooks**, and choose **Get integration now**.
2. Pick your Amazon marketplace from the dropdown, then sign in with your Seller Central credentials.
3. On **Review your app settings**, set **Add transactions automatically**, the **Deposit account** Amazon pays into, and the **Payment account** used when you owe Amazon money, usually a credit card.
4. Approve the connection, then choose the date to start importing from. The app reaches back up to **12 months**.
5. Select **Sync now**, then work through **Integration transactions**.

The first import runs in batches and takes anywhere from about 10 minutes to 3 hours depending on volume. After that it keeps syncing through the day; third-party write-ups describe the refresh as every few hours, and Intuit's own documentation does not put a number on it.

Three transaction types come in. **Payment Received** is a single sale with its fees, shipping, discounts, taxes and product detail; the payment method sits in the description. **Refund** is a single refund with amount, tax and products. **Payouts** are Amazon's disbursements, typically covering 14 days of sales, net of fees and adjustments, paid into your deposit account. Everything lands in one of three tabs: **For review** (split into Confirm and Review), **Categorised** (posted, and now in your reports) and **Excluded** (taken out by you; the app never excludes anything on its own).

Reconciliation runs in a fixed order, and skipping a step is what breaks it. Confirm the individual transactions first, which creates a Sales Receipt and an Expense sitting in Undeposited Funds. Then confirm the payout, which moves the net amount out of Undeposited Funds into your bank account as a Deposit and pulls the related receipts and expenses with it. Finally open Bank transactions and hit **Match** on Amazon's incoming deposit. Never add that deposit by hand in the bank feed.

## Five limits of the free connector

None of these are bugs. They are the edges of what a free, marketplace-level app was designed to do, and all five are documented by Intuit or visible in the app's behaviour.

**Unpaid orders don't come in.** The connector imports sales, not pending orders, so an order Amazon has not settled yet is invisible to your books.

**No two-way inventory sync.** Stock counts stay in Amazon. QuickBooks can hold product records and optional inventory tracking, but it is not writing quantities back to Seller Central.

**Every transaction hangs off one generic Amazon customer.** QuickBooks cannot import individual Amazon customer records; all Amazon activity links to a single generic profile you can edit. That keeps buyer data private, and it also means you cannot build a customer-level report off Amazon sales.

**Payout adjustments need a human.** Under **Funds in this payout**, some lines map to accounts automatically and the rest wait for you to pick one. The payout will not balance until every line has an account.

**A second marketplace or seller account has no documented procedure.** Intuit's setup article describes one marketplace and one seller account and stops there. Sellers with Amazon.ca or Amazon.co.uk, or two brands on two seller accounts, are on their own for how that gets structured.

That last point is usually the moment a seller starts looking at paid tools. If your Amazon sales already span more than one region, or Amazon sits next to another marketplace in the same books, the free app's one-marketplace scope is the constraint you are buying your way out of.
👉 [Compare Link My Books tiers by channel count](https://linkmybooks.com/us/integrations/amazon/quickbooks?fpr=li-1b8bfa)

## What Link My Books adds

Link My Books connects your Amazon seller account to QuickBooks and creates one summary entry per Amazon payout, with the settlement broken into sales, refunds, fees and taxes rather than dumped in as a single lump. Payments from Amazon are then matched automatically against those summary entries in QuickBooks.

The mapping work happens before the first sync, which is where the real difference from a free connector shows up. Its own integration guide lists separate income accounts for sales, refunds and shipping income, fee accounts for FBA fees, referral fees and advertising, VAT / EU OSS / US sales tax applied by region, COGS mapping for product costs, and automatic conversion for payouts received in foreign currencies. Multi-region sellers get the tax side handled per region instead of mapping it by hand.

Two honest caveats. Each channel you connect is still mapped on its own, so adding eBay or Walmart is another setup pass, not a switch. And inventory cost is not part of a payout, which means your unit costs still have to come from your own product records before gross margin means anything.

## Intuit connector vs Link My Books vs A2X

|  | Intuit Amazon Seller Connector | Link My Books | A2X |
| --- | --- | --- | --- |
| **What posts to QuickBooks** | Order-level sales receipts plus fee expenses; payout confirmed as one deposit | One summary entry per Amazon payout, split into sales, refunds, fees and taxes | One summarized entry per settlement, equal to the deposit |
| **Cost** | Free for all QuickBooks Online customers | Tiered subscription billed monthly or annually in USD or GBP | Subscription; check current pricing with the vendor |
| **Channel coverage** | One marketplace, one seller account; more is undocumented | Several marketplaces and regions, plus Amazon, eBay, Shopify and Etsy accounts | Settlement-level posting for Amazon |
| **Product cost / margin** | Not supplied by the payout; stock stays in Amazon | COGS mapping available, but inventory cost is not part of the payout | Unit cost has to come from elsewhere |
| **Best fit** | Single marketplace, single seller account, QuickBooks already in use | Sellers on multiple Amazon regions or multiple sales channels | Bookkeepers who want exactly one entry per settlement |

Four scenarios, four answers. Selling on one Amazon marketplace with one seller account: use the free Intuit connector and spend the saved subscription on bookkeeping hours. Selling on several Amazon regions or alongside eBay, Walmart or TikTok Shop: compare Link My Books tiers, since the channel cap is the thing you are paying for. Wanting one clean summary line per settlement and nothing else: A2X is built for that. Needing SKU-level landed cost carried into cost of goods across Amazon, Shopify and wholesale at once: that is custom sync territory, with a higher upfront cost than any subscription.

## Where Amazon payouts go wrong

**Duplicated months.** If Amazon sales already exist in your books from an older connector or manual entries, set the new start date to the day after your last existing record. Every order in the overlap gets counted twice, and unpicking it takes longer than the setup did.

**The wrong payment account.** In a slow period, fees can exceed sales, and Amazon charges the difference to the card on file. That card is the **Payment account** in the app settings. Pick the wrong one and Amazon's charges land in an account you are not reconciling against.

**FBA reimbursements.** A payout shows a credit you cannot tie to any sale, often weeks after units went missing in a warehouse. Book it against inventory or cost of goods so it offsets the units it pays for, not as sales income. Which of the two is your accountant's call.

**Reserves.** The deposit comes in lower than sales minus fees, and the settlement shows an amount held over. Treat the held money as still owed to you, in a clearing or receivable account, and clear it when a later settlement releases it.

**Fees with no order behind them.** Monthly storage arrives as a payout adjustment, while Sponsored Products charges sometimes hit your credit card directly. Give each charge type its own expense account, and if ads bill to the card, categorise that card charge to the same advertising account so ad spend is not split across two places.

**A second currency.** Before the first foreign-currency deposit, decide whether each marketplace gets its own income account or a class, and turn on multicurrency. Retrofitting either after the fact is a manual reclassification job.

## FAQ

**Does Amazon integrate with QuickBooks?**
Yes, through two separate apps that do not overlap. Sellers use the Amazon Seller Connector by QuickBooks (also called the Amazon Marketplace Connector by Intuit), which imports Seller Central sales, fees, refunds and payouts. Buyers use the Amazon Business Purchases app, which imports what the business bought on an Amazon Business account. The buyer app cannot connect a seller account or a personal Amazon.com account.

**Is the official Amazon connector free?**
Yes. The app listing states it is free to all QuickBooks Online customers. The Intuit app store shows 425 ratings for it, with the published summary praising easy setup, automated syncing and responsive support. The same listing shows 50 one-star ratings, so read the recent reviews rather than the summary alone.

**How much history can I import?**
Up to 12 months of transactions. The first import runs in batches and takes roughly 10 minutes to 3 hours depending on volume.

**How do payouts match the individual sales?**
Sales receipts and fee expenses sit in Undeposited Funds until the payout is confirmed. Confirming the payout creates one Deposit for the net amount, which you then match against Amazon's bank deposit in the bank feed.

**Do I need a third-party tool at all?**
Only if the free connector's scope is too narrow. That means multiple Amazon regions, multiple sales channels in the same books, or a need for region-specific tax mapping and COGS handling that the free app leaves to you.

## Which one to pick

Single marketplace, single seller account: install the free Amazon Seller Connector and put the subscription money elsewhere. Several Amazon regions, or Amazon plus eBay, Walmart, Shopify or TikTok Shop in the same QuickBooks file: pick the Link My Books tier that matches your channel count, and count marketplaces inside one region as a single channel when you do the maths.

Before you connect anything, confirm two things. Your start date sits after the last Amazon transaction already in your books, and the card registered as the Payment account is the one Amazon actually charges. Those two settings cause more cleanup than everything else combined.

👉 [Check Link My Books' plans before you connect a second sales channel](https://linkmybooks.com?fpr=li-1b8bfa)

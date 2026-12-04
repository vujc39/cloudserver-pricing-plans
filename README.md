# CloudServer.net discount code: is there a working promo code, what's the cheapest plan, and what will you actually pay? (Full plan and price tables)

A CloudServer.net discount code that works across the board doesn't exist as far as anyone can verify. What does exist is a Black Friday 1GB VPS at **$9.00/year**, a regular 1GB Linux KVM at **$4/month**, and a **$7.50** "4GB Holiday Deal" that has been advertising one price while the store charged another. Which of those fits you, what year two costs, and where the checkout disagrees with the marketing page are all below.

One timing note: CloudServer's Black Friday 2026 pages were still listed when this was written, and the announcement calls it a flash sale with no stated end date. If the $9 plan has closed by the time you read this, the $4 monthly plan is the fallback.

> **Quick pick**
> - **Lowest first-year cost, 1GB is enough:** Black Friday 1GB Flash Deal at $9.00/year (1 vCPU, 20GB SSD, 5TB transfer, 1 IPv4).
> - **Need 2GB or more:** Black Friday 2GB at $25.99/year with 10TB, or Black Friday 4GB at $44.99/year with 15TB.
> - **Want monthly flexibility:** regular Linux KVM 1GB at $4/mo with 25GB SSD RAID-10 and 5TB.
>
> 👉 [See the current CloudServer plan list and prices](https://cloudserver.net/billing/aff.php?aff=344)

## Regular Linux KVM plans

These are the standard, always-listed plans. All are self-managed KVM with full root access, a 1Gbps port and one IPv4, available in Los Angeles and New York.

| Plan | Specs | Price | Billing | Order |
| --- | --- | --- | --- | --- |
| Linux KVM 1GB | 1 vCPU / 1GB RAM / 25GB SSD RAID-10 / 5TB | $4.00/mo | Monthly, quarterly, semi-annual, annual | [ Order](https://cloudserver.net/billing/aff.php?aff=344) |
| Linux KVM 2GB | 1 vCPU / 2GB RAM / 50GB SSD RAID-10 / 5TB | $8.00/mo ($96/yr) | Same four cycles | [ Order](https://cloudserver.net/billing/aff.php?aff=344) |
| Linux KVM 3GB | 1 vCPU / 3GB RAM / 60GB SSD RAID-10 / 5TB | $12.00/mo ($144/yr) | Same four cycles | [ Order](https://cloudserver.net/billing/aff.php?aff=344) |
| Linux KVM 4GB | 2 vCPU / 4GB RAM / 75GB SSD RAID-10 / 5TB | $15.00/mo | Same four cycles | [ Order](https://cloudserver.net/billing/aff.php?aff=344) |
| Linux KVM 4GB Holiday Deal | 2 vCPU / 4GB RAM / 75GB SSD RAID-10 / 5TB | $7.50/mo listed | Same four cycles | [ Order](https://cloudserver.net/billing/aff.php?aff=344) |
| Linux KVM 8GB | 4 vCPU / 8GB RAM / 150GB SSD RAID-10 / 10TB | $30.00/mo | Same four cycles | [ Order](https://cloudserver.net/billing/aff.php?aff=344) |

Only the 8GB gets 10TB of monthly transfer. The other four standard plans, including both 4GB entries, sit at 5TB. Standard VPS services don't require a long-term contract, so monthly billing is available on every one of them.

## Black Friday 2026 plans

These are separate SKUs on separate store pages, not the standard plans with a coupon applied. Specs and transfer allowances differ from the regular lineup.

| Plan | Specs | Price | Term | Order |
| --- | --- | --- | --- | --- |
| 1GB VPS BF 2026 Flash Deal | 1 vCPU / 1GB / 20GB SSD / 5TB | $9.00/yr | Annual | [ Order](https://cloudserver.net/billing/aff.php?aff=344) |
| 1GB VPS BF 2026 | 1 vCPU / 1GB / 20GB SSD / 5TB | $11.99/yr | Annual | [ Order](https://cloudserver.net/billing/aff.php?aff=344) |
| 2GB VPS BF 2026 | 2 vCPU / 2GB / 30GB SSD / 10TB | $25.99/yr | Annual | [ Order](https://cloudserver.net/billing/aff.php?aff=344) |
| 4GB VPS BF 2026 | 2 vCPU / 4GB / 50GB SSD / 15TB | $44.99/yr | Annual | [ Order](https://cloudserver.net/billing/aff.php?aff=344) |

Note the transfer jumps: 5TB, 10TB, 15TB across the three sizes, which is more than the equivalent regular plans give you at 2GB and 4GB.

## Windows KVM plans

All three include Remote Desktop and administrator access, run Windows Server 2019, and use the same Los Angeles and New York locations.

| Plan | Specs | Price | Terms | Order |
| --- | --- | --- | --- | --- |
| Windows KVM 2GB | 1 vCPU / 2GB / 50GB SSD RAID-10 / 5TB | $8.00/mo | $8 monthly, $24 quarterly, $48 semi-annual, $96 annual | [ Order](https://cloudserver.net/billing/aff.php?aff=344) |
| Windows KVM 3GB | 1 vCPU / 3GB / 60GB SSD RAID-10 / 5TB | $12.00/mo | Same four cycles | [ Order](https://cloudserver.net/billing/aff.php?aff=344) |
| Windows KVM 4GB | 2 vCPU / 4GB / 75GB SSD RAID-10 / 5TB | $16.00/mo | $16 monthly, $48 quarterly, $96 semi-annual, $192 annual | [ Order](https://cloudserver.net/billing/aff.php?aff=344) |

There's no 1GB Windows option and no 8GB Windows option. If you need a Windows box below 2GB, CloudServer doesn't sell one.

## Network, OS choices, and what "self-managed" covers

Host nodes are listed as 2× Intel Xeon E5 series CPUs, 256GB RAM, 4× 3.84TB SSD or NVMe in software RAID10, on a 10Gbps uplink. You can test both locations before buying:

- **Los Angeles:** test IPv4 23.94.112.150, looking glass at lg-lax.cloudserver.net
- **New York:** test IPv4 192.210.233.227, looking glass at lg-ny.cloudserver.net

Linux installs cover AlmaLinux, Debian and Ubuntu, including Ubuntu 24.04. The order form asks for a hostname and root password first, then location and operating system. Self-managed pricing means CloudServer handles the platform, provisioning, billing and infrastructure support. Software updates, firewall rules and your own backups are yours to manage. Managed administration requires a separate service agreement.

## Why the "50% off CloudServer coupon" isn't a coupon

One coupon site carries the headline "CloudServer Coupon Codes: 50% Off (Oct 2026)". Open the page and there is exactly one offer listed, with no code string printed anywhere. The 50% is arithmetic done on CloudServer's own page: the 4GB Holiday Deal at $7.50 against the regular 4GB at $15. A price gap on the host's site is not a discount code, and the "Used Nov 29" label next to it counts clicks on the offer, not successful redemptions.

CloudServer's billing portal does accept codes, and its own FAQ says a coupon and a promo code are the same thing. The shopping cart has an **Apply Promo Code** field and a **Validate Code** button, and you submit the code there before hitting Checkout, not after. If you're holding a code from somewhere else, that's the step where it gets tested.

A promo parameter also turned up in one crawled billing URL sitting alongside a Black Friday store path. That tells you the portal can carry a code inside a link. It tells you nothing about that code's scope, discount or expiry, and no CloudServer announcement mentions it, so it isn't something to plan a purchase around.

## The $7.50 4GB Holiday Deal: what the checkout does

CloudServer's Cloud Compute page lists a 4GB Holiday Deal at $7.50/mo right next to a regular 4GB at $15.00/mo, with identical specs on both (2 vCPU, 4GB RAM, 75GB SSD RAID-10, 5TB, 1 IPv4). That's a genuine 50% gap on the page. Whether the store charges it is a different question.

On **18 Oct 2026** CloudServer's store charged $15 for the 4GB plan. On **14 Nov 2026** the Holiday Deal's Order Now link opened a store that listed no Holiday Deal plan at all, only the 4GB from $15.00/mo. No end date was published for the deal. Those checks come from stackrates.ai, which noted its finding could change after the check date, so treat the conclusion as dated rather than permanent.

The practical rule: budget **$15/mo** for 4GB and treat $7.50 as a bonus if the cart actually applies it. Watch the line labelled **Total Due Today** in the order summary. If it comes out at the Holiday Deal rate, take it. If it comes out at $15, you're buying the standard plan on standard terms and should decide on those terms rather than on the sticker that brought you in.

👉 [Open the CloudServer store to see what the 4GB checkout actually charges](https://cloudserver.net/billing/aff.php?aff=344)

## What the first year really costs

Comparing the Black Friday annual prices with the regular monthly rates, paid over twelve months:

| Plan | Black Friday annual | Regular monthly, 12 months | First-year gap |
| --- | --- | --- | --- |
| 1GB | $9.00 | $4/mo = $48 | $39 |
| 2GB | $25.99 | $8/mo = $96 | $70.01 |
| 4GB | $44.99 | $15/mo = $180 | $135.01 |

Two caveats on that table. The Black Friday 4GB gives you 50GB of disk and 15TB of transfer; the regular 4GB gives 75GB and 5TB. And CloudServer does not publish renewal pricing for the Black Friday SKUs. The annual figure is the price for the term you buy, and nothing on the site promises that rate survives into year two. Check the renewal invoice in the billing portal before it's due. The regular monthly rates above are the only published reference point for what a plan costs when it isn't on promotion.

## Two 1GB Black Friday plans with the same specs

There are two 1GB Black Friday listings at different prices with identical hardware: 1 vCPU, 1GB RAM, 20GB SSD, 5TB bandwidth, 1 IPv4. One is the Flash Deal page at $9.00/yr, the other the standard Black Friday page at $11.99/yr. They're separate store pages, not a typo on one of them.

Buy the $9 one. There's no reason to pay $2.99 more for the same box. If the Flash Deal page has closed by the time you order, the $11.99 listing is the same server at a slightly worse price, and it's still a quarter of what the regular 1GB costs over a year.

Also worth knowing what you give up: the regular 1GB includes 25GB of SSD RAID-10 storage against 20GB on both Black Friday 1GB plans. Five gigabytes of disk for $39 a year is the trade if you'd rather have the monthly plan.

## Three things that will bother you after you pay

**No refunds once the service is activated.** CloudServer's stated position is that activated services are non-refundable unless a specific published refund policy or written agreement applies. The same condition covers renewals, setup fees, licences, IP addresses, custom work and consumed resources. CloudServer can issue a credit or refund at its discretion, without committing to the same decision next time. There's no trial and no money-back window mentioned on the plan pages.

**It renews by itself.** Services renew automatically unless you complete the cancellation process in the billing portal before the renewal date, and that applies to orders bought with an offer too. Set a reminder for a week before the term ends if you're buying an annual plan to try it out.

**You're on your own for administration.** Patching, firewalls and backups aren't in the price. Taxes and payment processor fees are passed to the customer where legally permitted, and the cart separates Subtotal, the billing-period total and Total Due Today, so the monthly headline figure and the amount leaving your account today are two different numbers.

## Which plan fits which job

- **Small site, VPN, monitoring box, dev sandbox under 1GB of RAM:** the $9.00/yr Black Friday 1GB if it's still open, otherwise the $4/mo regular 1GB. Nothing cheaper in the lineup.
- **A web app plus a small database, or 2GB of working memory:** Black Friday 2GB at $25.99/yr. The 10TB of transfer is double what the regular 2GB allows, and it's the biggest percentage saving in the lineup.
- **4GB workloads:** Black Friday 4GB at $44.99/yr if 50GB of disk is enough and you want 15TB of transfer. Pick the regular $15/mo 4GB if you need the 75GB disk or want to leave after a month.
- **Windows or remote desktop:** 2GB at $8/mo, 3GB at $12/mo, or 4GB at $16/mo. Only go past 2GB if you're actually running Windows applications on it; RDP into a browser doesn't need 4GB.
- **Anything heavier than 8GB:** not in this lineup. CloudServer's bare metal is a contact-sales order, outside these VPS plans.

👉 [Compare the Black Friday and monthly plans in the CloudServer billing portal](https://cloudserver.net/billing/aff.php?aff=344)

## Before you click order

Two checks cover most of the regret. First, the **Total Due Today** line in the order summary against the price that brought you to the page, especially on the 4GB Holiday Deal and any link carrying a promo parameter. Second, the **billing cycle** selector. CloudServer offers monthly, quarterly, semi-annual and annual, and the amount charged today follows whichever one is selected, not the monthly figure in the plan card.

If both match what you expected, the $9 annual 1GB and the $25.99 annual 2GB are the two prices worth taking before the flash stock closes.

👉 [Check current CloudServer pricing and availability](https://cloudserver.net/billing/aff.php?aff=344)

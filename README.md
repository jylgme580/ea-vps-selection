# EA VPS: How to Pick a Server That Keeps Your Expert Advisor Trading 24/7 (Plans, Prices and the Fine Print Worth Knowing)

If you run an Expert Advisor, the decision is simpler than most reviews make it sound. Your EA only works while its terminal is connected, and your home PC will eventually lose power, drop the internet, install an update or go to sleep at the worst possible moment. A VPS moves MetaTrader into a data centre, where it stays online through all of that, with your computer switched off.

The real question isn't "do I need a VPS?" — if you run an EA around the clock, you do. It's which one. Trading-specialised hosts charge more than generic cloud VPS providers, and the premium is only worth it if the latency, uptime guarantee and trading-specific support actually matter for your strategy. This page walks through the sizing, the pricing and the contract details that decide whether you'll still be happy at renewal time.

## FXVM's current plans and prices

FXVM is one of the longer-established forex VPS hosts (operating since 2013, with a 4.9/5 Trustpilot score from over 4,000 reviews) and sells Windows-only trading VPS built for MT4, MT5, cTrader and EA hosting. All plans include Windows Server, a dedicated IP, automatic backups, DDoS protection and 24/7 support, with no setup fee and monthly billing.

At the time of writing, the site is running a 30% off for-life winter promotion (code **XMAS2026**), so the prices you actually pay are the discounted ones shown below:

| Plan | Best for | CPU | RAM | Storage | List price | With 30% off | Buy |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Virtual Desktop | 1 terminal, lowest cost | 2 cores | 3.0 GB | 10 GB SSD | $15/mo | **$10.50/mo** | [ Order Virtual Desktop](https://fxvm.net/?aff=129142) |
| Lite VPS | 1–2 terminals, any software | 2 cores | 1.5 GB | 60 GB SSD | $25/mo | **$17.50/mo** | [ Order Lite VPS](https://fxvm.net/?aff=129142) |
| Basic VPS | 3–4 terminals | 2 cores | 2.5 GB | 80 GB SSD | $35/mo | **$24.50/mo** | [ Order Basic VPS](https://fxvm.net/?aff=129142) |
| Advanced VPS | 4–6 terminals | 2 cores | 4.0 GB | 90 GB SSD | $50/mo | **$35/mo** | [ Order Advanced VPS](https://fxvm.net/?aff=129142) |
| High Freq VPS | 1–2 terminals, latency-critical scalping | 1 core (3.4 GHz+) | 3 GB | 110 GB SSD | $69/mo | ~$48/mo | [ Order High Freq VPS](https://fxvm.net/?aff=129142) |

One wrinkle worth knowing before you choose: the Virtual Desktop is the cheapest *and* has the most RAM (3 GB), but it's restricted to a single trading platform. If you only run one MT5 terminal with one EA, it's the sensible pick. The Lite VPS costs more, lets you install anything, gives you six times the storage — but only 1.5 GB of RAM, which is the tightest memory allocation in the lineup and the main complaint third-party reviewers raise about FXVM's pricing.

The High Freq plan appears at $69/mo in independent price checks from late 2026 (a single high-clock-speed core aimed at scalpers) but isn't in the main table shown on FXVM's own site, so confirm its current status before ordering. If it's gone, [👉 check the full current plan list on FXVM's site](https://fxvm.net/?aff=129142).

Not sure yet? There's a 7-day trial for $0.99, plus a 7-day money-back window on full-price first purchases. I'll explain how those differ in the fine-print section, because the difference matters.

## How much VPS your EA actually needs

Sizing by terminal count, not by "how expensive does my trading feel," is the reliable method:

- **1 terminal + 1 EA:** around 2 GB of RAM is comfortable. This is the most common setup, and the Virtual Desktop's 3 GB covers it with headroom. The Lite's 1.5 GB will run one terminal, but if your EA opens charts across many pairs or your broker's feed is tick-heavy, you'll notice it.
- **2–3 terminals, or two brokers:** 2.5–4 GB. The Basic plan sits here.
- **4–6 terminals, heavy EAs, grid or martingale systems:** 4 GB or more — the Advanced plan.
- **Strategy tester runs, many charts, hundreds of indicators:** add generous headroom whatever you pick.

The reason memory dominates CPU in this decision: when RAM runs short, the OS starts swapping to disk. Tick processing and chart redraws stall, orders queue up late, and an EA that makes its decisions at the wrong moment — a grid system missing its close, for example — can cost you more in one bad evening than a year of VPS fees.

Practical tip: start with the smallest plan that covers your setup, watch memory usage in Task Manager over your first week, and upgrade only if it's consistently above ~70%. Downgrades later are usually harder than upgrades, so err slightly generous on the initial choice if you're between two plans.

## Latency: the part cheap VPS ads get wrong

Every trading VPS host quotes an impressive millisecond figure. What actually matters is the ping *from your VPS to your broker's server*, and that depends entirely on choosing the right city. FXVM runs servers in roughly 15 locations — London, Manchester, New York, Washington DC, Chicago, Miami, Amsterdam, Zurich, Frankfurt, Singapore, Tokyo, Mumbai, Sydney, Hong Kong, Dubai and Seoul — with flagship facilities at Equinix LD4 in London and NY4 in New York, the same buildings where many major brokers house their trading infrastructure. If your broker is hosted in one of these, sub-5ms is realistic; users on FXVM's review profile report pings under 1.7 ms from New York to their brokers.

Two honest caveats:

1. FXVM quotes one "under 5 ms" figure across its marketing. Competitor hosts publish per-city numbers instead. The single figure is a best-case claim for the right city pairing, not a guarantee for every location-broker combination.
2. If your broker's servers are somewhere FXVM isn't — or you're scalping a broker hosted in, say, Tokyo and FXVM's Tokyo fills up — a competitor with that specific location may serve you better. Location beats brand every time.

The good news is that you can measure this yourself before committing. Open MetaTrader, look at the ping number in the bottom-right of the login dialog from each candidate city, and trust that number over any marketing figure. The $0.99 trial exists precisely for this test, and the 7-day refund window covers it too.

## The fine print, spelled out

This is where most VPS reviews stop short. Here's what the contract actually says:

**The trial auto-converts.** The $0.99 trial runs for 7 days, then rolls into a paid plan at full price unless you cancel. Multiple reviewers mention getting caught by this. Mark the renewal date in your calendar the day you sign up. If you continue, the trial charge is small relative to the discount you'd apply anyway.

**Refunds have exclusions.** The 7-day money-back guarantee applies to the initial purchase of a full-price VPS only. Discounted plans (including the 30% winter pricing), add-ons and transaction fees are excluded, and crypto payments are refunded as account credit rather than cash. If you want a refundable first purchase, pay full price by card or PayPal, then apply the discount code from month two. Read that sentence twice before your first order — it's the single most important detail on this page.

**The uptime guarantee is 99.99%, not literally 100%.** The site advertises "100% uptime" with an asterisk; the SLA document guarantees 99.99% monthly uptime with service credits of 5% of your last payment per hour of downtime, capped at the period's fee, claimable within 30 days. A separate ToS clause covers 99.9% network/power uptime. That's a real, enforceable compensation mechanism — stronger than most generic VPS hosts offer — but "100%" is marketing shorthand, and the SLA page itself hasn't been updated since 2015. For a 24/7 EA, 99.99% still means roughly 4 minutes of potential downtime a month, which most strategies absorb without consequence.

**No hidden Windows licence, no setup fee, no commitment.** Unlike some budget hosts that advertise a low price and then add a monthly Windows licence on top, FXVM's prices include Windows Server (2019/2022/2025 depending on plan). Billing is monthly with no minimum term, and you can pay by card, PayPal, Skrill or crypto.

**A 15% code also exists.** FXVM has run a long-standing 15%-off code (FXVM4LIFE) alongside seasonal promotions. Use whichever discount is larger at checkout — the winter 30% offer beats it.

## When a cheaper generic VPS is the better call

You should know the alternative before paying $17.50+ a month. Generic Windows VPS providers sell plans from around €3.49/month (2 vCPU, 2 GB RAM, NVMe) that will happily run one MT5 terminal with one EA 24/7. That's real money saved if:

- Your broker has a single obvious server region and a generic host covers it.
- You don't care about the SLA compensation, trading-specific support or pre-tuned platform images.
- You're comfortable installing and configuring MetaTrader yourself.

Why pay the FXVM premium then? Three concrete reasons: the breadth of trading-relevant locations (Dubai, Seoul, Mumbai, Sydney — generic hosts rarely bother), support staff who understand EA-specific problems and answer within minutes around the clock, and pre-installed, pre-tuned MT4/MT5 setups. Also worth checking: many brokers offer a "free VPS" if you meet a monthly lot-volume or balance threshold. If your trading volume already qualifies, use that first — it beats any paid option. The catch is that falling below the condition mid-month triggers charges, and the specs are usually fixed rather than chosen.

## Getting from order to a running EA

The process takes about 15 minutes:

1. Order your plan and location; provisioning typically completes within 10–20 minutes including the Windows boot.
2. Connect via Remote Desktop (works from PC, tablet or phone — your EA keeps running regardless of which device you connect from, or whether you connect at all).
3. Install your broker's MetaTrader, log in, and check the ping figure in the status bar.
4. Attach your EA, set auto-trading to ON — the classic first-week mistake is forgetting this step — and enable "start trading automatically after restart" in the platform options so a server reboot recovers your session without you.
5. Disconnect by closing the Remote Desktop window, *not* by signing out. Signing out stops your programs; closing the window leaves everything running.

Monitor it for the first few days. If memory sits high, orders feel late, or your EA behaves differently than it did locally, that's your window to switch plans or request a refund.

## Quick answers

**Is the Lite VPS's 1.5 GB really enough for MT5?** It's the floor. One terminal with a light EA will run; multiple charts, a heavy EA or the strategy tester will strain it. If you're between Lite and Basic, the Basic's extra gigabyte is the better trade.

**Will my EA keep running when my PC is off?** Yes — that's the entire point. MetaTrader runs on the server, so your EA trades overnight and through weekends with your computer shut down.

**How fast is the actual setup?** Server provisioning starts immediately after ordering; allow around 10 minutes for Windows to install and boot, up to 20 in some cases. MetaTrader installation on top of that takes a few more minutes.

**What happens if the server goes down mid-trade?** The SLA compensates you for the downtime in service credits, but it doesn't protect your open positions — no host can. This is why the plan's RAM headroom and the auto-restart setting matter more than the uptime number itself.

**Can I run non-trading software on it?** Yes, on all plans except the Virtual Desktop, which is locked to one trading platform. On the VPS plans you can install anything, and support will help with reasonable software requests via ticket.

## The short version

For most people running one or two EAs on a European or US broker, the **Virtual Desktop at $10.50/month (with the winter discount)** is the entry point that makes sense — more RAM than the pricier Lite plan, enough for one terminal, four solid locations. If you need to run arbitrary software or two terminals, step up to the Lite or Basic. Scalpers chasing sub-millisecond fills on a matched broker server are the ones who should pay for the Advanced or High Freq tiers.

Test the latency to your own broker first with the [👉 $0.99 seven-day trial](https://fxvm.net/?aff=129142) — that single number, plus the calendar reminder to cancel if you don't continue, will tell you more than any review can. If the ping is good and you continue, the 30% for-life discount means the price you sign up at is the price you keep at renewal, which is exactly how it should work.

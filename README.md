# White Label AI Setter for Agencies: What CloseBot Costs, How White the Label Really Is, and Which Plan Fits Your Client Count (Full Plan Table)

CloseBot puts its white label on one plan. Agency costs $397 a month and gives you a client portal under your own brand, re-billing at whatever markup you set, and a metered rate of $0.012 per message ($1.20 per 100) that you pass on to the client. Business is $97 a month with up to 100,000 AI replies and no per-message fee, but it has no client portal and no re-billing, so you can't hand it to a client as your own product.

What follows is every CloseBot plan with its real limits, what "white label" covers and what nobody has documented, and the per-message arithmetic against three other white label setters that publish prices.

> **Most agencies reselling an AI setter should start on CloseBot's Agency plan: $397/month, white-label client portal, $0.012 per message you can re-bill, 7-day trial.** If you have no client waiting yet, take the free plan first. 100 replies a month is enough to build and test one agent.
> 👉 [Check the Agency plan and its white-label portal](https://closebot.com/plans?fpr=li87)

## Every CloseBot plan, with the limits that decide the purchase

| Plan | What you get | Price | Billing | Sign up |
| --- | --- | --- | --- | --- |
| Free | 100 AI replies/month, 1 seat, unlimited agents and account connections | $0 | Monthly, no card | [ Start free](https://closebot.com/plans?fpr=li87) |
| Business | Up to 100,000 AI replies, unlimited seats, unlimited training uploads, 15+ templates, 24/7 human support, no per-message fee inside the limit | $97/mo or $970/yr | Monthly or annual | [ Take Business](https://closebot.com/plans?fpr=li87) |
| Agency | White-label client portal, re-billing at your markup, $0.012 per message, 7-day trial | $397/mo | Monthly | [ Start the Agency trial](https://closebot.com/plans?fpr=li87) |
| Growth | Custom: HIPAA, SLAs, quarterly audits, priority uptime and support | Custom | Contract | [ Ask for Growth pricing](https://closebot.com/plans?fpr=li87) |

Three details sit outside that table and change what you actually pay.

**Annual Business saves $194.** $97 × 12 is $1,164; the yearly price is $970, which works out to about $81 a month.

**The free plan has a real overage rate.** Past 100 replies you pay $0.08 per message, or you move up to a paid plan. Business and Agency include their message costs and let you turn on wallet-based overage protection instead of cutting the agent off mid-conversation.

**Agency message costs are re-billable.** CloseBot bills you $0.012 per message. Each client has a wallet they top up, and those top-ups land in your Stripe account; your own wallet pays CloseBot. The gap between the two is your margin, and you set it.

Two costs sit on top of the subscription. CloseBot V2 requires your own Anthropic or OpenAI API key, so model tokens are billed to you separately by the provider, never by CloseBot. And one reply usually counts as one message, except when you use the Agent Node with the unlimited-potential option unlocked. That mode bills token costs instead, so a single reply can consume several segments. If your agents run long tool chains, budget above the headline rate.

CloseBot's own pages have disagreed on list prices before: the Business plan appears as $97/month in a September 2026 post and as $970/year on the plans page. Check the number at checkout rather than trusting any review, including this one.

## How white is "white label", really?

CloseBot gives you a client portal under your brand plus re-billing through your own Stripe, and it lists HighLevel and HubSpot as native integrations. Its plans page does not say what appears on the Meta or Google permission screen when a client connects an account, and it does not say which domain client notification emails are sent from. Those are the two places white label usually leaks. Get both answers in writing before you promise a client a setup with no trace of your vendor.

The rest of the category handles this differently, and the differences are worth knowing before you sign anything.

**Zaduky publishes its leaks.** At $497 a month with 2,000 pooled messages and unlimited client accounts, its own agency page states that when a client connects Instagram, Facebook, WhatsApp, YouTube or a Google calendar, the permission screen shows the app that asks, and that app is Zaduky's. Emails to clients carry your name as sender but go out from Zaduky's mail address.

**SetSmart hides more of the plumbing.** White label is a mode on its Pro, Scale and Enterprise plans rather than a separate product, with no per-client fee and one shared message quota. Clients get a portal, connect hub, analytics and inbox on your domain, never create a SetSmart account, and reach it through one link you can revoke. Slack alerts arrive under your agency name.

**SetterStack sells the absence of a badge.** Its agency page promises brand, domain and login end to end, "not a 'powered by' badge", and prices nothing publicly.

CloseBot's version of white label is narrower than SetSmart's and better documented than SetterStack's: a portal, a wallet, a markup. It's also the only one of the four built natively around HighLevel and HubSpot, which matters more than the branding if that's where your clients' pipelines already live.

👉 [See how the Agency plan's portal and re-billing are packaged](https://closebot.com/plans?fpr=li87)

## The per-message arithmetic that decides your margin

Cost per 100 messages, calculated from published prices:

| Platform | Base price | Messages included | Per 100 included | Per 100 after the pool |
| --- | --- | --- | --- | --- |
| CloseBot Agency | $397/mo | Metered at $0.012 | $1.20 | $1.20 plus your AI token costs |
| CloseBot Business | $97/mo | Up to 100,000 replies | $0.10 at full volume, $4.85 at 2,000 replies | Wallet overage |
| SetSmart Pro | $97/mo | 1,000 | $9.70 | $10.00 |
| SetSmart Scale | $297/mo | 4,000 | $7.43 | $7.00 |
| SetSmart Enterprise | $797/mo | 15,000 | $5.31 | $4.00 |
| Zaduky | $497/mo | 2,000 | $24.85 | $4.00–$4.98, top-ups that never expire |

The shape of each curve matters more than the headline number.

SetSmart's overage rate on Pro ($10 per 100) is higher than its included rate ($9.70 per 100), so overflowing the smallest plan costs you more per message than buying up. On Enterprise the direction reverses: included messages cost $5.31 per 100, overflow costs $4.00.

Zaduky is the extreme case in both directions. Included messages work out to $24.85 per 100, roughly five times what its own top-up packs charge, so the plan only makes sense if you actually fill the 2,000-message pool. Buy the $497 plan for two clients sending 300 messages each and you're paying for capacity you never touch.

CloseBot Agency is flat and linear: $0.012 a message, no pool to fill, no cliff. That's easy to price into a retainer and easy to explain to a client. It also means your cost scales with success, which cuts both ways.

Run the numbers for your own book before you choose anything. Two clients at 500 messages each is 1,000 messages: $12 in CloseBot message fees plus $397 is $409 a month, or about $205 per client before your own token costs and your time. Charge $300 per client and the platform is a third of your revenue. Charge $800 and it's noise. SetSmart Pro covers the same 1,000 messages for $97, which is $48.50 per client, but you give up the per-message markup and inherit a shared pool that every client draws from.

One wildcard on the CloseBot side: token cost. Two agents sending the same number of replies can burn very different amounts of model credit depending on prompt length, knowledge library size and which model you route to. Measure one live agent for a week before you quote a client a flat monthly fee.

## Who should not buy the Agency plan

**One client, one brand.** At $397 plus $0.012 a message, a single client at 500 messages costs you $403 a month. If that client pays you $500, you're running an agency on a 20% gross margin before tokens. Business at $97 does the same job if you don't need the portal or the markup.

**Clients on neither HighLevel nor HubSpot.** CloseBot's native path runs through those two CRMs. On anything else you're assembling the connection yourself, and a platform with its own CRM built in will be less work.

**Anyone who doesn't want to be the seller of record.** Zaduky spells out the exposure more plainly than most: you own the terms, the invoices, the taxes, the refunds and any chargebacks, and you answer to the platform for whether each client has consent to message people. CloseBot's wallet model puts the client's money into your Stripe account, so the same obligations land on you. If that's not a role you want, sell a referral instead. WhatSetter pays 20% of every payment for 12 months on a 60-day cookie with payouts from $100, and you never touch the client relationship.

**Price transparency matters to you.** Only SetSmart and Zaduky publish complete rate cards. WhatSetter's white label is by appointment, Falka quotes volume tiers on a call, and SetterStack wants a working session. CloseBot publishes plan features and the $0.012 agency rate but has moved its Business price around, so confirm the current figure before you build a pricing model on it.

## Questions agencies actually ask

**Will my clients see CloseBot's brand?**
The client portal is white-labeled on Agency. The permission screen for Meta and Google connections, and the domain client emails are sent from, aren't documented on CloseBot's plans page. Zaduky states openly that its own app name shows on those screens and its mail server sends the emails. Assume nothing until CloseBot confirms your specific setup.

**What happens when the messages run out?**
On Business you can enable wallet-based overage so agents keep replying; on Free you pay $0.08 a message past 100. Agency isn't sold as an included pool at all, it's metered at $0.012, so there's no shared quota to drain and no morning when every client's AI goes silent at once. That failure mode is real elsewhere: Zaduky's own page says all clients' AI stops replying when the pool empties until you buy a package or the month resets.

**Can I set my own prices and take the payment?**
Yes on Agency. Clients top up a wallet that pays into your Stripe account, you decide the markup over $0.012, and CloseBot takes no share of what the client pays you.

**Is there a trial or a refund?**
The free plan costs nothing and needs no card. Agency carries a 7-day trial. The plans page doesn't advertise refunds, so treat the trial as your only exit and test the consent-screen question during it.

**Monthly or annual?**
Annual exists on Business only: $970 against $1,164 monthly. Agency is published as monthly.

## Picking your plan

No client signed yet → Free. Build one agent, watch what a real conversation costs you in tokens.

One client, and you're happy for them to know which platform runs the agent → Business at $97/month, or $970/year if you're keeping it.

Two or more clients you're billing under your own brand → Agency at $397/month. The $0.012 rate is the cheapest published per-message cost in this comparison at $1.20 per 100, and it's the only CloseBot plan where the client relationship is yours.

Compliance, SLAs or a hospital-scale client → Growth, priced on a call.

Two things to confirm before you enter a card: what the Meta and Google permission screens display, and what one of your agents actually costs in model tokens per hundred replies. Those two numbers decide whether your markup is a margin or a subsidy.

👉 [Start the 7-day Agency trial and check the $0.012 re-billing rate](https://closebot.com/plans?fpr=li87)

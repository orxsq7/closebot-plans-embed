# Embeddable AI booking chatbot: can it hold a real slot, what happens after the message cap, and which plan do you need? (CloseBot plans, overage rates and first-year cost)

An embeddable AI booking chatbot takes five minutes to install and considerably longer to choose. The script tag is one line. What decides whether it earns its place is whether it can see live availability and actually hold the slot, what a busy month does to your bill, and whether it fits the stack you already run. CloseBot is worth a serious look if that stack includes HighLevel or HubSpot: the Agency plan runs **$397/month**, the Free plan includes **100 messages a month**, and every paid plan starts with a **7-day trial** and **no refunds** once billing begins.

Below is the full plan table, the three embed shapes you'll be choosing between, six checks worth running before you paste anything, and the arithmetic on year one versus year two.

## Quick pick

> **Small team testing the waters:** the **Free plan** at $0 with 100 messages a month, then $0.08 per message. A week of real traffic tells you whether the agent handles your booking flow or stalls on it.
>
> **Agency reselling AI receptionists:** the **Agency plan at $397/month**. White-label client portal, unlimited agents and sources, and a metered rate of $0.012 per message you can pass straight through to the client.
>
> **A business already inside HighLevel or HubSpot:** a Business plan, priced by the message ceiling you pick, with overage protection drawn from a prepaid wallet.

👉 [Start on CloseBot's Free plan and count your real message volume for a week](https://closebot.com/plans?fpr=li87)

## Every CloseBot plan currently on the plans page

| Plan | What's included | Price | Billing | Sign up |
| --- | --- | --- | --- | --- |
| **Free** | 100 messages/month included; $0.08 per message beyond that; bring your own AI provider key | $0 | Monthly, pay-as-you-go over the cap | [Open the Free plan](https://closebot.com/plans?fpr=li87) |
| **Business** | 500 messages/month base; ceiling can be raised; no per-message charge inside the cap; overage billed at a 2× rate from your wallet | Set by your message ceiling (current figure shown on the plans page) | Monthly | [See Business plan pricing](https://closebot.com/plans?fpr=li87) |
| **Agency** | Unlimited agents and unlimited sources; white-label client portal; re-bill all costs; up to 100k AI replies; metered at $0.012 per message | $397/month | Monthly | [Open the Agency plan signup](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

A note on the Business row: CloseBot doesn't publish one flat Business price. The monthly fee moves with the message ceiling you select, and raising the ceiling lowers your effective per-message cost. The number at checkout depends on the volume you commit to, so it's worth running a week on Free before you pick a tier.

### The parameters that don't fit in the main table

| Item | Detail |
| --- | --- |
| **AI model cost** | Not included. CloseBot V2 requires your own Anthropic or OpenAI API key, and those token charges are billed to you separately by the provider. |
| **Overage, Free** | $0.08 per message past 100. |
| **Overage, Business** | 2× rate, drawn from your wallet. A message past the ceiling costs double what the same message costs inside it. |
| **Metering, Agency** | $0.012 per message, flat, re-billable to clients. |
| **Knowledge storage** | 1MB included (roughly 1,000 pages of text). Add-on blocks run $0.10 to $3.00 per MB per month, cheaper per MB at larger sizes. |
| **Trial** | 7 days on any paid plan before you're billed. |
| **Refunds** | None. |
| **Native integrations** | HubSpot and HighLevel. |

That first row matters more than it looks. On the Free plan your CloseBot bill is $0, but every message your agent sends still burns tokens on your own OpenAI or Anthropic account. Budget for two line items from day one, not one.

## Three shapes of embed, and which one you're actually buying

Every embeddable booking chatbot lands in one of three shapes, and the shape changes your conversion rate more than the model behind it.

**Inline** renders the chat inside a specific container on a specific page. It's the right choice when the conversation is the page, for example a "book a table" or "book a consultation" page where you want the visitor's attention on one task. The constraint to check: most platforms support one inline instance per page, and stacking two on the same page usually breaks the second one.

**Floating** puts a launcher button in a fixed corner and follows the visitor across the site. It suits sites where booking is one of several jobs, since the button stays available without occupying layout space. Corner placement and button colour are usually configurable; the ones that aren't will look like someone else's brand on your site.

**Full page** opens the booking flow as its own view. It's the fallback when your booking flow is long enough that a 400px chat column makes it painful, and it behaves closest to a traditional booking page.

Floating and inline can run on the same site at the same time. That combination covers most cases: a persistent launcher for questions, plus a dedicated inline assistant on the one page where you want bookings to happen.

CloseBot's public pages describe native HubSpot and HighLevel integrations rather than a standalone script tag you paste into a hand-coded site. If your website is served by either platform, the chat surface comes from that layer and CloseBot sits behind it. If it isn't, ask support how the widget gets onto your pages before you pay for anything, and ask which of the three shapes above you get.

## Six checks worth running before you paste the script

**1. Can it read live availability and stop double bookings?** A chatbot that answers questions and then drops a form on you is a FAQ widget with extra steps. Ask for a demo booking on a slot that's already taken. The agent should refuse it and offer the day's open times, not accept it.

**2. Where do card details land?** If the chat takes payment, the card fields should be captured inside a sandboxed iframe served by the payment provider, so they never touch your server. Anything else puts PCI scope on your business.

**3. Does it share rules with your calendar and your phone line?** If you already run an AI phone agent, a chat booking that reads a separate calendar is a double-booking engine. Ask whether the chat and the phone agent draw on the same services, availability and cancellation rules. Some clinic-focused tools advertise exactly this shared rule set; CloseBot's pages don't make that claim, so it's a question for support.

**4. Can you forbid it from inventing prices and policies?** Look for an explicit guardrail that restricts the agent to information it can verify from live data or an API, plus a free-text field for your own banned phrases and tone rules. Without it, a confident wrong answer about your cancellation policy becomes your cancellation policy.

**5. Will it fight with your theme?** Chat widgets break site styling in both directions. The usual fix is Shadow DOM isolation, which walls the widget's CSS off from yours. If a vendor can't tell you how they isolate styles, expect to spend an afternoon on it.

**6. Do unanswered questions become knowledge?** The useful behaviour is a queue: questions the agent couldn't answer land in a review list, you write the answer once, and both chat and any phone agent pick it up. Without that loop you're re-training the same gap every month.

## What a year of CloseBot actually costs

The headline numbers are simple. The second-year numbers are the same as the first, because nothing on the plans page prices year one differently from later years. Budget the recurring rate.

**Free plan.** $0 in CloseBot fees for the first 100 messages a month. At $0.08 per message, a site sending 1,000 messages a month pays **$72/month, or $864/year**, in overage alone, plus your OpenAI or Anthropic tokens. That's fine for a one-person business with low lead volume and a bad fit for anyone running paid traffic.

**Agency plan.** $397/month is **$4,764/year**. Add metered messages at $0.012: 10,000 messages a month is $120/month, or $1,440/year, bringing the total to roughly **$6,204 a year** before AI provider tokens. If you're reselling, that $1,440 is the part you pass to the client, and the white-label portal is what lets you do it without CloseBot's branding on the invoice.

The gap between those two rates is the most useful number in this article. The same message costs **$0.08 on Free and $0.012 on Agency**, a difference of roughly 6.7×. Volume changes which plan is cheaper far more than the base fee does.

**Business plan.** No per-message charge inside your ceiling, and a 2× overage rate outside it. That structure rewards an honest ceiling estimate and punishes an optimistic one, so set it above your worst month rather than your average one.

Two more costs that don't appear in the plan comparison. Knowledge storage beyond the included 1MB runs $0.10 to $3.00 per MB per month, so a 20MB document set adds somewhere between $2 and $60 a month depending on the block size you buy. And the **7-day trial is your only exit**, because CloseBot states plainly that there are no refunds. Seven days is enough to test a booking flow. It is not enough to discover a billing surprise in month three.

👉 [Check the current Agency plan price and what's bundled at $397/month](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87)

## What users actually report

Reviews on Trustpilot and G2 are mixed in a specific way that's worth reading carefully.

The positive pattern is HighLevel users filling a gap. One Trustpilot reviewer in September 2025 described CloseBot as helpful "to do things that GHL AI doesn't do yet." A G2 reviewer praised how fast it responds to new leads and how the pay-as-you-go pricing suits a small business.

The complaints cluster around maturity and support rather than the core product. A November 2025 Trustpilot review called it "too complicated and features are constantly changing," adding that it's "still in early stages and not worth the cost." A June 2025 review described six months of unanswered requests for chatbot history. On G2, one user found the billing dashboard hard to read after the move to a prepaid wallet, and another said early documentation left them without guidance on how to use the product well.

None of that is disqualifying for an agency that can absorb a learning curve. It is a reason to use the trial for its intended purpose and to test support responsiveness in the same week.

## Who shouldn't buy CloseBot

**You have a hand-coded or Squarespace site and no CRM.** CloseBot's documented setup path is the HubSpot and HighLevel integrations. If neither is in your stack, confirm the embedding route in writing before you commit to a paid tier.

**You only need a booking form.** A plain booking page with a calendar is cheaper, faster and has fewer failure modes than a conversational layer on top of it. Add the AI when visitors arrive with questions the form can't answer.

**You need a refund window.** There isn't one. The 7-day trial is the whole safety net.

**You want chat and phone AI governed by one rule set.** Some appointment-driven tools advertise this explicitly. CloseBot's pages don't, so treat it as unconfirmed until support says otherwise.

**You have very low volume and no OpenAI or Anthropic account.** The Free plan is free from CloseBot, not free overall. You'll be paying token costs for a handful of conversations a month.

## Questions people ask before signing up

**Do I need to write code?** On HubSpot or HighLevel, setup goes through the native integration rather than a hand-written script. On anything else, ask support for the exact embed method before paying.

**Does it work with WordPress?** CloseBot's public pages don't document a WordPress plugin or shortcode. If WordPress is your platform, that's a support question, not an assumption.

**Will it clash with my theme's styling?** Not documented on the pages reviewed here. Ask how styles are isolated; Shadow DOM is the answer you want.

**Does the trial need a credit card?** CloseBot states a 7-day trial on any paid plan before you're billed, and doesn't say on its plans page whether a card is required up front. Check at checkout.

**What happens when I pass my message limit?** Free: $0.08 per message. Business: a 2× rate drawn from your prepaid wallet. Agency: $0.012 per message, metered and re-billable.

**Can I get a refund?** No. CloseBot states there are no refunds, so the trial is the decision point.

👉 [Start the 7-day trial on a paid plan and test a real booking end to end](https://closebot.com/plans?fpr=li87)

## Which plan to pick

Run the decision in this order.

If you're an **agency selling AI receptionists to clients**, the Agency plan at $397/month is the only tier with the white-label portal and re-billing, and the $0.012 metered rate is the one you can mark up without the client noticing a bad deal. Take it once you have a second client, not before.

If you're a **business already on HighLevel or HubSpot** with steady lead flow, a Business plan with a ceiling set above your worst month beats the Free plan on both cost and overage risk. A 500-message base with a 2× overage rate punishes underestimating; set the ceiling generously and lower it once you have three months of data.

If you're **testing whether a conversational booking flow works for your business at all**, stay on Free until you've hit 100 messages. That's roughly three conversations a day for a month, which is enough to learn whether the agent books or embarrasses you.

Two things to settle before you enter a card: how the chat gets onto your specific website, and what your AI provider tokens will cost at your expected volume. Neither is on the plan table, and both show up on your statement.

👉 [Compare the Free, Business and Agency plans on CloseBot's pricing page](https://closebot.com/plans?fpr=li87)

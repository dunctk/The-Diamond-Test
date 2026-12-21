# Where free agent use ends

**Who gets a useful result, what triggers the next decision, and who can approve it?**

Public evidence checked 20–21 December 2026. These are advertised offers and documented responses. No authenticated checkout or conversion experiment was performed. Prices are USD. Follow the sources again before quoting current terms.

## Eight founder cases

| Product | How someone tries it | Where money enters | What remains unknown |
|---|---|---|---|
| [Context.dev](context-dev.md) · [keyless launch](https://www.context.dev/blog/web-search-and-scrape-without-an-api-key) · [pricing](https://www.context.dev/pricing) | Basic search/scrape before account or key, subject to rate limits. Authenticated free plan has 1,000 monthly credits. | Account required for advanced options/production; paid credits or subscriptions are separate. | Founder reports ~7% of daily signups from keyless; anonymous-to-paid conversion, costs and retention unknown. |
| [Postiz](postiz.md) · [plans](https://postiz.com/pricing) · [MCP guide](https://postiz.com/mcp) | Hosted trial for seven days. The guide suggests checking connected channels before scheduling. | Hosted plans start at $29/month for five channels. All include MCP, CLI and API. The next plan offers ten channels at $39/month. | Exact prompt at expiry and conversion by client. The hosted comparison excludes self-hosting. |
| [PlugKit](plugkit.md) · [plans](https://www.plugkit.co/) | Seven-day trial with the customer’s existing AI assistant. | $49/month covers five accounts. $97 covers 30, then additional account charges apply. X API costs are passed through separately. | Whether the sixth account prompts an in-chat offer. The public pricing table alone cannot tell us. |
| [PropETL](propetl.md) · [onboarding](https://www.propetl.com/mcp) | Email verification issues a trial licence. Seven days without a card include mapping, validation and download. | A user can select paid access through Stripe. Solo is $48/month. Team adds seats. | Whether the client preserves an unfinished job when the trial expires. |
| [ContextBolt](contextbolt.md) · [terms of the offers](https://contextbolt.com/) | SEO gives seven days and 100 credits. Board gives three days. Both require a card. Bookmarks separately allows 150 free saves. | Trial users are charged unless they cancel. SEO costs $35/month, Board $19. Bookmarks Pro is $6/month. | What the agent displays at credit exhaustion. The three products have separate offers. |
| [Hypit](hypit.md) · [model options](https://hypit.ai/developers/byok/) · [pricing](https://hypit.ai/commercial/pricing/) | The framework is free. Installation includes no generation credits. Customers can use their own model accounts. | Hosted generation is optional. Standalone top-ups start at $15 for 2,000 credits. Plan credits refresh, purchased top-ups carry over. | Which payment path converts best. Using a different model provider may still cost money. |
| [MagicPath](magicpath.md) · [founder interview](https://www.aakashg.com/how-magicpath-added-500k-arr-in-one-week-with-a-chatgpt-plugin-with-founder-pietro-schirano/) | The founder describes ChatGPT covering generation for a demonstrated canvas workflow. | He reported charging $10/month for the surface in that interview. | The free allowance, first blocked action and current price for this integration are unverified. Customer-funded inference does not imply free access. |
| [Oleksandr](alexcodebytes.md) · [launch account](https://dev.to/alexcodebytes/i-deployed-35-mcp-servers-in-10-days-heres-what-nobody-tells-you-about-ai-monetization-4j8h) | The builder described 50 free calls a day per server. | Marketplace Pro offered 5,000 calls for $19/month. Separate x402 endpoints charged per operation. | The builder reported zero users and revenue at that point. There is no evidence that anyone encountered the cap. |

## What the agent actually sees

These are implementation references. Neither publishes conversion evidence here.

- [Gemina MCP](https://www.gemina.co/docs/mcp) allows 1,500 free FileTag calls per month without a card. Structured extraction consumes separate credits. A caller without a plan or trial can get a reason, trial availability and upgrade URL in structured content. A burst limit instead calls for a timed retry. The useful lesson is to distinguish different remedies even when the status code is identical.
- [Conyr error reference](https://conyr.ai/docs/agents/error-codes) shows an MCP monthly-limit response with usage, allowance, reset time and a plan link tagged with the source and reason. A short rate limit gives a retry delay. A paid-only endpoint identifies the required tier. A founder could measure which block led to an upgrade without sending customer queries to checkout.

## Design one upgrade path

For safe, cheap public-data tasks, consider a **keyless evaluation stage** before the first account or trial. Make one genuine job succeed before asking for signup; provide limits and a clear authentication handoff when warranted. Distinguish account creation from payment. Measure whether the agent's demonstrated value produces an attributable human signup and later paid use, not merely a large request count. Compare to account-first onboarding; retain permission gates for private data and actions.

1. **Define the smallest complete win.** Pick the first outcome the buyer can verify. A connection check proves setup. It rarely proves value. If a single answer solves the whole job, test a one-off fee or representative sample instead of manufacturing a monthly need.
2. **Choose the scarce unit.** Use time when repeat value appears quickly, a capacity limit when usage grows with the customer, or metered access when jobs vary materially in cost. Compare against a paid pilot. Distinguish the first payment from later expansion. A free client, an included connector and an externally funded model are separate from free service.
3. **Show the price before consuming a paid resource.** State the remaining allowance, total incremental cost, renewal and cancellation terms. Identify the billing owner. Never turn a spending restriction, transient fault or permissions failure into a sales pitch.
4. **Return a next step the agent can act on.** For a temporary limit give a retry time. For exhausted quota offer the reset or a smaller valid job. For a paid feature state what it unlocks and link to an authorised plan page. Preserve work and avoid repeated prompts. No purchase, trial enrolment or spend increase without authority.
5. **Resume safely.** After entitlement changes, recheck access and whether work already completed. Resume the intended operation once within the user's permission. Preserve results through retries where allowed. Charge once for the agreed unit.

### Proposed example — a search performance tool

Free delivers a sourced diagnosis of one page. Paid monitors that page after a change, compares it with a baseline and flags regressions. The request to keep watching is a natural time to explain the offer. This example is fictional and the price is a hypothesis.

```json
{
  "status": "needs_plan",
  "completed": "one_page_diagnosis",
  "pending": "weekly_monitoring",
  "executed_pending_action": false,
  "charge_now_usd": 0,
  "offer": {"usd_per_month": 12, "unit": "site", "auto_renews": true},
  "alternative": "Keep the diagnosis and run another manual check next week",
  "approval": "billing_owner",
  "upgrade_url": "https://example.com/plans",
  "resume_ref": "job_demo_42"
}
```

Customer wording — “Your diagnosis is ready. Weekly monitoring costs $12 per site each month and renews automatically. You can also check again manually next week. No monitoring has started.”

## Decide whether the boundary works

Follow unique eligible accounts from first verified result to a legitimate paid need, offer delivered, approval, payment, successful continuation and first eligible renewal. Track automatic trial conversions separately from intentional upgrades. A tool response alone does not prove a human saw the message. Distinguish refunds, failed resumes, staff, tests and retries. Keep attribution to the original acquisition channel separate from the executing client.

Compare one changed boundary at a time on comparable cohorts. Use net contribution per eligible account over a common window, including free costs. Track first successes and unwanted charges as guardrails. If nobody reaches the limit, inspect activation and job frequency. If many hit it but few pay, check authority, clarity and alternatives. If buyers pay but fail to resume, fix continuity before changing price.

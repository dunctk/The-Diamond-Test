---
pattern: keyless-agent-acquisition
event_date: "unknown"
checked: "2026-12-21"
evidence: "Founder-reported ~7% of daily signups from keyless tier"
---

# Context.dev — Yahia Bakour

**Let the agent evaluate the capability before the human becomes a lead.**

## Founder move

Context.dev introduced accountless basic web search and scraping on 3 December 2026. Agents can use simple HTTP URLs, the API or hosted MCP without obtaining credentials first. Anonymous use is rate limited; richer options and production use require authentication. The authenticated free plan is a distinct step (1,000 monthly credits at the time checked); paid capacity is a further step.

## Observed

In a screenshot of an X post supplied on 21 December 2026, founder Yahia Bakour (@mynameisyahia) reports that approximately 7% of daily signups originate from the keyless tier. He describes agents discovering the service, evaluating it through multiple requests, then recommending signup to their humans. The original post date and permalink were not visible and have not been independently established. The launch announcement and pricing independently document the offer, not the conversion claim.

## Limits

This is a founder-reported share of signups, not a 7% visitor conversion rate, paid conversion, incremental lift, retained revenue or profitability. No denominator of anonymous callers, cohort size, attribution method, costs or control group is disclosed. Agents' discovery mechanism and independent preference are not measured here. Context.dev already operates search and scraping infrastructure; a new founder cannot assume its reliability, cost structure, brand or existing reach.

## Diamond Test interpretation

Invert the acquisition funnel: discovery -> genuine task completion without credentials -> repeated or advanced need -> agent explains demonstrated value -> human authorises signup -> authenticated success -> separately authorised payment if needed. The agent can become a technical evaluator and internal champion before a human encounters the brand. Keyless is a distribution mechanism, not a durable moat; it only works commercially if the underlying capability wins the job and subsequent value covers anonymous traffic and abuse costs.

## What to copy

Expose one bounded, complete, low-cost public-data operation through a stable HTTP endpoint and, where supported, keyless MCP. Make it discoverable via accurate examples and machine-readable documentation; do not assume any host will automatically discover or allow it. Keep private data, costly execution, mutations and persistent user state behind appropriate permissions. Return remaining allowance, reset or retry guidance, a precise explanation of gated options, a free registration path where applicable and a separate paid path. Never make an agent misrepresent a signup as a purchase or require signup for a result already promised free. After authorised signup, resume the same job without duplicate work or charges. Use caching, bounded input/response sizes, rate limits and abuse monitoring; do not evade client consent or access controls.

## Test for a similar business

Proposed test, not a reported Context.dev experiment: compare account-first versus keyless entry for the same public-data lookup on matched eligible unbranded tasks. In a capped 14-day pilot, target 30 independent eligible sessions per arm, with a $30 total anonymous-service-cost ceiling (adjust to actual economics before launch). Record successful pre-auth jobs, repeat voluntary selection, eligible signup referrals, completed signup, authenticated success, first payment, eligible renewal and contribution after free costs. Link the handoff with a short-lived privacy-preserving referral identifier; distinguish unknown attribution, automated probes, staff and retries. Do not equate requests or IPs with unique people. Example pass gate: at least five independent first wins and two genuinely attributable signup completions in the keyless arm, with higher first-win rate than account-first and plausible break-even under conservative paid conversion assumptions. Stop at cost cap, abuse or unsafe exposure; if signup rises but payment remains unknown, continue only a bounded validation, not scale. Contrast [35 MCP servers](alexcodebytes.md): a free allowance without discovery and actual task wins is not acquisition evidence.

## Sources

- [Keyless launch, 3 December 2026](https://www.context.dev/blog/web-search-and-scrape-without-an-api-key)
- [Pricing and keyless/free/paid boundaries](https://www.context.dev/pricing)
- [Founder X profile](https://x.com/mynameisyahia) — screenshot supplied 21 December 2026; exact post link and date unknown.

[Back to the case library](README.md)

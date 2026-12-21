# The Diamond Test

**If a frontier AI company shipped your core feature for free tomorrow, what would customers still pay you for?**

The Diamond Test is an agent skill for founders choosing what to build, deciding whether to pivot, or working out which parts of an existing business deserve an AI app.

A diamond gets its properties from how its atoms are arranged. A digital business can start with the same public information as everyone else. Its value might come from how it connects the records, catches exceptions and keeps answers current. The test asks whether that work is worth paying for as AI gets cheaper.

## Install

```bash
npx skills add dunctk/The-Diamond-Test
```

Or read the [standalone instructions](SKILL.md) and use them with your agent. No API key or companion skill is required. Access to current sources and analytics helps the agent verify claims.

## Try it

**Find a business**

> Use $diamond-test to find three recurring jobs in independent repair shops that an AI agent would delegate. Include one idea that needs no exclusive dataset. Tell me which experiment to run first.

**Challenge a product**

> Use $diamond-test on my comparison site. Assume browsing and code execution are free. Which part could still earn money, and what evidence would make you walk away?

**Decide whether to combine products**

> Use $diamond-test on my two niche websites. Should they share a ChatGPT app, a backend, a subscription, or none of those? Identify one request that genuinely benefits from both.

## What you get

A decision to **Build, Test, Pivot, Defer or Kill**, the strongest argument against it and an experiment with a stopping rule. The default is a bootstrapped digital business that can start without exclusive data. Supply different constraints when needed.

The skill compares computed knowledge, deterministic computation, execution, interactive workspaces, historical intelligence, verification, persistent state and platform distribution. It names the strongest substitute, compares pricing models and proposes a concrete redesign before ruling an idea out.

The scorecard covers five commercial questions.

| Question | Evidence to look for |
|---|---|
| Is the job worth solving? | Repeated work, real workarounds and the cost of getting it wrong |
| Would an agent choose the tool? | Unprompted selection and correct completions against a strong alternative |
| What survives a model upgrade? | Maintained rules, evidence, permissions or history a rival must reproduce |
| Who pays? | A budget owner, a payment event and evidence of repeat use |
| Can it make money? | Contribution after support, free usage, acquisition and maintenance |

## [Where free agent use ends](examples/monetisation.md)

Compare eight founder offers and two documented agent responses. Design the first useful free result, the paid next step and how the agent continues after approval.

## [Case library](examples/README.md)

Start with three distinct founder playbooks.

- [Context.dev](examples/context-dev.md) lets agents evaluate a real capability before account creation, then refer the human to signup. The founder reports about 7% of daily signups from keyless use; paid conversion is unknown.

- [Postiz](examples/postiz.md) lets an agent take a recurring action across connected accounts. See why a company revenue milestone is different from revenue caused by MCP.
- [MagicPath](examples/magicpath.md) gives ChatGPT users a canvas to inspect and edit their work. See how to test the idea without assuming directory promotion or free inference.

Explore [Hypit’s video runtime](examples/hypit.md), [ContextBolt’s saved context](examples/contextbolt.md), [PlugKit’s account pricing](examples/plugkit.md), [PropETL’s validation rules](examples/propetl.md) and [a launch with 35 servers and no reported users](examples/alexcodebytes.md).

The [case library](examples/README.md) keeps founder playbooks separate from competitive context, including [what happens when a platform packages your workflow](examples/claude-finance.md). Each case identifies limits and proposes an experiment.

## A fictional worked example

A shop sells a valve labelled “fits M2”. A manufacturer bulletin limits it to a particular range of serial numbers. A shopping assistant can find the cheapest valve. A repair workshop might pay for a tool that catches the wrong order before dispatch.

[Read the worked example](examples/spare-parts.md) for a sample verdict, six test cases, break-even maths and a paid pilot. All figures are illustrative.

## Related skills

- [Obvious in Retrospect](https://github.com/dunctk/obvious-in-retrospect) helps uncover overlooked ideas. Run it first when you need more options, then use The Diamond Test to challenge the business case.
- [Computed Knowledge SEO](https://github.com/marketingskills/computed-knowledge-seo) helps turn useful combinations of data into publishable facts.
- [Marketing Skills](https://github.com/marketingskills) collects more tools for product, search and growth.

Created by [Duncan Trevithick](https://github.com/dunctk) · [MIT licence](LICENSE)

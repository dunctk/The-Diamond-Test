---
pattern: validation
event_date: "2026-12-20"
checked: "2026-12-20"
evidence: "$98 trailing 30-day revenue, no active subscriptions"
---

# PropETL — Moez Sr.

**Catch costly data import errors**

## Founder move

PropETL offers spreadsheet mapping and validation for Yardi Voyager imports through MCP. Its site advertises 5,204 validation rules across 306 modules. One check catches a dependency on missing owner records. A trial lets an operator test a file before committing.

## Observed

The Solo plan was advertised at $48 monthly. The Stripe-connected TrustMRR page showed $98 over the preceding 30 days and no active subscriptions. It showed no MRR figure.

## Limits

Rule counts are vendor claims. The snapshot cannot tell us whether receipts came from MCP, an older offer or another service. It does not show churn or establish that a listed price was paid.

## Diamond Test interpretation

This is a plausible example of compiling domain knowledge into repeatable checks. Commercial viability depends on how often the check prevents expensive rework and who controls the import budget.

## What to copy

Start with one permitted schema and one recurring failure. Version the rule, return a row-level explanation and abstain on unknown versions. Do not assume access to proprietary schemas. Compare occasional per-file charges with a subscription.

## Test for a similar business

Use de-identified historical files with known outcomes and a holdout set. Measure missed errors, false blocks and time to a successful import against the existing validator. Offer paid checks on the next batch. If the check adds nothing or there is no second batch, stop the subscription plan.

## Sources

[Connector and pricing](https://www.propetl.com/mcp) · [TrustMRR](https://trustmrr.com/startup/propetl)

[Back to the case library](README.md)

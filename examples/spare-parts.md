# Worked example — will this spare part fit?

This fictional case uses invented inputs and prices. The thresholds are proposed decisions, not observed conversion rates.

> I run a site that ranks for coffee machine repairs. Should I launch a paid AI app for finding spare parts?

## Decision

**Test a compatibility check with repair workshops.** Keep the repair pages. Defer a general shopping app. A technician ordering parts for several machines a day has a reason to run the check repeatedly. A household replacing a valve once may never come back.

**What could overturn this?** A supplier might already guarantee fit at checkout and cover the cost of returns. Check that first.

## Try to replace the product

Imagine a free shopping assistant that reads every public parts catalogue and compares prices. The remaining question is whether a part fits a particular production run. The useful work is reconciling model aliases, serial ranges, revision notices and withdrawn parts, then invalidating old answers when a bulletin changes.

If a freely accessible manufacturer lookup already does this across the workshop's machines, test that as the baseline. Drop the product if a cheap integration matches it.

## Test one claim

Suppose bulletin B7 lists valve V4 for the M2 machine from serial 5000 to 5999 inclusive. A shop page says only “fits M2”. For the exercise, assume B7 is current and authoritative for this model.

| Request | Expected result | Why |
|---|---|---|
| M2, serial 5000, V4 | Fits | Lower boundary included |
| M2, serial 5999, V4 | Fits | Upper boundary included |
| M2, serial 6000, V4 | Outside supported range | Avoid a false match |
| M2, missing serial, V4 | Ask for serial | Model alone is insufficient |
| M2, serial 5200, V4, bulletin withdrawn | Unknown | Evidence expired |
| How do I descale an M2? | No call | Different task |

For a missing serial, the proposed `check_part_fit` tool could return

```json
{
  "status": "needs_input",
  "missing": ["serial_number"],
  "reason": "Fit depends on production run",
  "source": "B7"
}
```

## Economics and evidence

Assume £25 net per workshop per month, £5 variable cost per workshop and £300 monthly fixed costs including owner time and free lookups. Contribution is £20 and break-even is 15 paying workshops. If support adds £10 per account, that doubles to 30. Neither calculation demonstrates demand.

| Question | Current evidence |
|---|---|
| Demand | Search visibility reported, repeat workshop need unknown |
| Agent selection | Unknown until tested without naming the tool |
| Durability | Depends on access to revision history and update cost |
| Payment | No commitments |
| Contribution | Conditional on assumed costs |

## Two-week test

Cap external spend at £100. First confirm permission to use the bulletins. Compare a browsing agent with and without the tool on 40 independently labelled requests, including 10 missing or conflicting records and 10 unrelated questions. Randomise order and use fresh sessions. Track correct actions, voluntary calls, false fits, abstentions, time and cost.

Require zero false fits, at least 18 correct answers on the 20 answerable cases and either four more correct actions overall or equal accuracy at half the cost. Treat this as a pilot, not a reliability guarantee.

Separately offer ten workshops a manually checked £25 pilot. Continue if at least two pay and use it twice. If workshops pay but agents rarely choose the tool, test direct ordering software integration. If the technical test passes but nobody pays, stop building and investigate who bears return costs.

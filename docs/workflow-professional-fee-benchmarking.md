# Professional fee benchmarking

## Why did one firm bill 13.7% more per associate hour in Del Monte?

Morrison & Foerster represented the unsecured creditors’ committee in
Saks Global and Del Monte Foods. Both matters disclosed associate rates
of $895 to $1,495. In May 2026, the firm billed **$1,172.08 per associate
hour in Saks and $1,332.67 in Del Monte**, a 13.7% difference.

The distribution of work matters. Associates at $1,385 an hour or above
accounted for 24.9% of the associate hours in Saks and 66.3% in Del Monte.

| May 2026, USD | Saks Global | Del Monte Foods |
| --- | ---: | ---: |
| Source of the rate range | [Retention application, Dkt. 1092, p. 7](https://elevenflo.com/api/search/open/621d152a-ef33-4f09-bf59-2d1a19dbd3e9/?page=7) | [Rate notice, Dkt. 893, p. 2](https://elevenflo.com/api/search/open/90b6e21c-8939-4301-992a-47f86e9d656c/?page=2) |
| May billing roster | [Dkt. 3007, p. 12](https://elevenflo.com/api/search/open/56d82d96-4f48-41b5-a5c7-bd8c56318c91/?page=12) | [Dkt. 1674, p. 2](https://elevenflo.com/api/search/open/383bd745-b73a-4305-8c60-448eb3c05148/?page=2) |
| Statement filed | July 6, 2026 | June 25, 2026 |
| Associate rows | 18 | 4 |
| Associate hours | 840.8 | 147.9 |
| Hours at $1,385 or above | 209.3 | 98.1 |
| Gross associate fees | $985,483.50 | $197,102.50 |
| Hours-weighted printed rate | $1,172.08 | $1,332.67 |
| Gross fees per matched hour | $1,172.08 | $1,332.67 |

The two rates agree here because each row’s gross fees equal its printed
rate multiplied by its hours. Both statements show separate reductions at
the firm level. Leave them at that level unless the filing allocates them to
timekeepers. The court’s allowance is a separate question.

## Reproduce the comparison

Call `describe_dataset` on `fee-timekeepers`. Use the service dates for
May. Filtering on the filing month would miss one or both statements.

Run this `aggregate_dataset` request on Pro. It restricts the comparison to
[Saks](https://elevenflo.com/cases/saks-global-enterprises-llc-110) and
[Del Monte](https://elevenflo.com/cases/del-monte-foods-corporation-ii-inc-2115).
On Free, replace `group_by` with `[{"field":"title_band"}]` to get one
pooled associate benchmark across the two cases. The 22 rows total
988.7 hours and $1,182,586 in gross fees, or **$1,196.10 per hour**.

```json
{
  "dataset": "fee-timekeepers",
  "where": [
    {"field": "case_id", "op": "in", "value": [110, 2115]},
    {"field": "professional_family", "op": "eq", "value": "Morrison & Foerster"},
    {"field": "retained_by", "op": "eq", "value": "ucc"},
    {"field": "application_type", "op": "eq", "value": "monthly"},
    {"field": "currency_code", "op": "eq", "value": "USD"},
    {"field": "period_start_date", "op": "between", "value": ["2026-05-01", "2026-05-31"]},
    {"field": "period_end_date", "op": "between", "value": ["2026-05-01", "2026-05-31"]},
    {"field": "title_band", "op": "eq", "value": "Associate"}
  ],
  "group_by": [{"field": "case_name"}],
  "metrics": [
    {"name": "roster_rows", "fn": "count"},
    {"name": "hours_billed", "fn": "sum", "field": "hours"},
    {"name": "higher_rate_hours", "fn": "sum", "field": "hours",
     "where": [{"field": "hourly_rate_amount", "op": "gte", "value": 1385}]},
    {"name": "gross_fees", "fn": "sum", "field": "fees_amount"},
    {"name": "printed", "fn": "weighted_avg", "field": "hourly_rate_amount", "weight_field": "hours"},
    {"name": "effective", "fn": "weighted_avg", "field": "effective_hourly_rate", "weight_field": "hours"}
  ]
}
```

Divide `higher_rate_hours` by `hours_billed` for the share at or above
the threshold. Check for missing or combined printed rates before attributing
the rest to lower rates. To compare multiple firms across debtor and committee
engagements in one call, filter `professional_family` with `op: "in"`
alongside `liabilities_range` and group by `professional_family`,
`retained_by` and `title_band` on Pro (or by `retained_by` and `title_band`
on Free).

## Check the calculation

- **Printed rate.** Weight each single printed hourly rate by the positive
  hours on that row. A combined rate range cannot supply a single rate.
- **Effective rate.** Divide billed fees by hours using only rows with
  both a fee amount and positive hours. A row with hours but no fees
  contributes to neither side. A recorded zero fee can still contribute
  hours. Row-level discounts can make this rate differ from the printed rate.
- **Coverage.** Read `effective_n`, `effective_excluded_rows` and
  `effective_excluded_weight` alongside the corresponding `printed`
  fields. Check each contributing count plus excluded rows against
  `roster_rows` and flag any gap. Both rates use all 22 rows here. Only
  positive hours on rows missing the rate or
  fee add to that metric’s excluded weight. Dividing separate fee and hour
  totals can understate the rate when fees are missing.
- **Overlap.** Keep one currency and one application type or a single
  `fee_application_id`. Monthly statements can overlap. If
  `overlapping_periods_detected` is true, inspect the applications on
  Pro and resolve duplicate periods before reporting totals or rates.
  A statement spanning several months cannot establish one month’s fees
  without a breakdown.

These rosters show historical work. They cannot establish current
employment or a quote for a new engagement. Use `read_document_pages`
to check the rate schedules, monthly statements and any fee orders.
Review flat fees, transaction fees and caps separately.

## Price and access

Free accounts include 50 MCP credits a week and can run grouped
benchmarks by title band, court or liabilities range. Pro includes
3,500 credits a week for $99 per seat per month and adds named firm and case
grouping and individual rows. See [pricing](https://elevenflo.com/pricing).

## Connect your client

Set up [ChatGPT](https://elevenflo.com/docs/mcp/setup#chatgpt),
[Claude Desktop](https://elevenflo.com/docs/mcp/setup#claude-desktop),
[Harvey](https://elevenflo.com/docs/mcp/setup#harvey),
[Claude Code](https://elevenflo.com/docs/mcp/setup#claude-code) or
[Codex CLI](https://elevenflo.com/docs/mcp/setup#codex-cli). Substitute
the firms and service dates in the prompt.

## Prompt

```text
Use ElevenFlo to compare [FIRMS] for work performed from [START] through
[END]. Use monthly USD fee-timekeepers and comparable client roles. Show
the share of hours by title band, the hours-weighted printed rate, billed
fees per matched hour and the excluded rows and hours for each rate.
Flag missing rates and overlapping periods. On Free, give a pooled summary
by title band and court.

On Pro, compare named firms by `professional_family`, `retained_by` and case.
Verify roles in professional-retentions. Separate requested, noticed and
approved rates in professional-retention-rates and flag non-hourly terms in
professional-retention-fee-terms. Report cumulative requested and allowed
amounts from fees-by-professional separately from monthly roster figures. Cite
the relevant filing and order pages.
```

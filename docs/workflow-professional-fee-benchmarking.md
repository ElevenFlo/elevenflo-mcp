# Professional fee benchmarking

## What does a restructuring firm charge, how does it staff engagements, and how do effective rates compare?

ElevenFlo MCP answers from retention filings, monthly and final fee statements,
and court fee orders using `professional-retentions`,
`professional-retention-rates`, `professional-retention-fee-terms`,
`fee-timekeepers` and `fees-by-professional`.

Comparing printed rate ranges alone misses how staffing mix drives effective
hourly cost. In May 2026, Morrison & Foerster served as unsecured creditors'
committee counsel in both Saks Global and Del Monte Foods under the same
disclosed associate rate range ($895-$1,495), yet its hours-weighted associate
billing rate differed by 13.7% across the two engagements.

## Worked example

Free accounts can establish the comparison population and compute grouped
hours-weighted rates by `title_band`, court, liabilities bracket or service
period using `aggregate_dataset`. Named firm comparisons, case-level grouping
and row reads (`search_dataset`) require ElevenFlo Pro.

For Morrison & Foerster as unsecured creditors' committee counsel in May 2026
monthly USD fee statements:

| Metric | Saks Global | Del Monte Foods |
| --- | ---: | ---: |
| Disclosed associate rate range | $895-$1,495 | $895-$1,495 |
| Associates in monthly billing roster | 18 | 4 |
| Associate hours billed | 840.8 | 147.9 |
| Gross associate billing | $985,484 | $197,103 |
| Hours-weighted associate rate | $1,172 | $1,333 |

Sources: Saks Global retention filing and May 2026 monthly fee statement (filed
July 6, 2026); Del Monte Foods rate notice and May 2026 monthly fee statement
(filed June 25, 2026). Figures are gross billed amounts before voluntary
adjustments and court fee allowances.

## Reproduce the hours-weighted rate query

Call `describe_dataset` on `fee-timekeepers` first, then run `aggregate_dataset`
with `weighted_avg` and `weight_field: "hours"`.

Filter on `period_start_date` and `period_end_date` rather than `date_filed` so
monthly statements covering the same service period align even when filed in
different months (for example, Saks's May statement was filed July 6 while Del
Monte's was filed June 25). Pin `application_type` to `"monthly"` (or pin one
`fee_application_id`) so monthly statements are not double-counted against
interim or final fee applications, and pin `currency_code` to `"USD"`.

```json
{
  "dataset": "fee-timekeepers",
  "where": [
    {"field": "application_type", "op": "eq", "value": "monthly"},
    {"field": "currency_code", "op": "eq", "value": "USD"},
    {"field": "period_start_date", "op": "between", "value": ["2026-05-01", "2026-05-31"]},
    {"field": "period_end_date", "op": "between", "value": ["2026-05-01", "2026-05-31"]},
    {"field": "title_band", "op": "eq", "value": "Associate"},
    {"field": "organization_name", "op": "contains", "value": "Morrison & Foerster"}
  ],
  "group_by": [{"field": "case_name"}],
  "metrics": [
    {"name": "rows", "fn": "count"},
    {"name": "hours_billed", "fn": "sum", "field": "hours"},
    {"name": "gross_fees", "fn": "sum", "field": "fees_amount"},
    {"name": "nominal_weighted_rate", "fn": "weighted_avg", "field": "hourly_rate_amount", "weight_field": "hours"},
    {"name": "effective_weighted_rate", "fn": "weighted_avg", "field": "effective_hourly_rate", "weight_field": "hours"}
  ]
}
```

## Separate nominal and effective rates, and read the exclusions

- `hourly_rate_amount` is the printed scalar billing rate on the roster.
  `weighted_avg` over `hourly_rate_amount` with `weight_field: "hours"` gives
  the hours-weighted nominal printed rate.
- `effective_hourly_rate` is `fees_amount / hours` where both are present and
  `hours > 0`. `weighted_avg` over `effective_hourly_rate` with
  `weight_field: "hours"` uses exact `fees_amount` in the numerator and sums
  only the matched rows' hours in the denominator. It differs from the nominal
  rate when discounts or write-offs appear on the roster.
- Check `<metric>_n`, `<metric>_excluded_rows` and `<metric>_excluded_weight`
  in every result. Rows that carry hours without corresponding fees are excluded
  from both numerator and denominator so missing fee cells never depress the
  calculated effective rate, and the excluded row count and excluded hours are
  reported beside the metric.
- Check `overlapping_periods_detected`. Even within `application_type: "monthly"`,
  amended or overlapping monthly statements for the same firm and case can
  overlap; when that occurs, the response sets `overlapping_periods_detected: true`
  so you can inspect individual `fee_application_id` rows with `search_dataset`.

## Coverage and limits

- `fee-timekeepers` carries historical billing evidence from filed rosters and
  time entries, not current employment, bar status or prospective market rates.
- Combine `fee-timekeepers` with `professional-retention-rates` and
  `professional-retention-fee-terms` for disclosed rate schedules, monthly flat
  fees, transaction fees and caps, and use `fees-by-professional` for requested
  versus court-allowed totals.
- Verify quoted figures against the cited fee statements and retention or fee
  orders using `read_document_pages`.

## Price and access

Free accounts include 200 MCP credits a month and can run cohort
`aggregate_dataset` benchmarks (for example, grouped by `title_band`, court or
liabilities range). Pro is $99 per seat per month with 10,000 credits and
unlocks named firm and case grouping plus row reads across all fee datasets.
See [pricing](https://elevenflo.com/pricing).

## Connect your client

Set up [ChatGPT](https://elevenflo.com/docs/mcp/setup#chatgpt),
[Claude Desktop](https://elevenflo.com/docs/mcp/setup#claude-desktop),
[Harvey](https://elevenflo.com/docs/mcp/setup#harvey),
[Claude Code](https://elevenflo.com/docs/mcp/setup#claude-code) or
[Codex CLI](https://elevenflo.com/docs/mcp/setup#codex-cli), then fill in the
firms, case size and service period.

## Prompt

```text
Use ElevenFlo MCP to compare [FIRM A], [FIRM B] and [FIRM C]'s restructuring
billing rates in chapter 11 cases with more than $1 billion in reported
liabilities for service periods in [START DATE] through [END DATE].

1. Start with professional-retentions to identify each firm's engagements and
   separate debtor counsel from unsecured creditors' committee counsel.
2. Pull disclosed rate ranges and non-hourly terms from
   professional-retention-rates and professional-retention-fee-terms.
3. In fee-timekeepers, filter application_type to "monthly", currency_code to
   "USD", and period_start_date/period_end_date to the service period. Compute
   hours-weighted nominal rates (hourly_rate_amount) and hours-weighted
   effective rates (effective_hourly_rate) with weight_field "hours" by firm
   and title_band. Report contributing rows, excluded_rows, excluded_weight,
   staffing mix by hours share, and whether overlapping_periods_detected is true.
4. Pull total requested and court-allowed fees from fees-by-professional.
5. Cite the underlying retention orders, fee statements and fee orders, and
   state any coverage gaps, missing fee rows or overlapping periods.

Free accounts: run the cohort summary grouped by title_band and court first,
and note where Pro is required for named firm and case breakdowns.
Report only what the court filings state.
```

# Claim transfers and court dispositions

## Which transferred claims encountered objections, reductions, disallowances or surviving duplicate claims?

ElevenFlo MCP answers from Rule 3001(e) transfer notices linked to the claims
register and court claim-objection orders in the `claim-transfers` dataset.

Connecting a transfer notice to the underlying claim's objection timeline and
court disposition avoids two common research errors:

1. **Missing a surviving duplicate claim.** In Party City's 2024 chapter 11
   case, Claim 786 ($1,032,997) was transferred at Dkt. 1005. The court later
   disallowed duplicate claims at Dkt. 2205 (page 2) and identified Claim 786
   as disallowed with Claim 788 surviving (page 8). Reading only a disallowed
   flag without `claim_court_surviving_claim_number` leaves a misleading
   impression of total loss.
2. **Confusing pre-transfer and post-transfer objections.** In Party City,
   Claim 2618 had an objection filed on June 24, 2026 (Dkt. 2051), was
   transferred on August 21, 2026 (Dkt. 2102), and had the objection sustained
   on August 26, 2026 (Dkt. 2115). Comparing `claim_objection_date_filed` and
   `claim_court_order_date_filed` against the transfer's `date_filed` shows
   that the objection preceded the transfer (`claim_objection_timing: "before_transfer"`)
   while the order entered afterward.

## Worked example

Free accounts can aggregate `claim-transfers` by `claim_objection_timing`,
`claim_court_disposition`, court or transfer date using `aggregate_dataset`.
Named buyer, case and claim rows (`search_dataset` or grouping by
`buyer_family` or `case_name`) require ElevenFlo Pro.

Run two bounded `search_dataset` calls and combine the rows: the first
retrieves active transfers from the last 90 days that already have a matched
court disposition (including disallowances with surviving duplicate claims), and
the second retrieves active transfers with a post-transfer objection (including
pending objections without an entered order yet):

```json
{
  "dataset": "claim-transfers",
  "where": [
    {"field": "is_latest_transfer", "op": "eq", "value": true},
    {"field": "status", "op": "nin", "value": ["withdrawn", "superseded"]},
    {"field": "date_filed", "op": "gte", "value": "2026-09-15"},
    {"field": "claim_court_disposition", "op": "exists", "value": true}
  ],
  "select": [
    "case_name",
    "claim_number",
    "buyer_family",
    "date_filed",
    "claim_amount_usd",
    "status",
    "claim_match_basis",
    "register_status",
    "register_refreshed_at",
    "claim_objection_date_filed",
    "claim_objection_timing",
    "claim_objection_docket_entry_number",
    "claim_objection_document_url",
    "claim_court_order_date_filed",
    "claim_court_disposition",
    "claim_court_disposition_derived",
    "claim_court_modified_amount_usd",
    "claim_court_surviving_claim_number",
    "claim_court_order_docket_entry_number",
    "claim_court_order_document_url"
  ],
  "sort": [{"field": "date_filed", "direction": "desc"}],
  "limit": 25
}
```

```json
{
  "dataset": "claim-transfers",
  "where": [
    {"field": "is_latest_transfer", "op": "eq", "value": true},
    {"field": "status", "op": "nin", "value": ["withdrawn", "superseded"]},
    {"field": "date_filed", "op": "gte", "value": "2026-09-15"},
    {"field": "claim_objection_timing", "op": "eq", "value": "after_transfer"}
  ],
  "select": [
    "case_name",
    "claim_number",
    "buyer_family",
    "date_filed",
    "claim_objection_date_filed",
    "claim_objection_timing",
    "claim_objection_docket_entry_number",
    "claim_objection_document_url",
    "claim_court_disposition",
    "claim_court_order_document_url"
  ],
  "sort": [{"field": "date_filed", "direction": "desc"}],
  "limit": 25
}
```

## Key fields and distinctions

- **Transfer objection vs. claim objection:** `status` (`objected`, `withdrawn`,
  `superseded`, `defective`, `no_objection_recorded`) tracks objections to the
  Rule 3001(e) transfer notice itself. `claim_objection_*` and `claim_court_*`
  track objections and court orders targeting the underlying filed claim.
- **Chronology:** `claim_objection_timing` compares `claim_objection_date_filed`
  against the transfer notice `date_filed`: `before_transfer`, `after_transfer`,
  `same_day` or `unknown`. Check `claim_court_order_date_filed` separately
  because an order can enter after a transfer on an earlier objection.
- **Surviving claims:** `claim_court_surviving_claim_number` is populated only
  when the court order explicitly prints a surviving or replacement claim number
  while disallowing or expunging the transferred claim. It is never inferred
  across debtors by claim number alone.
- **Directly stated vs. derived dispositions:** `claim_court_disposition_derived`
  is `false` when the schedule row states the disposition directly and `true`
  when derived from order-level relief or a sum of printed parts.

## Coverage and limits

- `claim_objection_timing: "unknown"` and null `claim_court_disposition` reflect
  unlinked claims (`claim_match_basis` other than `claim_number`,
  `schedule_number` or `parent_claim`), cases whose claims register is not yet
  covered, or claims without a matched objection row. They never establish that
  no objection or order was filed.
- Check `claim_match_basis`, `register_line_count` and `register_refreshed_at`
  beside every disposition, and read the linked objection and order PDFs with
  `read_document_pages` before relying on any reduction, disallowance or
  surviving claim number.

## Price and access

Free accounts include 200 MCP credits a month and can run grouped counts by
`claim_objection_timing`, `claim_court_disposition` and date. Pro is $99 per
seat per month with 10,000 credits and unlocks buyer-family grouping and row
reads. See [pricing](https://elevenflo.com/pricing).

## Prompt

```text
Use ElevenFlo MCP to identify claims transferred during the last 90 days in
active chapter 11 cases using claim-transfers (filter is_latest_transfer to
true and exclude withdrawn and superseded transfer notices).

1. Group by buyer_family (Pro) or claim_objection_timing and
   claim_court_disposition (Free cohort view) to measure how many transferred
   claims have matched claim objections and court dispositions versus unknown
   or unlinked status.
2. For matched claims, separate pre-transfer objections
   (claim_objection_timing = "before_transfer") from post-transfer objections
   (claim_objection_timing = "after_transfer"), and keep transfer-notice
   objections (status = "objected") separate from claim objections.
3. Flag reductions (claim_court_modified_amount_usd), disallowances or
   expungements, and any printed surviving claim number
   (claim_court_surviving_claim_number). Note whether
   claim_court_disposition_derived is true.
4. Open the linked claim_objection_document_url and
   claim_court_order_document_url with read_document_pages to verify the
   schedule row and page number, and state register coverage and freshness
   (claim_match_basis and register_refreshed_at).
```

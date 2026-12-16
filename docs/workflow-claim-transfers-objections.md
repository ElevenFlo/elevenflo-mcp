# Claim transfers and court dispositions

## Was the objection filed before or after the transfer?

A buyer can take a claim while an objection is pending. Compare three filing
dates before describing what happened to the claim. A Rule 3001(e)
transfer notice has its own objection process, recorded separately in
`status`.

In [Party City’s 2024 case](https://elevenflo.com/cases/party-city-holdco-inc-2024-133),
the court ruled on Claim 2618 five days after the notice of transfer.

| Date in 2026 | Event | Filing |
| --- | --- | --- |
| June 24 | The trustee listed Claim 2618 in a duplicate-claim objection. | [Dkt. 2051, p. 17](https://elevenflo.com/api/search/open/a6fe2ba5-0df7-4668-9ba8-1880f55cc581/?page=17) |
| August 21 | A transfer notice identified Claim 2618. | [Dkt. 2102, p. 1](https://elevenflo.com/api/search/open/7c665ad8-0e10-4b3c-9785-2b780f051877/?page=1) |
| August 26 | The court disallowed and expunged the duplicate. The schedule pairs Claim 2618 with surviving Claim 281. | [Dkt. 2115, p. 2](https://elevenflo.com/api/search/open/79a57064-2c89-4b07-808f-6ed27ee66132/?page=2) and [p. 5](https://elevenflo.com/api/search/open/79a57064-2c89-4b07-808f-6ed27ee66132/?page=5) |

The objection came first (`before_transfer`). Only the order came later.
A surviving claim can even be against a different debtor. [Dkt. 1005, p. 1](https://elevenflo.com/api/search/open/8a7a33f4-47f2-41ef-8062-d0c4da063a0f/?page=1)
lists $1,032,997 as the amount of Claim 786 on its transfer notice. The court’s
[order at Dkt. 2205, p. 2](https://elevenflo.com/api/search/open/828362cc-156d-4eaf-aff3-722ae06d8a12/?page=2)
and [schedule on p. 8, row 41](https://elevenflo.com/api/search/open/828362cc-156d-4eaf-aff3-722ae06d8a12/?page=8)
pair disallowed Claim 786 against Party City Holdings Inc. with surviving
Claim 788 against Party City Corporation. The schedule establishes which
claim survived this order. It leaves any later recovery open.

## Screen a 90-day filing window

Run `describe_dataset` on `claim-transfers`. This example covers notices
filed June 1 through August 29, 2026, inclusive, in case 133. It includes
the notice for Claim 2618. The earlier notice for Claim 786 falls outside
this window. Orders can fall outside it too.

On Free or Pro, use `aggregate_dataset` to count the latest observed
transfers by the timing of the latest matched claim objection.

```json
{
  "dataset": "claim-transfers",
  "where": [
    {"field": "case_id", "op": "eq", "value": 133},
    {"field": "date_filed", "op": "between", "value": ["2026-06-01", "2026-08-29"]},
    {"field": "is_latest_transfer", "op": "eq", "value": true},
    {"field": "status", "op": "nin", "value": ["withdrawn", "superseded"]}
  ],
  "group_by": [{"field": "claim_objection_timing"}],
  "metrics": [{"name": "transfers", "fn": "count"}]
}
```

The filings establish the chronology above. Where seller identities are
withheld or a match is unavailable, timing can be unknown even for a
claim with a court order.

On Pro, read the same population once with `search_dataset`. An objection
filed after transfer can also have a court order. Adding separate searches
for those two conditions would count that transfer twice.

```json
{
  "dataset": "claim-transfers",
  "where": [
    {"field": "case_id", "op": "eq", "value": 133},
    {"field": "date_filed", "op": "between", "value": ["2026-06-01", "2026-08-29"]},
    {"field": "is_latest_transfer", "op": "eq", "value": true},
    {"field": "status", "op": "nin", "value": ["withdrawn", "superseded"]}
  ],
  "select": [
    "id", "case_id", "claim_number", "buyer_family", "date_filed",
    "document_id", "docket_entry_number", "status", "transfer_scope",
    "claim_amount_usd", "amount_scope", "amount_valuation",
    "claim_match_basis", "matching_claim_record_count", "claim_id",
    "claim_objection_timing", "claim_objection_date_filed",
    "claim_objection_docket_entry_number", "claim_objection_document_url",
    "claim_court_order_date_filed", "claim_court_order_docket_entry_number",
    "claim_court_order_document_url", "claim_court_disposition",
    "claim_court_disposition_derived", "claim_court_modified_amount_usd",
    "claim_court_surviving_claim_number"
  ],
  "sort": [{"field": "date_filed", "direction": "desc"}],
  "limit": 25
}
```

Follow each `next_cursor` with the same filters until it is absent. Keep
one row per `id` if you retry a page. Group by `buyer_family` and keep
unknown buyers separate. To narrow the example to Bradford Capital, add
`{"field":"buyer_family","op":"contains","value":"Bradford Capital"}`
to both `where` lists.

For a single match, use the returned `claim_id` as the `id` filter in
`claims` with the same `case_id`. Check the debtor and `claim_scope`.
A split can refer to several records. A parent match identifies the
entire parent claim even if the notice transfers only a portion.
Leave an absent link unresolved. The same claim number can recur across
debtors, and a scheduled amount can also appear on a filed proof.

## Check the evidence

- `is_latest_transfer` selects the latest observed transfer of an identified
  claim across the available history. A later transfer can remove a claim
  from this screen. Verify ownership separately. Count distinct `document_id`
  values for notices because one notice can transfer several claims.
- `status` applies to the notice. Flag defective or partially withdrawn
  notices separately. The amount may cover a whole claim even if only a
  portion transferred. The amount on a notice does not establish a price.
- `claim_objection_timing` can be `before_transfer`, `after_transfer`,
  `same_day` or `unknown`. The latest match can omit earlier objections.
  Compare the order date separately. Keep an unknown match or missing
  ruling unresolved. Check the match basis and matching record count.
  Where an objection is matched, the order refers to that same matter.
  Check the full docket for earlier objections and their outcomes.
- Read `claim_court_disposition` before interpreting the modified amount.
  A reduction requires `reduced`. A derived outcome can reflect an order
  granting relief by reference or a sum of printed amounts. Verify the
  affected debtor and any surviving number on the order schedule.
- For the objection and order, pass `case_id` and the cited docket numbers
  as `docket_entry_numbers` to `list_docket_entries`. Pass the matching
  document’s `document_id` and page numbers to `read_document_pages`.

## Price and access

Free accounts include 50 MCP credits a week and can group transfers by
objection timing, court disposition and date. Pro includes 3,500 credits a week
for $99 per seat per month and adds buyer-family grouping and individual
rows. See [pricing](https://elevenflo.com/pricing).

## Prompt

```text
Use ElevenFlo to screen the latest observed transfers in [CASES] during
the 90 calendar days ending [DATE], inclusive. State the filing window.
Exclude withdrawn and superseded notices. On Free, count claims by objection
timing and court disposition, including unknowns.

On Pro, group the same claims by buyer. Keep objections to transfer notices
separate from objections to claims. Show transfer, objection and order
dates. Flag later objections, later rulings on earlier objections, derived
outcomes and surviving claims. Cite each order and schedule page and
report coverage gaps and unavailable matches.
```

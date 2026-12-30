# Tool catalog

ElevenFlo MCP exposes 20 tools: 14 bankruptcy research tools, three that manage
the connected user's own monitors, one that shows the connected account's plan
and credits, and two that send ElevenFlo a coverage request or problem report
when the user asks. This page is the complete list, and a tool absent here is
not available. See
[Permissions and data access](https://elevenflo.com/docs/mcp/permissions-and-data-access)
for what ElevenFlo MCP cannot do.

The live `tools/list` response is the exact input and output contract. Inputs
reject unknown fields, and that rejection's `recovery` lists the arguments the
tool takes. Errors return `{code, message, retryable, recovery?, details?}`,
and public TextContent is the JSON copy of the same `structuredContent` payload.
Every list-returning tool returns bounded rows; a `limit` or `max_pages`
above a tool's maximum reads the maximum.

Cases are addressed by `case_id`, documents by UUID `document_id`. Use
identifiers exactly as returned. ElevenFlo MCP accepts no aliases. When a
document row carries `has_primary_pdf: true`, open the document at
`/api/search/open/<uuid>/` using that same UUID.

## The research loop

1. `find_cases` to resolve a `case_id`.
2. `list_docket_entries`, `search_documents`, or `find_key_documents` to
   select documents, and `list_related_documents` to follow one document to
   the motion, order, objections, replies or later amended version linked to it.
3. `search_document_pages` to see which pages hold the keywords across up to
   25 documents.
4. `read_document_pages` for the text of those pages, or of the pages in one
   document that match a query.

## Cases and dockets

### `find_cases`

Resolve a case by identity. `query` matches case name, case number,
jurisdiction and judge with typo tolerance; legal-form words such as Inc.,
LLC, Holdings and Group do not count toward a name match. It does not match
counsel, docket text or document text (use `search_documents` for those).
Screening is not this tool: filter or count a population with the `cases`
structured dataset.

- Inputs: `query` (required) and `limit` (1 to 50). Any other argument is
  rejected with `invalid_input` naming the argument, never an empty result.
- Returns: `case_id`, identifying metadata, petition date, chapter, the
  asset and liability brackets with the subject debtor, selection basis, reporting scope,
  evidence quality (`evidenced`, `fjc_reported` or `legacy_unverified`) and a source link when available, document
  coverage and case-type tags. Best match first.

### `find_professionals`

Find a restructuring professional or advisory firm by name or known alias.
Results include professionals with court-filed roles and active firms with case
evidence. For a person, pass `entity_id` to `get_professional_profile` as
`person_entity_id`.

For billing research, filter `fee-timekeepers` by `timekeeper_name` or
`organization_name` using `contains`. Check the case and firm before attributing
hours to someone with a similar name. Where a dataset exposes
`professional_entity_id`, that field uses a separate identifier from the
numeric profile ID.

- Inputs: required `query` (1 to 128 characters, at least two letters or
  digits), optional `kind` (`person` or `firm`), optional `case_id` from
  `find_cases`, and `limit` (1 to 50; default 20).
- Returns: `professionals` with `entity_id`, `name`, `kind`, canonical profile
  `url`, `firm_affiliation`, published `headline`, `title`, and `case_count`,
  plus `has_more`.
- Limits: Free and Pro accounts can call `find_professionals` (metered by
  research credits). Unpublished profile drafts, contact details and internal
  mention projections are excluded. An empty result does not prove absence from
  court records.

### `get_professional_profile`

Read one public restructuring professional's profile, firm employment
affiliations, case engagements and recent cases.

- Inputs: required `person_entity_id` returned by `find_professionals`.
- Returns: `found`, canonical `person_entity_id`, `professional` (display name,
  canonical `url`, primary firm, role/title, employment date/source link, case
  count, published summary and narrative when reviewed, and merge resolution
  when an older id merged into the survivor), up to 100 `involvements` with
  cited public filing links (`source_document_id`, `source_document_url`,
  `source_docket_entry_number`), up to 50 `firm_affiliations` with public
  sources, and up to 10 `recent_cases`.
- Limits: Free and Pro accounts can call `get_professional_profile` (metered by
  research credits). Firm ids, inactive or retired entities, and individuals
  without a court-filed professional function return `found: false`. Private
  contact assertions, internal intelligence events and unpublished narratives
  are never returned. `found: false` does not prove absence from court records.

### `list_docket_entries`

List observed docket entries for one case, including full entry text, docket
evidence, court citations, and links to held documents. Entries can exist
without a PDF or searchable document text. For current case status, verify the
relevant terminal notice rather than relying on a projected date.

- Inputs: `case_id`; optional `limit` from 1 to 25, `query`,
  `document_type_tags`, inclusive `date_filed_from`/`date_filed_to` dates, up to
  25 positive `docket_entry_numbers` or an inclusive
  `docket_entry_number_from`/`docket_entry_number_to` range (one bound alone is
  open-ended; the list and the range cannot be combined),
  `include_filing_availability` (`true` to add a top-level
  `filing_availability` list of filing statuses; requires 1 to 25 exact
  `docket_entry_numbers` in one case with no `cursor`),
  `filing_court_file_ids` (up to 50 numeric court file IDs selecting documents
  and attachments when checking filing availability), and an opaque
  `cursor` from the preceding page.
  A cursor is valid only with the same filters. Dates describe filing dates,
  not independently verified entry or signature dates.
- Text search: `query` matches an entry when every whitespace-separated term
  appears, in any order and ignoring case. When no entry has them all,
  `partial_match_note` says so and `entries` holds the closest partial matches,
  each with the `matched_terms` it contains. There is no next page. When a date or docket entry number is
  known, start with those filters and omit `query` and type filters.
- Filters: `document_type_tags` accepts only category keys and canonical
  tags; an unknown value returns a typed error listing the allowed values. A sale or schedule filing can match its court caption before a
  document is held. These entries carry `caption_type_tags` and an empty
  `documents` list. Other unclassified entries can be missed by a type filter.
- Returns: the `case_id`, `entries`, evidence and, when more entries follow,
  `next_cursor`; PDF/text flags describe held artifacts. Each entry
  carries its `docket_entry_number`, `date_filed` and `docket_text`, the court's
  own docket text in full. Every held document with a public UUID appears once,
  inside its entry, with its `document_type_tags` and a `document_url` that
  opens the document. A document repeats `docket_text`, `date_filed`,
  `docket_entry_number` or `court_locator` only where its own value differs
  from the entry's; a field it omits is the entry's. An empty first
  page carries `coverage_note`, which says whether the filters excluded recorded
  entries or none are recorded in that window. When a requested number is above
  the highest entry number held, it gives that number. It also says
  whether the docket is known to be incomplete or its completeness is unknown.
- Court locator: each entry and document can carry `court_locator`: the court
  `citation` (`Bankr. D. Del., No. 22-11068, ECF No. 512`; adversary and
  claim-register forms use `Adv. No.` and `Claim No.`), `court`, `case_number`,
  `docket_entry_number` or `claim_number`, `case_docket_url`, and an optional `pacer`
  link whose `target` is `case`, `entry`, or `document`. It says where the document
  sits on the court's docket, not where ElevenFlo's copy came from. A PACER link
  opens with the reader's own PACER login; PACER fees may apply. Document,
  summary, page and key-document results carry the same object.

For a historical hearing calendar, give `date_filed_to` as the inclusive
cutoff and `hearing_window` with the inclusive court-local hearing
`date_from` and `date_to`. Use `limit: 25` for a case calendar. The result
includes `hearing_passages` from filings or docket text that mention dates in
the window, and linked notices of changes that do not restate a date.
The tool uses docket wording only when the retained record predates the cutoff.
In this mode, `query` matches the returned evidence text and proceeding numbers.
Read each passage for the operative date and whether it was set, moved,
cancelled or held. `matched_dates` identifies dates in the passage, and may
include an earlier setting. Cite `page_url` if supplied. Preserve each
adversary docket's court locator even when entry numbers match. Leave
filing availability, entry-number and document-type filters off. A
`next_cursor` means there are more sources to scan. Some filings or pages
may be unavailable. The current calendar is in `hearing-sessions`.

## Monitors and case updates

### `list_case_updates`

Read what changed for the connected user's saved monitors, or for named cases,
as a resumable feed. It reads; it does not schedule checks or send
notifications.

- Inputs: optional `monitor_ids` (from `list_monitors`) or one to 25 `case_ids`,
  never both; with neither it reads every saved monitor. Passing `case_ids`
  works on Free and Pro; Free also supports reading one basic case watch with
  default topics (shared across web and MCP), while multiple case watches,
  topic filters and market monitors require Pro. Resolve a named case
  with `find_cases` first. Optional `since` is an ISO-8601 timestamp within the
  last 90 days for the first call; it defaults to seven days ago. `limit` is 1
  to 50. Optional `cursor` continues or resumes; omit `since` with it.
- Returns: `changes` in sequence order. An `upsert` carries the publication
  (headline, body, case, sources and citation ranges), its record `status` and
  the matching `monitor_ids`; a `remove` names a development that no longer
  matches, such as a corrected asset scope or a withdrawal. The first call
  pages a fixed `snapshot`; keep `next_cursor` and pass it later to get just
  the `changes` since. Every call returns `next_cursor` as a resume point;
  `has_more` is true when more changes are ready now. `coverage` states the scope, what unknown facts left out,
  and what the covered cases hold.
- Limits: zero changes does not mean nothing was filed. After a monitor is
  edited, added or deleted the cursor returns `monitor_changed`: call again
  without `cursor` for a fresh snapshot. `watched` and `triggers` were removed:
  omit `watched` to read all your monitors, and set `topics` on a monitor with
  `save_monitor` instead of `triggers`. Saved monitor scopes require a
  signed-in user (Free supports one basic case watch with default topics;
  multiple, topic-filtered or market monitors require Pro); passing `case_ids`
  works on Free and Pro.

### `save_monitor`

Save a monitor for the connected user, or edit one by `monitor_id`.

- Inputs: `filters`: either `case_id` alone (a case watch) or market filters
  combined with AND: `chapters`, `subchapter_v`, `court_states`,
  `industry_tags` (match any listed industry), `judge`
  (match all name words in any order), `statuses`,
  `event_kinds`, `asset_classes` (a class includes its subclasses), `min_units`
  (requires `asset_classes`) and `keyword` (every word must appear). Optional
  `name`, and `topics` to narrow publication topics such as `sale`.
- Returns: the monitor and a 28-day dry run: publications it matches and those
  left out because a fact a filter needs is unknown.
- Limits: Free accounts include one basic case watch with default topics shared
  across elevenflo.com and MCP (and can read named cases through
  `list_case_updates` with `case_ids`). Multiple case watches, topic filters,
  market monitors (up to 20), and automated watch emails require Pro. An edit
  keeps the id and makes earlier cursors return `monitor_changed`.

**Example of a Pro market monitor**

On December 25, 2026, the `cases` dataset listed Saks Global (case 110)
and Party City (case 133) under Chapter 11, `Retail` and Judge Alfredo R.
Perez. To follow just those two cases on either plan, use
`list_case_updates` with `case_ids: [110, 133]`.

To follow sales and plans across **all** cases meeting those criteria,
check `list_monitors` first. The following `save_monitor` call creates a
watch and can add matches to existing email alerts. Run it only if you
want that watch.

```json
{
  "name": "Retail sales and plans before Judge Perez",
  "filters": {
    "chapters": ["11"],
    "industry_tags": ["Retail"],
    "judge": "Alfredo Perez"
  },
  "topics": ["sale", "plan"]
}
```

Review `dry_run.matched` and `dry_run.unknown_by_fact`. The preview counts
published developments over 28 days. A publication with no known judge or
industry can be left out even when the case has a label today. For updates,
pass the saved `monitor.monitor_id` in `list_case_updates.monitor_ids`.

### `list_monitors`

List the connected user's monitors, oldest first, with their ids, filters,
topics and `filter_revision`. `limit` is 1 to 100 (default 50); pass `next_cursor`
back as `cursor` for the next page; it is absent on the last page. `total`
counts every monitor.

### `delete_monitor`

Delete one of the connected user's monitors by `monitor_id`. Its feed and email
updates stop. This cannot be undone.

## Cross-document search

These tools look for evidence containing every query term. When nothing has
them all, the closest results come back marked as partial matches with their
`matched_terms`. One common word cannot pull in unrelated results.

### `search_documents`

Search whole court documents or hearing transcripts across all cases or within one
case. Every term must
appear somewhere in the document, not necessarily in one passage. Quoted text is
an exact phrase; uppercase `OR`, `NOT` and parentheses combine terms, for
example `"cash collateral" AND (objection OR NOT interim)`. A malformed query
returns `invalid_query` naming the position to fix.

- Inputs: `query`; optional `content_type` (`filing`, the default, or
  `transcript`), `case_id`, filing-only `court`, `document_type_tags`,
  `one_per_case` and
  `sort_by` (`newest`, the default, `relevance`, or `court_orders_first`),
  inclusive `date_filed_from`/`date_filed_to` dates, and `limit` from 1 to 25.
- Returns: document rows with `document_id`, `document_url`, case,
  `docket_text` (the court's docket text in full), `docket_entry_number`, date
  and a matching excerpt. A numbered PDF excerpt includes its physical
  `page` and `page_url`. Open that page for the surrounding text.
  Among the first five results, relevance-ranked filings can include excerpts
  and links for up to two other physical pages in `additional_matched_pages`.
  A newest-first search within one case also returns these pages for order-tagged filings.
  Filings default to newest first and include type tags. With `sort_by="relevance"`
  the filing body must satisfy the query. Matching terms in the body and docket title determine the order. Ties retain newest-first ordering.
  For court rulings, `sort_by="court_orders_first"` moves order-tagged filings
  ahead of other filings within the first ten relevance matches. This uses the
  same ten candidates for smaller limits and preserves the remaining results
  for larger limits. Within one case, that order search can include the full
  text of one short matched page in each of its first two filings. Use
  `complete_page_text` beside the page link to read the surrounding clause.
  Use `court` for one district. Its jurisdiction name (`New Jersey`), PACER ID
  (`njb`) and citation (`Bankr. D.N.J.`) select the same court. Ambiguous or
  unknown names return `invalid_court`. A filing whose docket locator names a
  different court is omitted and counted in `omitted_conflicting_court`.
  A filing search adds `has_more_matches` when additional matching filings
  were not returned. The search has no page cursor: narrow it by `case_id`,
  date range or keyword to reach others. A date range alone can repeat or
  skip filings that share the oldest returned date.
  Transcripts come in relevance order and add `transcript_source_kind`. An
  unknown `document_type_tags` value returns the allowed values.
- When no filing matches the whole query, `partial_match_note` says so and
  `documents` holds the closest filings, each with the `matched_terms` its text
  contains. Read the filing before relying on a term it does not list. Quoted
  phrases, `NOT`, `OR`, parentheses and every filter still apply. If nothing is
  close enough, `coverage_note` gives the reason: no docket entries or no readable
  text held for the case, filters that excluded matching filings, or no matching
  filing. `one_per_case` counts never include partial matches.
- To see how common a clause is, set `one_per_case` and name the filing types,
  for example `"no-shop"` in `bidding_and_sale` filings since 2022. The result
  has one filing per case, quoting the passage that contains every term.
  `cases_matched` counts the cases with such a passage. `cases_searched` counts
  the cases with a readable filing of those types in the same court and dates.
  A match shows the words, not that the clause applies: read the quote, which
  can negate the clause or be a table of contents line. Other cases can word it
  differently, so join the usual wordings with `OR`. With
  `sort_by="court_orders_first"`, every order-tagged filing comes ahead of the
  rest. This option does not combine with `case_id` or transcripts.
- The filing type `venue_or_dismissal_motion` covers motions to transfer venue,
  motions to dismiss a bankruptcy case and motions to dismiss an adversary
  complaint. Narrow by the relief sought, for example `"motion to dismiss" AND
  1112`, and check the caption and proceeding. To include responsive filings
  and opinions, search the text across filing types.
- A transcript is one of two kinds. `certified_filing` is a court reporter's
  transcript filed on the docket. Read it by page like other court documents.
  `court_audio_asr` is a machine transcription of court audio, not a
  court-reporter transcript; it can misstate names and figures and reads by
  time.

## Exact text

### `search_document_pages`

See which pages hold a few keywords across up to 25 selected documents or
transcripts before reading full text.

- Inputs: one to 25 `document_ids` and `query`.
- Returns: `hits`, each a `document_id`, 1-based `page` and short snippet, for
  the pages that hold every keyword, in relevance order within a document.
  When a document has no such page, its closest pages come back with
  `matched_terms`. `no_text_document_ids` lists documents with no extracted
  text and `missing_document_ids` those not found or not public.
- Limits: a document with no hit has no entry; that does not establish the
  topic is absent.

### `read_document_pages`

Read pages of one document or transcript.

- Inputs: `document_id` and one of `pages` (numbers and ranges such as
  `3-5,9`), `query` (a few keywords) or, for a court-audio transcript, `time`
  (an exact audio offset such as `12:30`). The optional `max_pages` ranges
  from 1 to 10 (default 3). Omit all three inputs to read the first pages or
  transcript turns.
- Returns: each page's text and number, `page_count` and the `document_url`. For a numbered PDF page, `page_url` opens that page after sign-in.
  One call reads 10 pages. When `pages` names more, the first 10 in page
  order are read and `unread_pages` lists the rest that exist in the
  document, written so it can be passed as `pages` on the next call.
  With `query`, the pages holding every keyword come back in relevance order,
  all of them listed in `matched_pages`, with `has_more_matches` when more
  matched than were returned; if no page holds every keyword, the closest
  pages carry `matched_terms`. A court-audio transcript reads as numbered
  blocks of speaker turns with a `passage_url` and timestamps where speech is
  aligned. When an audio offset returns `time_unverified`, read the opening
  with `pages` or find the passage with `query`. A court reporter's transcript
  reads by page, and `time` on one returns `invalid_request`.
- When text is unavailable, `source_not_searchable` gives the original PDF link if ElevenFlo has a downloadable file. For a docket-only entry, it identifies the case for related-filing or hearing-transcript searches. Results from court audio should be cited as machine transcripts.
- A document with text but no page map can be read by `query`. A page outside the document returns
  `page_not_found`; an unknown document returns a typed not-found error.

## Document relationships

### `find_key_documents`

Find key documents in a case, ranked by incoming citation count. Citation frequency
is a starting point for research, not a judgment of legal importance.

- Inputs: `case_id`, optional `limit` from 1 to 25.
- Returns: document rows with citation counts, each document's `docket_text`
  and `docket_entry_number`, and a `document_url` that opens it.

### `list_related_documents`

List the documents one document's docket entry refers to and the documents
whose docket entries refer to it, such as the motion an order rules on, the
objections and replies to a motion, or the later amended version, redline
notice or order whose docket entry cites an earlier filing.

- Input: `document_id`.
- Returns: two lists, `references` and `referenced_by`, holding up to 20
  documents between them, newest filing first in each. Each list holds up to
  10, and either list fills the room the other leaves. Each row has
  `document_id`, `document_url`, the court's `docket_text`,
  `docket_entry_number`, `date_filed` and `relationship_type`. `truncated` is
  true when more exist; the oldest in a full list are not listed.
- Limits: a link exists where one docket entry cites another by number. It
  does not establish that a later filing amends or replaces the cited one. An
  empty list does not establish that nothing relates to the document.

## Structured data

Structured datasets carry typed, source-linked fields extracted from documents.
Use them when the question is about typed fields, comparable records, or many
cases at once rather than the text of one document. Responses return only public
fields and operations, never internal extraction metadata.

Free accounts can list and describe datasets and run `aggregate_dataset`.
Group by categories, dates, numeric ranges or case facts such as court or
industry. For example, compare monthly USD billing rates by title band in
`fee-timekeepers`. Reading individual rows with `search_dataset` or grouping
by a name or identifier, such as a firm, person, case or document, requires Pro.

### `list_datasets`

List the datasets available to your signed-in account, or count one case's records in each.

- Inputs: optional `case_id`, a case identifier returned by `find_cases`.
- Returns: `columns` once (`dataset`, `one_row_per`), then `stages` in the
  order a case runs. Each stage holds its `families`, and each family one
  array per dataset in the order of `columns`: the `dataset` name (the value
  the other dataset tools take) and what one row is. With `case_id`, each
  array ends with `case_rows`, the records the dataset holds for that case;
  `search_dataset` filtered on `case_id` reads them. A count of zero does not
  establish that an event did not occur.
- The whole list is one credit. `describe_dataset` gives a dataset's title,
  freshness and coverage.

### `describe_dataset`

Call this before you query an unfamiliar dataset.

- Inputs: `dataset`, a name returned by `list_datasets`; optional `fields`,
  up to 60 field names.
- Returns: what one row is, `as_of`, `complete_since`, `coverage` (the
  population, date basis and what an empty result means), `grade`,
  `cases_covered`, `edition` (for national filing editions), `market_screen`
  (accepted case or cross-case filter combinations), caveats, one `fields`
  table and example calls. Each field row gives its name, type, unit, `fill`
  (the share of rows that hold a value; for `cases`, of covered cases), allowed values, the filter operators
  it accepts, its meaning and `metrics` (the aggregate functions it supports).
  Overview `extra_filters` groups filter-only names that share a definition.
  Pass a filter name as `fields` for its individual definition. `sort` and
  `facets` list the fields that sort and facet.
- Every description is one credit. A wide dataset describes its main fields
  in `fields` and names the rest by type in `more_fields`. Pass any of those
  names as `fields` to get their rows; that response holds the dataset, its
  title, what one row is and the rows asked for, in the order asked.
- `case_fields` lists the case facts shared by the bankruptcy datasets other than `cases`
  (chapter, court, judge, petition date, industry and case-type tags, size ranges,
  funded debt and the like) with each one's type and its allowed values when the list is
  short. They filter, select and group like the dataset's own fields (`judge`
  supports `contains` as well as exact matches, and list fields support
  `exists`); pass one as `fields` for its full row.
- A filter has one name, the one `describe_dataset` lists; there
  are no aliases. Requests using a mapped retired dataset or field name return
  its current replacement (and `field_replacements` when mixed with current
  fields in `describe_dataset`); other unknown names return closest matches.
  Sale-process dates filter on
  `latest_source_date_filed` and fees-by-professional on `latest_date_filed`.
  Use the operators listed for each field. For example, `claim-transfers`
  accepts `between` on `date_filed` for an inclusive window. For one day, give
  that date twice. Where supported, `exists` tests whether a value or list
  element is present.

### `search_dataset`

Return typed rows from one dataset.

- Inputs: `dataset`; optional typed `where`, `select`, `sort`, `limit`,
  `cursor`, and requested `facets` as listed by the dataset description.
- Returns: `columns` once, then one array per record in that order, with
  `total` (null when not counted), facet counts when asked, `next_cursor`
  when more records match, `as_of` (null when unknown) and `complete_since`. Wide projections clamp page size to the
  select budget.
- To find rows from a known filing, check which operators the dataset lists
  for `document_id` or `docket_entry_number`. Use `eq` for one filing or
  `in` for several. Pair docket entry numbers with `case_id` to identify
  the case. Datasets that require `case_id` also need it with a filing UUID.
  Both fields refer to the source filing identified on each row.
- Stored spellings: to find how a name is stored, filter the field with
  `contains` and request it as a facet.
- Limits: a `cases` screen on `assets_range` or `liabilities_range` cannot
  match a case whose petition reports no bracket.

### `aggregate_dataset`

Count and summarize records across one dataset.

- Inputs: `dataset` and `metrics`; optional typed `where`, `group_by`,
  `sort`, and a `limit` of up to 1,000 groups. A date field groups by a
  time bucket and a number field by a fixed `width`. To sort, name a declared
  metric or a grouped date field in `sort[].metric`. Omit `sort` for ascending
  group order. A metric's own `where`
  counts only the rows it matches, so two metrics in one call give a rate.
  `weighted_avg` takes a numeric `weight_field` (for example `hours`), computes
  numerator and denominator from the exact same rows where both value and
  positive weight are present, and reports excluded rows and excluded weight.
  Check each field's `metrics` column in `describe_dataset`: point-in-time
  balances, cumulative totals and raw operating-report filing amounts reject
  `sum`, and other filing-level datasets (such as `fee-applications` or
  `fee-timekeepers`) can hold overlapping filings (`fee-timekeepers` requires
  pinning `application_type` or `fee_application_id` for `sum` and
  `weighted_avg`).
- Returns: `columns` once, then one array per group: the group fields, each
  metric and, for a field metric, `<metric>_n`, the rows that held a value.
  For `weighted_avg`, `<metric>_excluded_rows` and `<metric>_excluded_weight`
  report rows and positive weight excluded because the paired value or positive
  weight was missing. `<metric>_is_floor` marks a sum that leaves out amounts
  the documents do not state, `partial` marks a time bucket that starts before
  `complete_since`, `overlapping_periods_detected` is `true` when distinct
  applications for the same firm and case have overlapping billing periods, and
  `totals` gives each metric over every group.

### Dataset examples

- `cases`: one row per canonical bankruptcy case for screening by chapter,
  Subchapter V election, court and state, petition date, entity form and
  NAICS code from the lead petition, industry and case-type tags, petition
  creditor, asset and liability brackets with their evidence basis, stage,
  typed outcome and document coverage. Categorical fields spell absence
  as `unknown`, `missing` or `none`, so a group-by on them counts every case
  once; tag group-bys count a case once per tag and overlap.
- `business-bankruptcy-filings`: nationwide original commercial and
  restructuring debtor filings since October 1, 2007 from the federal archive
  and RECAP dockets, with `edition` cutoff totals and `case_id` links to
  tracked ElevenFlo cases.
- `voluntary-petitions`
- `top-unsecured-creditors`
- `capital-instruments`
- `capital-stated-totals`
- `capital-parties`
- `capital-links`
- `dip-facilities`
- `dip-orders`: entered DIP and cash collateral orders, including earlier
  orders, with `facility_ids` linking to `dip-facilities`.
- `dip-cash-flow-budgets`: weekly cash forecasts filed for DIP financing or
  cash collateral, with `facility_ids` linking to `dip-facilities`.
- `dip-milestones`
- `committees`: one row per official committee with its current roster.
  `notices` lists every appointment notice with the roster that notice states,
  oldest first.
- `committee-members`: one row per member's time on a committee. Filter
  `is_current` to `true` for today's roster. For the members on a date, filter
  `joined_date` with `lte` that date and `on_committee_until` with `gt` it.
  `joined_date_basis` and `left_date_basis` say whether a notice states the
  date or a filing date bounds it; count departures with `end_transition`
  equal to `actual_departure`.
- `schedule-summary-totals`
- `schedule-assets`: one disclosed asset item on a Schedule A/B; filter
  `asset_category` to `real_property` for real estate.
- `codebtors`: one codebtor a debtor lists on Schedule H. Filter
  `codebtor_is_case_debtor` to `true` for codebtors whose name matches one
  debtor on the case's roster; `false` does not show a codebtor is outside
  the group. `linked_obligation_count` counts distinct confirmed obligations
  linked to the row; query `codebtor-obligations` with `case_id` to inspect the
  linked Schedule D, E/F or G references.
- `codebtor-obligations`: one schedule reference of one Schedule H row, joined
  to the Schedule D or E/F claim or Schedule G contract the same filing
  supports. `case_id` is required. `link_status` says how far the filing
  supports the link: `line_match` (the printed line number and the creditor
  name agree), `name_match` (a checked box and exactly one row for that
  creditor, or the one row whose description is the debt Schedule H notes
  after the creditor's name), `line_match_name_differs`, `ambiguous`, `no_matching_row`,
  `schedule_not_read` and `no_reference` carry no confirmed obligation.
  `obligation_row_id` identifies the linked claim or contract schedule row.
  One debt with several codebtors repeats on each, so
  count distinct `obligation_row_id` and do not sum `obligation_amount_usd`.
  Schedule H does not say whether a codebtor is a guarantor or a co-borrower;
  `codebtor_debt_description_as_filed` carries what a filing prints about the
  debt on Schedule H itself, when it prints anything.
  `codebtor_is_case_debtor` is true when the codebtor is itself a debtor on
  the case's roster. A debtor that files its schedules again has rows from
  each filing: filter `is_latest_filing_for_debtor` to `true` to read one
  filing per debtor, knowing a later filing can list only what it adds. A
  codebtor listed against several creditors or schedules still has one row
  per reference, so count distinct `codebtor_row_id` or codebtor names.
  `candidate_lines` gives the schedule line of each candidate row of an
  ambiguous reference. When the codebtor is another debtor of the case and
  the reference is to Schedule D or E/F, `codebtor_own_row_status` says what
  that debtor's own schedule lists for the creditor (`one_row`,
  `several_rows`, `no_matching_row`, `schedule_not_read`) and
  `codebtor_own_row_id` identifies the corresponding claim row on the
  codebtor's own schedule. The same debt appears on both schedules.
  `codebtor_own_row_basis` says whether the row's description and lien
  read as the debt or it is only the one row naming the creditor, and
  `codebtor_own_amount_agrees` whether both debtors state one amount.
  `scheduled_debtor_stated_role` and `codebtor_stated_role` carry
  `borrower` or `guarantor` only where a debtor's own row prints it.
- `scheduled-claims`: one scheduled claim a debtor lists on Schedule D (secured)
  or Schedule E/F (priority and general unsecured), with creditor name, stated
  amount, contingent/unliquidated/disputed flags and source citations.
- `sofa-disclosures`: one answer to a Statement of Financial Affairs
  (Official Form 207) question, with its `disclosure_type`, party, amount, dates
  and the source text that states it. An aggregate needs `case_id`.
- `first-day-relief`: one first-day motion or order with its relief type,
  requested and granted payment caps in their stated currency, and the
  rulings the orders state (`granted_statuses`).
- `bar-dates`
- `claim-transfers` has one row per claim on a transfer notice. Count distinct
  `document_id` values for notices. Use `is_latest_transfer` for the latest
  observed transfer of each identified claim. A later transfer or a withdrawal
  can change that picture. `status` describes the transfer notice. Compare
  `claim_objection_date_filed` and `claim_court_order_date_filed` separately
  with `date_filed` to place the underlying claim objection and ruling in
  time. An unknown match leaves the objection history unresolved.
- `rule-2019-statements`
- `rule-2019-memberships`
- `rule-2019-positions`
- `bond-fund-holdings`: registered fund holdings in identified bonds. Filter by
  `case_id`, or screen across cases with `series_id` and a bounded
  `report_date` period.
- `bond-manager-positions`: reported bond principal and marks by adviser.
  Filter by `case_id`, or screen across cases with `adviser_crd` and a bounded
  `report_date` period.
- `bond-rule-2019-coverage`: court-disclosed bond positions alongside nearby
  registered-fund positions where adviser identity matches. Filter by
  `case_id`, or screen across cases with `adviser_crd` and a bounded
  `filing_date` period.
- `monthly-operating-report-case-periods` and `monthly-operating-report-periods`:
  amendment-adjusted monthly operating report panels by case or reporting
  subject. Use `monthly-operating-report-case-periods` for case-wide flow sums
  (such as `disbursements_usd`), or sum within one `subject_scope` on
  `monthly-operating-report-periods`. Read cash balances at a specific
  reporting month rather than summing balances across months.
- `monthly-operating-reports`: one row per filed monthly operating report,
  including amended and overlapping filings. Use for filing-level inspection
  and counts rather than summing amounts across filings.
- `monthly-operating-report-coverage`
- `keip-kerp`
- `keip-kerp-terms`: one filed, page-supported payout trigger or payment
  condition of a KEIP or KERP program (`program_id` links to `keip-kerp`),
  separating `requested`, `authorized`, `earned` and `paid` stages and recording
  how the court order treated each requested term.
- `asset-sales`
- `case-assets`
- `contract-treatment-events`
- `executory-contracts`
- `exclusivity-periods`: one row per exclusive period a motion requests or an
  entered order grants, kept separately for filing a plan and soliciting
  acceptances. Order rows (`source_kind` order) carry the granted deadline,
  `granted_days_from_petition`, the linked motion, and the sequence in
  the case: `prior_deadline_date`, `days_extended`, `extension_number` and
  `superseded_on_date`. For the latest surviving grant on file on a historical date, filter
  `order_filed_date` lte and `superseded_on_date` gt that date.
  `order_entered_date` is available when the order’s court stamp explicitly gives an entry date. Motion rows
  carry the requested deadline and, when an entered order is linked,
  `ruling_disposition` and `ruling_deadline_date`. `link_basis` states how the
  motion and order were paired: `docket_entry` (the order's entry names the
  motion) or `matching_deadline` (the order is the first to grant exactly the
  requested deadline; an inference from the dates). A null sequence value or
  ruling means no link or an intermediate order is not on file; it does not
  show that the court did not act. `days_granted_vs_requested` on an order row
  is the granted deadline minus the linked motion's requested deadline; filter
  lte -1 for orders that gave less time than asked. It is null on a bridge or
  interim order, which only holds the period until a hearing. An order a later order
  vacated has `sequence_status` vacated with `vacated_on_date`, and is never
  returned as the operative order. Count requests on `source_kind` motion:
  a `related_paper` row is an objection, statement or other paper about a
  motion, whose date can be another party's proposal; it names the motion it
  concerns and carries no ruling. `objections_on_file` on a motion row counts
  docket entries titled as an objection that cite the motion; 0 does not show
  the request was unopposed.
- `disclosure-solicitation-events`
- `ballot-class-results`
- `plans`, `plan-classes` and `plan-class-recoveries`: current Chapter 11 plan
  terms, per-class impairment and voting evidence, and published class recovery
  outcomes.
- `plan-class-recovery-forecasts`: source-reviewed class recovery estimates
  tied to a specific filed plan version in a disclosure statement (`case_id`
  required).
- `plan-financial-exhibits`: valuations, liquidation analyses, financial
  projections, sources and uses, and security terms in operative plan exhibits.
  Filter by `case_id`, or screen across cases with `exhibit_type` or `metric`
  and a bounded `date_filed` period.
- `post-confirmation-report-case-quarters` and `post-confirmation-report-quarters`:
  amendment-adjusted post-confirmation panels by case or reporting subject. Use
  `post-confirmation-report-case-quarters` for case-level totals, and check
  `multi_quarter_start` to select nonoverlapping intervals before summing
  current-quarter flows. Do not sum cumulative since-effective totals across
  quarters.
- `post-confirmation-reports`: one row per filed post-confirmation report,
  including earlier and supplemental versions. Use for filing-level inspection
  and counts rather than summing amounts across filings.
- `post-confirmation-report-coverage`
- `post-confirmation-plan-comparison`
- `conversions-dismissals-closures`: court orders converting, dismissing or
  closing a case, newest-filed first. Rows default to rulings on the case
  itself; filter `applies_to_tracked_case` to `no` or `unresolved` for orders
  that end only other jointly administered cases or leave the scope open.
  `affected_case_numbers` lists the case numbers the order prints.
- `hearing-sessions`: one row per current hearing session. A `hearing_date`
  sort is calendar order: one day's sessions follow the clock. For per-case
  totals group by `case_id`: the count is sessions, the sum of `matter_count`
  is agenda matters, and the minimum and maximum `hearing_date` are the first
  and last hearing.
- `adversary-proceedings`: one row per adversary proceeding under a court
  number, with the parties and nature of suit the clerk announces on the
  bankruptcy docket and the dates of judgment, dismissal, closing and appeal
  entries read since. There is no status: a null date does not establish an
  open proceeding.
- `bankruptcy-appeals`: one row per notice of appeal, with appellants, the
  docket entry numbers of the orders appealed, the court the appeal was first
  directed to, its case number there, the district judge where the district
  court's own docket is on file, and the ruling once the bankruptcy docket or
  that district docket records one. A null disposition does not establish a
  pending appeal; a panel's or court of appeals' docket is not collected.
- `counsel-appearances`: one row per filing. Filter `representation_event` for an appearance, withdrawal or substitution.
  Search `outgoing_counsel` or `incoming_counsel` for an explicit change and open `change_page_url` for the evidence.
  An effective date is reported when stated. Notices of appearance, pro hac vice motions and requests for notice show who
  represents whom, including creditors, lenders and ad hoc groups no retention
  order covers. A firm is recognized only when a retention, a fee application
  or the firm directory already names it. An appearance is not a court-approved
  retention, and a missing row does not show that a party is unrepresented.
- `case-people`: one row per person, firm and case, for the people a case's
  documents name as working on it: what their firm does on the case, whom it acts
  for, the person's title, the latest document naming them and links to the
  person's and the firm's ElevenFlo pages. The firm is the one on that case,
  not current employment; count people with `count_distinct` on `person_name`.
- `professional-retentions`: one row per professional engagement (counsel,
  financial advisers, bankers, claims agents and others) for a retaining party
  in a case, with its lifecycle status, the application and order it rests on,
  each objection, withdrawal and order in `lifecycle_events`, and stated rate
  tiers. Proposed is not approved; a status comes from an entered order.
- `professional-retention-rates`: one row per stated rate tier of an engagement
  in `professional-retentions`, linked by `retention_engagement_id`. Compare
  like with like: filter `band`, `period=hour` and `currency_code`, and filter
  `basis`, because a requested rate is not an approved one. Filter
  `application_date_filed` for engagements applied for in a period, and select
  `source_pages` for the filed page of a tier.
- `professional-retention-fee-terms`: one row per monthly, fixed, transaction
  or contingent compensation term stated in a retention filing, linked to
  `professional-retentions` by `retention_engagement_id`. Compare sale and
  financing fee rates, crediting shares and discounts across firms with
  `lower_percent` and `upper_percent`.
- `fee-applications`: filed fee applications and monthly fee statements, with
  `retention_engagement_id` and `retention_engagement_ids` linking to
  `professional-retentions`.
- `fee-decisions`: court fee-order decisions linked to active fee applications
  by `fee_application_id`.
- `fees-by-professional`: cumulative requested and allowed fee economics by applicant, case, and currency; group by `firm_name` for requested fees by resolved applicant entity (affiliated entities stay separate), or by `professional_family` to group a firm's affiliates together. Requested fees are not court-allowed fees, and roles may be unknown. The public `requested_amount_rejected` boolean indicates that requested economics exclude rejected documents; surviving requests in the same rollup still contribute. `allowance_note` states in plain words when allowed totals are blank, when a final basis also counts interim awards, or when combined or undated awards are left out or added unchecked. Monetary sorts require `currency_code` with `eq`; the default sort is latest filing date. `sources` identifies contributors separately for each monetary field, with availability, counts and truncation. Null provenance awaits reprojection. Order-date filters select applicants without rebasing their lifetime totals to the selected month.
- `fee-timekeepers`: named timekeeper billing rows linked to their application
  by `fee_application_id`. To compare work performed in the same month,
  filter on `period_start_date` and `period_end_date`. A filing may arrive
  weeks later. For one currency and application type, weight
  `hourly_rate_amount` by `hours` for printed rates and
  `effective_hourly_rate` by `hours` for billed fees per matched hour.
  Check for overlapping periods. See the
  [Saks and Del Monte calculation](https://github.com/ElevenFlo/elevenflo-mcp/blob/main/docs/workflow-professional-fee-benchmarking.md).
- `fee-time-entries`: line-level billing entries, with `fee_application_ids`
  listing (and filterable by) every linked application UUID where an entry
  appears in more than one filing.

Browse the public [dataset catalog](https://elevenflo.com/datasets). Sign in to see sample records and field definitions. In
your signed-in connector, call `list_datasets` for the full catalog available
to your account. Call `describe_dataset` for each dataset's fields, operations,
limits, and example queries.

`hearing-sessions` uses schema `hearing-sessions.v4`. `scope_kind` distinguishes
bankruptcy-case, single-adversary, joint-adversary and unresolved ownership.
`adversary_proceedings` contains canonical court numbers, captions and available
tracking URLs; `scope_sources` contains immutable public-document/hash references
for qualified joint conferences. Unresolved scope does not assert case ownership.
Select `matter_sources` for docket documents linked to the session's current
matters. Each link gives the matter's title and current status, the filing
date and docket number, and the filing's role, such as notice, adjournment,
agenda or order. Pass its `document_id` to `read_document_pages` to check what the
filing says about the setting. An `order` gives the ruling: the docket ties
it to the matter's motion, and this was the last sitting on that motion before the
court entered it. It does not show that the hearing was held, so the matter can
still read `past_unresolved`. An order or minutes that belong to another sitting
have the role `related`.

Select `calendar_listings` to see additional subjects the court lists at
the same sitting. For example, one session titled “Cash collateral” may
also list a hearing on the scope of an examination. The field gives distinct
titles up to 140 characters for open matters matched to the court calendar
at the same date, local time and proceeding. It excludes withdrawn listings
and lines with a status note. An empty list means no matching titles are available.
Use `matter_count` for the number of recorded matters and `matter_sources`
to verify outcomes.

`ballot-class-results` returns one row per class and reported scope on each
current ballot tabulation declaration. The operative flag selects a declaration
for each version of the case's plan. A supplemental declaration that omits a class an
earlier declaration reports, or reports no vote on it, adds to it and ranks
last, and its votes on other classes replace the earlier ones; otherwise final
declarations rank first, then more recent filings. A declaration on a later
version of the plan replaces one on an earlier version, or only the results it
reports again when it supplements it and omits some classes. A case that
confirmed several plans keeps a declaration for each. Alternate counting
scenarios for the same ballots can share the flag.
Use `case_id`, `class_number` and `is_operative=true` to retrieve the class's
reported results. Compare `scope_key` within each `tabulation_id` and cite
`document_url` and `source_page`. Grouping by `tabulation_id`, `scope_key` and
`reported_result` counts reported tallies by scope. For a class count or vote
total, use a consistent scenario and check for overlapping debtor and case-wide
totals. `classes_complete` describes coverage of the classes in the filing.
Declarations with no captured class have no row. Acceptance percentages can
be calculated from the tally. Select `source_tally_note` for any documented
discrepancy in the filing's table.

## Requests to ElevenFlo

Two tools send ElevenFlo staff something from the signed-in user, and only
when the user asks: a request to add a case or missing documents, and a report
about wrong data, an incorrect citation or a failed tool, or a suggestion.
Neither costs credits. A prepaid tab has no user to answer, so neither is
offered to one. Resending the same request or report returns the one already
received, so a client can retry safely after a lost response.

### `request_coverage`

Ask ElevenFlo to add a case it does not list, or documents missing from a case
it does.

- Inputs: `case_id` from `find_cases` with `missing_documents` naming the
  filings, such as "Docket 412, the sale order". `missing_documents` is
  required when the case already has documents. For a case ElevenFlo does not
  list: `case_name` with `court` or `case_number`, and `confirm_not_listed`
  once the user has ruled out the possible matches a first attempt returned.
- Returns: `request_id`, the reference to quote when following up; `status`
  (`needs_review`, then `fulfilled` or `declined`); `created`;
  `documents_added`; `case_id` once the case is identified; `case_name`; and a
  plain `message`. Staff email the user the outcome.
- Members of one ElevenFlo account share one open request per case and can
  read its notes. A request naming another missing filing adds it to the open
  request.
- If ElevenFlo lists a case matching the name or number, the tool returns
  `case_listed` or `ambiguous_case` with the matches and records nothing.
- A request records interest. It does not promise that ElevenFlo can obtain
  the documents.

### `submit_feedback`

Report a problem with ElevenFlo data or tools, or make a suggestion.

- Inputs: `category` (`data_correction`, `incorrect_citation`, `tool_failure`
  or `suggestion`), a `description` of up to 1,000 characters, and the
  references that locate the problem: `case_id`, `document_id` with `page`,
  `dataset` with `row_id`, `tool_name`, or `request_id`, the Request ID a
  failed tool returned. A data correction or incorrect citation names a case,
  document or dataset; a tool failure names a tool or Request ID.
- Returns: `feedback_id`, the reference to quote when following up; `status`;
  `created`; and a plain `message`.
- The report holds only these fields. ElevenFlo does not receive the
  conversation, prompts or credentials. A Request ID is accepted only from the
  user's own tool calls.

## Credits

MCP credits measure returned data. Each successful response costs the largest
of 1 credit, returned records divided by 10 (rounded up), or canonical response
bytes divided by 10,000 (rounded up). Protocol duplicates are counted only once.
A 100-row response of 20 KB costs 10 credits; a 45 KB text response costs 5.
Failed calls are not charged. Successful empty responses cost 1 credit.
`show_plan_and_credits`, `request_coverage` and `submit_feedback` cost none.

Free includes 50 MCP credits per calendar week, and Pro includes 3,500 per
calendar week, with no rolling 24-hour credit cap. Agents
without an account buy prepaid tabs of 100 credits for USD 5.00; see
[Pay as an agent](https://elevenflo.com/docs/mcp/agent-purchases). All clients
share the account balance and request capacity. Free allows 120 requests in
a rolling minute. Pro supports bursts of up to 300 requests and replenishes
capacity at five requests per second. If you receive `rate_limited`, wait
`retry_after_seconds` before retrying. Request limits are separate from
weekly credit limits. Weekly balances reset every Monday at 00:00 UTC with no
rollover. A result that exceeds remaining capacity, or the caller's
`elevenflo/max_credits` request budget, is withheld and not charged. Every
successful result reports its cost and the remaining balance in `_meta`. See
current balances with `show_plan_and_credits` or on your account page.

### `show_plan_and_credits`

Show the connected account's plan and MCP credits.

- The optional `trigger` identifies why you checked your balance.
- The result shows your current plan and the credits included, used and
  remaining this week, along with the reset time. A paid Pro seat also sees
  the court filings it has left this month. ChatGPT links to plan
  details on elevenflo.com. On clients that support purchases, Free
  accounts also see Pro pricing and a link to upgrade on elevenflo.com.
- Costs no credits and works after a credit limit is reached. A client that
  supports MCP Apps shows the result as a panel in the conversation; any other
  client receives the same fields as text.
- Limits: a prepaid tab holds a balance but no plan, so the tool is not
  offered to one. If a published client snapshot omits `show_plan_and_credits`,
  credit-limit and plan-entitlement errors link directly to your usage or
  pricing page on elevenflo.com instead of suggesting the tool.

Website document access has a separate rolling-day budget of 75 distinct
documents on Pro. Free accounts keep their monthly download allowance instead.
Reopening the same document and PDF range requests do not consume additional
rolling-day slots.

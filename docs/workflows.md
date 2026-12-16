# Chapter 11 workflows

| Workflow | Output |
| --- | --- |
| [DIP and cash-collateral terms](https://github.com/ElevenFlo/elevenflo-mcp/blob/main/docs/workflow-dip-cash-collateral-terms.md) | Financing comparison and term table. Includes three entered orders and the passages behind the amounts. |
| [Post-confirmation reports](https://github.com/ElevenFlo/elevenflo-mcp/blob/main/docs/workflow-post-confirmation-reports.md) | Reporting-period comparison. Includes a filed report with quarterly and cumulative transfers. |
| [Daily case brief](https://github.com/ElevenFlo/elevenflo-mcp/blob/main/docs/workflow-daily-case-brief.md) | Resume a case brief and check the docket when the update feed is empty. |
| [First-day motions triage](https://github.com/ElevenFlo/elevenflo-mcp/blob/main/docs/workflow-first-day-filings-triage.md) | Document map that separates requested relief from entered orders. |
| [Professional fee benchmarking](https://github.com/ElevenFlo/elevenflo-mcp/blob/main/docs/workflow-professional-fee-benchmarking.md) | Compare May associate rates in Saks and Del Monte using the same firm and role. Includes a Free pooled benchmark and Pro case breakdown. |
| [Claim transfers and court dispositions](https://github.com/ElevenFlo/elevenflo-mcp/blob/main/docs/workflow-claim-transfers-objections.md) | Reconcile notices, objections and orders in Party City. Identify the surviving claim and show which event came first. |

Connect ElevenFlo through [setup](https://elevenflo.com/docs/mcp/setup), then
copy a prompt and supply the case or reporting period. Review the cited
documents before using the result.

## One case or several

Use structured datasets to locate records and compare available fields.
Read the source documents for missing terms, qualifications and changes.
Keep the scope and reporting unit visible when comparing cases.

The [tool catalog](https://elevenflo.com/docs/mcp/tool-catalog#structured-data)
describes the available datasets. Empty results do not prove that an event
did not occur.

## Four research prompts for the week

MCP credits reset Monday at 00:00 UTC. Replace the bracketed text with
your scope. For each prompt, ask for docket entry numbers and exact PDF
pages for every material claim. Separate requests from entered orders.
Flag missing documents, restricted records and searches with no matches.

### Restructuring attorney

> For [cases], compare the docket with [last check]. Which orders changed
> what we must do in the next seven days? Return one row per matter with
> the deadline, time zone, responsible party and source. List pending
> motions separately and flag unconfirmed dates.

### Distressed credit analyst

> For [industry] Chapter 11 filings since [Monday], count new cases and
> identify changes in proposed and approved DIP financing and plan recovery.
> Show each change as prior term, current term, affected creditor class and
> source. Leave a rate or recovery blank where the record is silent.

### Financial advisor

> Compare [role] fee applications in [peer group] over [period] with the
> prior quarter. Return the number of contributing cases, hours by staff
> level and rates where available. Distinguish requested from awarded fees
> and state the basis for each rate. Cite the application and order.

### Claims investor

> Check [cases] for new transfer notices, objections and dispositions since
> [last check]. Return entry date, claim number, buyer, face amount, status
> and source. Keep purchase price separate and mark it undisclosed unless
> the filing states it. Flag transfers that may duplicate a prior notice.

If only cohort results are available, report the permitted counts or
statistics and identify which details remain unavailable.

## Recurring work

Your client owns scheduling, notifications and saved files. Confirm a manual
run before setting up a recurring task. See
[automation](https://github.com/ElevenFlo/elevenflo-mcp/blob/main/docs/workflow-automation.md) and
[safety and verification](https://elevenflo.com/docs/mcp/workflows/safety-and-verification).

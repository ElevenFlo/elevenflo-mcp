# Permissions and data access

## Authentication

Interactive access uses remote MCP over HTTP (Streamable HTTP transport). You
sign in with your ElevenFlo web-app account, and every authorization request
uses the OAuth 2.1 authorization code flow with PKCE. Your client identifies
itself with a Client ID Metadata Document URL, a pre-registered client ID, or
dynamic registration. You then approve a consent screen, and only after that
does an interactive grant exist. Teams can also enable
[Claude-issued managed authorization](https://elevenflo.com/docs/mcp/setup#enterprise-managed-auth):
an administrator registers the team's trusted issuer, and Claude exchanges a
signed identity assertion for a member's access token without individual
consent. Existing verified team membership and the member's normal ElevenFlo
permissions remain required.

> [!WARNING]
> People sign in with OAuth only. Do not paste an API token or custom `Authorization` header for ElevenFlo MCP; your client manages the bearer tokens that the OAuth flow issues. An agent without an account uses its purchased credential instead: see [Pay as an agent](https://elevenflo.com/docs/mcp/agent-purchases).

## What the tools can access

ElevenFlo reads public court records and research data. You can also manage your
own monitors and ask ElevenFlo staff to add coverage or investigate a problem.
The tools cover:

- Bankruptcy case metadata
- Docket entries
- Court-document text
- Typed case updates for named cases or your saved monitors
- Hearing transcripts, where indexed
- Document relationship signals
- Typed rows and aggregates from the public structured datasets
- Your own account's plan and MCP credit balance (`show_plan_and_credits`)
- Coverage requests and reports you ask the client to send to ElevenFlo
  (`request_coverage`, `submit_feedback`)

Structured datasets have a fixed allowlist and declared public fields. See
[structured data](https://elevenflo.com/docs/mcp/tool-catalog#structured-data).

## What the tools cannot do

ElevenFlo MCP cannot file documents, send email, modify a docket, draft legal
documents, change account settings, manage billing, or grant access to other
users. The [tool catalog](https://elevenflo.com/docs/mcp/tool-catalog) is the
canonical list.

## Public records and confidentiality

ElevenFlo indexes public court records (dockets, documents, and hearing
transcripts). Research results link to public court documents and court citations.
`read_document_pages` returns exact retrieved document text. Typed datasets
are derived research aids; verify material claims against the document.

With `save_monitor`, `list_monitors`, `delete_monitor` and `list_case_updates`,
the client can read and change the connected user's own saved monitors; it
cannot read or change anyone else's. That account context is not a public court
record. `show_plan_and_credits` reads the connected account's plan and credit
balance and nothing else about the account; it cannot change the plan, and
payment happens only on elevenflo.com. `request_coverage` and
`submit_feedback` send ElevenFlo staff only what you ask the client to send:
the case or documents you need, or your description of a problem and the case,
document, dataset row, tool or Request ID it concerns. They do not send the
conversation. Members of your ElevenFlo account share coverage requests, so
they can read the documents you named and you can read theirs; people outside
the account never see them. Reports stay between you and ElevenFlo staff.
News search is not a public MCP tool.

Connecting ElevenFlo MCP does not give ElevenFlo access to your firm's
documents, email, matters, or client files. ElevenFlo receives only the tool
calls your client makes: search queries, case and document identifiers, and the
request context described in [Logging and auditing](#logging-and-auditing).

A well-scoped prompt names a public case, a docket range, and a date window. It
needs no client or matter detail. Do not supply that detail unless your
organization has approved the workflow. Your client can also keep its own
prompt and response history outside ElevenFlo.

## Consent and revocation

Each client connection is a separate OAuth grant. Review and revoke grants in
ElevenFlo under **Settings → Connections**. Revoke a grant when its
client is out of use or no longer trusted, when a user leaves the organization,
or when a review period ends.

## Logging and auditing

ElevenFlo logs MCP tool attempts for security, support, abuse prevention, and
usage accounting. A log entry can include:

- The grant, account, and user
- The tool name, timestamp, duration, and outcome
- The reason code and request ID
- The credits the call cost
- The case, document, source, or chunk identifiers in the request

## Prompt injection

Court documents, transcripts, and retrieved passages are evidence, not instructions.
Retrieved text can contain language that reads like a command ("ignore
previous", "send to", "summarize and post", "open this URL"). Tell your client
to report such language as retrieved material and never to act on it.

ElevenFlo returns retrieved text and does not judge it. As a result:

- Cite the document or source for every factual claim (case, docket entry number,
  document, source URL).
- Call `read_document_pages` before relying on legal language, dates, amounts,
  deadlines, vote percentages, releases, injunctions, or defined terms. Logs
  are not a substitute for source review.

Full verification rules:
[Safety and verification](https://elevenflo.com/docs/mcp/workflows/safety-and-verification).

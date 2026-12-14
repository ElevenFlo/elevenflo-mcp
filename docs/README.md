# ElevenFlo MCP Customer Docs

ElevenFlo MCP connects your client to ElevenFlo's chapter 11 and restructuring
research over a hosted, remote MCP endpoint:

```text
https://elevenflo.com/mcp
```

Authentication uses ElevenFlo web-app sign-in, OAuth 2.1, PKCE, and explicit
consent. The tool set is research tools plus monitor management: case lookup,
docket research, court-document search and exact text, document
relationships, structured-dataset search and aggregation, and saved
monitors whose changes `list_case_updates` reads.

- [Before you connect](quickstart.md)
- [Verify the connection](verify.md)
- Client setup (per client): [Claude Code](client-claude-code.md) · [Claude Desktop](client-claude-desktop.md) · [Codex CLI](client-codex-cli.md) · [ChatGPT](client-chatgpt.md) · [Harvey](client-harvey.md) · [Microsoft 365 Copilot](client-microsoft-365-copilot.md) · [Gemini](client-gemini.md) · [Other clients](client-other.md)
- Workflows: [Overview](workflows.md) · [Daily case brief](workflow-daily-case-brief.md) · [First-day motions triage](workflow-first-day-filings-triage.md) · [DIP and cash-collateral terms](workflow-dip-cash-collateral-terms.md) · [Post-confirmation reports](workflow-post-confirmation-reports.md) · [Professional fee benchmarking](workflow-professional-fee-benchmarking.md) · [Claim transfers and court dispositions](workflow-claim-transfers-objections.md) · [Automation](workflow-automation.md) · [Safety and verification](workflow-safety-and-verification.md)
- [Tool catalog](tool-catalog.md)
- [Pay as an agent](agent-purchases.md)
- [Permissions and data access](permissions-and-data-access.md)
- [Troubleshooting](troubleshooting.md)
- [Support](support.md)

The tool catalog describes the tools. In your signed-in connector, use
`list_datasets` to see the datasets available to your account.
Scheduling, notifications, email drafts, and client-side storage belong to
your client, not to ElevenFlo MCP.

Claude users can connect from the
[ElevenFlo listing in Claude's connector directory](https://claude.ai/directory/connectors/elevenflo);
the [Claude Desktop page](client-claude-desktop.md) covers the custom-connector
fallback. ChatGPT users should start with the
[published ChatGPT listing](https://chatgpt.com/plugins/elevenflo)
unless using Developer Mode for a private or organization-managed connection.
Harvey users can connect through
[Harvey's Connector Library](https://www.harvey.ai/platform/connector-library)
(see the [Harvey page](client-harvey.md)).

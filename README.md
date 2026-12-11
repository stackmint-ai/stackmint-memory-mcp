# Stackmint Memory

**Shared AI memory with ready-to-run Packs for your sales pipeline, follow-ups and bug triage, in Claude, ChatGPT, Gemini, Cursor and Slack.**

What Claude saves, ChatGPT, Gemini, Cursor and Slackbot can read. Each deal, commitment or issue is one record with a link to where every fact came from, and changes to protected fields wait for a person to approve them in Stackmint Memory.

## Start with a ready-to-run Pack

| Pack | What it runs |
|---|---|
| AI-Native Revenue Engine | Account research, qualification, legal review, pricing approvals and customer handoff, with shared evidence. |
| Commitments & Follow-up Radar | Who promised what, checked against the latest evidence, with one human-reviewed follow-up prepared. |
| Product Intake, Bug Triage & Release Ops | Customer intake and incidents turned into deduplicated issues, release trains and reviewed changelogs. |
| Customer Support & SLA Desk | Support cases prioritized with account context, with sensitive replies routed through human sign-off. |
| ATS & Candidate Integrity Suite | Applicants qualified against job-relevant requirements, with a defended shortlist for hiring managers. |
| Brand, Content & Launch Governance | Campaign briefs, brand and claim checks, and approval of exact launch copy. |
| Vendor, Security & Spend Governance | Vendor security and data-access reviews, contract checks and spend exceptions routed to Finance. |

Ask your assistant: "Preview the Commitments & Follow-up Radar Pack for my Space." It shows what the Pack adds, installs it only after you confirm, and saves its processes as drafts.

## How it works

Find decisions, commitments, and work records in the Stackmint Memory Spaces you authorize, with links to saved sources. Create or update typed records with facts and evidence you supply. Preview Starter Packs and install them into an authorized Space with new processes saved as drafts. Owners and Admins who grant the schema permission can also create collections and fields and save process drafts. New accounts get a Free workspace with one labelled sample record. OAuth grants are limited to the selected Spaces and your role, and a read-only grant lists only read-only tools. Publish processes and review changes that require human sign-off in Stackmint.

Stackmint Memory is a hosted remote MCP server. There is nothing to install or run locally: connect your assistant to the URL below and sign in with OAuth. You choose which Memory Spaces each connection may use, and you can revoke it at any time in Stackmint Memory.

- Server URL: `https://mcp-memory.stackmint.ai/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth 2.1 with PKCE. Clients register automatically (Client ID Metadata Documents or dynamic client registration). No API keys.
- Registry name: `ai.stackmint/memory`

## Connect

**Cursor**: install Stackmint Memory from the Cursor Marketplace, or add this to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "stackmint-memory": { "url": "https://mcp-memory.stackmint.ai/mcp" } } }
```

**Gemini CLI**:

```sh
gemini extensions install https://github.com/stackmint-ai/stackmint-memory-mcp
```

**Claude Code**:

```sh
claude mcp add --transport http stackmint-memory https://mcp-memory.stackmint.ai/mcp
```

**OpenAI Codex**:

```sh
codex mcp add stackmint-memory --url https://mcp-memory.stackmint.ai/mcp
```

**VS Code, Cline and other MCP clients**: add a remote Streamable HTTP server with the URL above and complete the OAuth sign-in when the client asks.

A first sign-in creates a free Stackmint Memory account and workspace. Full setup steps for each assistant: https://memory.stackmint.ai/agents

## Try it

- Find the sample decision about the delivery review date in Decisions and give me its record link and source.
- Save the decision I provide in the Decisions collection, with its source link.
- Preview what the Commitments & Follow-up Radar Pack would add to my selected Space.

## Screenshots

![Claude, ChatGPT, Copilot and Cursor reading and writing the same Shared Space records, each with its source](assets/screenshots/01-shared-memory-for-every-agent.png)

![Connect Claude, ChatGPT, Cursor, Codex or any MCP client with the remote URL and OAuth](assets/screenshots/02-connect-any-mcp-client.png)

![Private Spaces save instantly; conflicting edits in Shared Spaces wait for named sign-off, and every write is logged](assets/screenshots/03-governed-sign-off-and-audit.png)

![Seven Starter Packs with Collections, processes, dashboards and documents](assets/screenshots/04-starter-packs.png)

![Free, Pro and Team plans](assets/screenshots/05-pricing.png)

## What the tools can do

A connection lists only the tools its grant allows. Read-only tools declare `readOnlyHint`. Every tool that writes declares `destructiveHint`, so your assistant asks before it runs one. Publishing processes, approving protected changes and deleting records stay in the Stackmint Memory browser app.

## Support, privacy and terms

- Website: https://stackmint.ai/en/memory
- Support: https://stackmint.ai/en/contact (support@stackmint.ai)
- Privacy policy: https://stackmint.ai/en/privacy
- Terms of service: https://stackmint.ai/en/terms

This repository holds the connection manifests for Stackmint Memory. The server itself is operated by Stackmint Inc..

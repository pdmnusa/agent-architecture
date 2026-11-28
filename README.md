# Agent architecture — Pedro OS

How a Brazilian law and advisory practice runs on a team of specialized AI agents.

**[Open the agent constellation →](https://pdmnusa.github.io/agent-architecture/)** (interactive 3D map, with a cinema mode)

## The idea

One generalist assistant forgets, invents and drifts. Pedro OS splits the work into ~70 narrow agents, each with one job, a trigger that says when to call it, and the same non-negotiable rules:

1. **Primary sources or nothing.** Every fact, statute or precedent is checked in a public source and cited; otherwise it is marked "not confirmed".
2. **Credentials come from a registry.** Agents may only claim about the author what an evidence registry proves.
3. **Humans own the irreversible.** Sending, publishing, pushing and filing always wait for explicit approval.
4. **Deliverables people can read.** PDF, Word or web pages — never raw markdown.
5. **Subagents do not call subagents.** An agent ends by naming the next agent and its input; the main session orchestrates.

## The fronts

| Front | What the agents do |
|---|---|
| Command & decisions | Priorities, decision ledger, weekly strategic council, dormant-project monitor |
| Memory | Single memory curator, coherence guardian, daily capture, evidence registry |
| Authority (Brazil) | Editorial system, newsletter, SEO articles, channel writers, performance ledger |
| International | Essays and short form for the US books |
| Legal practice | Case intake, docket intake, legal research, drafting, independent risk review, thesis radar |
| Advisory | Contract analysis, corporate structuring, partner-conflict resolution, succession, culture, proposals, due diligence |
| Books & products | Product architecture, editorial review, manuscript comments, publisher tracking |
| Remand | Legal multi-system panels (see remand-architecture) |
| Operations | Routine health checks, secret scanning, GitHub curation, Claude↔Codex sync, prospect research |

## Safety rails that run in code

- **Lint on every push:** each agent must have a trigger, a source-verification rule, no retired product or price, no relative vault path, no secret and no personal ID number.
- **Private agents never leave the laptop:** agents that touch personal or client matters are listed in a deny-list and blocked by CI.
- **Secret guard before any push:** a dedicated agent scans staged files and history and returns CLEARED or BLOCKED.
- **Newsletter guard:** an edition only goes to people who subscribed, with a veto window — checked by an agent before every send.

## A lesson worth sharing

In our setup, backup folders kept inside `~/.claude/agents` were picked up as live agents and shadowed the current ones (observed in practice, November 2026). Keep backups outside the agents directory.

---
© Pedro D. Miranda. Architecture notes shared for reference; agent prompts are not published here.

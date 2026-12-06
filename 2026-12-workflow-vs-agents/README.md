# Workflow tool, Claude, or both?

*My notes from comparing 7 automation platforms with just letting Claude do the job. December 6, 2026. Personal findings, not a benchmark.*

I build a lot with Claude Code, and the question I kept hearing was "n8n or Zapier?", and lately "or just Claude?". So I spent the weekend reading pricing pages, changelogs, security advisories and docs for the main automation platforms, and comparing them with running Claude as an agent. Numbers in square brackets point to [sources.md](sources.md). The long version, with the evidence for every score, is in [full-report.md](full-report.md).

## My rule of thumb

**Use a workflow tool when you know the steps.** Form to CRM to Slack, the same path every time. You know the cost of a run before it happens, and anyone can read the flow.

**Use Claude fully agentic when you can't write the steps down.** Fixing a failing build, digging through a codebase, research. The path changes every run, and that's where an agent earns its cost.

**Use both for most real work.** The workflow owns the trigger, routing and delivery. Claude owns the one step that needs judgment, like reading a messy email. A person approves before anything gets written.

This is the same advice as Anthropic's [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents): find the simplest solution that works, and add complexity only when it pays off [115]. Microsoft's Agent Framework docs say the same, and add that a plain function beats an agent when one will do [100].

## Why not make everything an agent?

**Cost.** Workflow tools charge per unit of work, so a run costs about the same every time. Agents charge per token, so a run costs whatever the agent decides to do. From the list prices (my own arithmetic):

| One run of... | Cost |
|---|---|
| A 5-step Zapier Zap (Pro, 2,000 tasks) | about $0.12 [52] |
| An n8n workflow, any number of steps (Starter) | about 0.008 EUR [5] |
| A short Claude Haiku 5.5 call (5,000 tokens in, 500 out) | about $0.00075 [112] |
| A one-hour Claude Opus 5.5 Managed Agents session (Anthropic's own example) | $0.43 to $0.58 [112] |

A single short model call is cheaper than a platform step. A long agent session costs far more than any fixed workflow run.

**Security.** OWASP's Top 10 for agentic apps puts goal hijack and tool misuse first [113]. A fixed workflow limits what injected text can do. An agent with broad tools is exactly that attack surface. This is the problem I built [toolcanary](https://github.com/arvindrajut/toolcanary) to test.

**Debugging.** A workflow has a run history you can replay. An agent's path is different every time.

## When I do hand Claude the whole job

- **Repository work:** triage, fixes and refactors through Claude Code or its GitHub Action. Changes arrive as pull requests, so git, review and tests come for free [108].
- **Developer-owned automation with an open-ended step:** the Claude Agent SDK in my own infrastructure [104][105].
- **Long scheduled agent jobs, where data rules allow Anthropic hosting:** Claude Managed Agents, with a per-run budget cap. It is still in beta and not eligible for Zero Data Retention or a HIPAA BAA [106].

## How the two connect: MCP

Zapier, n8n and Make all run as MCP servers now, so an agent written in code can call their connectors as tools [8][9][10]. It works the other way too: n8n and Copilot Studio can call an agent as one step in a workflow [15][3]. My advice is to expose only the few workflows the agent needs, not the whole account, and to require approval for anything that writes.

## The platforms, ranked

I scored each platform 1 to 5 on six weighted criteria. The scores are my judgment from the cited facts. I found no reproducible independent benchmark of these tools [1], and review sites blocked automated access [13]. Any gap under 0.20 is a tie.

| Rank | Platform | Weighted score (of 5) | Best for |
|---|---|---|---|
| 1 | n8n | 4.00 | Developer teams that want self-hosting and flat per-run pricing |
| 2 | Power Automate + Copilot Studio | 3.85 | Companies already in Microsoft 365 (strongest governance) |
| 3 (tie) | UiPath | 3.70 | Enterprise RPA and legacy desktop apps |
| 3 (tie) | Activepieces | 3.70 | The MIT-licensed, cheapest option |
| 5 | Zapier | 3.55 | Non-technical teams (largest app catalog) |
| 6 | Make | 3.50 | Visual builders who need EU data zones |
| 7 | Workato | 3.15 | Enterprise iPaaS (no published prices) |

Weights: workflow 20%, AI and agents 20%, reliability and security 20%, price 15%, integrations 15%, self-hosting 10%. The per-criterion scores are in [full-report.md](full-report.md#n8n-and-microsoft-finish-015-apart-still-a-tie).

**My pick is n8n**, on one condition: use n8n Cloud, or patch it weekly and keep the editor off the internet. It had 22 critical security advisories, all published between December 2025 and May 2026, and one is on CISA's list of exploited vulnerabilities [6][7]. None have been rated critical since May 13, 2026 [6]. If your company already lives in Microsoft 365, pick Microsoft instead.

## Things that surprised me

- **Lock-in cuts both ways.** OpenAI removed its visual Agent Builder on November 30, 2026, about 14 months after launch [11]. Pipedream Workflows shuts down on March 31, 2027 [12]. Hosted agent platforms carry the same risk in principle.
- **"Visual vs code" is no longer "workflow vs agent".** Every major agent framework now ships workflow building blocks, and every workflow platform has added agent steps [99][100][101].
- **Zapier MCP calls start costing 1 task each on January 5, 2027** [52].
- **Approval gates are not enough on their own.** n8n's own approval mechanism has had a bypass [21]. Giving the agent fewer tools does more.

## Limits

- The scores are my judgment, not measurements. Change a weight and the order in the middle band changes.
- Everything is as of December 6, 2026, from public pages. Prices and features move fast.
- Where a vendor's claim could not be checked against a primary source, the full report marks it "not verified".

## Files

- [full-report.md](full-report.md): the full write-up, with the evidence behind every score.
- [sources.md](sources.md): all 117 sources, accessed 2026-12-06.

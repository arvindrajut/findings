# n8n and Microsoft lead a crowded field

*As of 6 December 2026. Numbers in square brackets point to the Sources list at the end and in [sources.md](sources.md). Anything marked "not verified" could not be confirmed from a primary source and should be treated as unconfirmed.*

On six weighted criteria, **n8n (4.00 out of 5) and Microsoft Power Automate with Copilot Studio (3.85) finish in a practical tie at the top**. UiPath and Activepieces (3.70 each), Zapier (3.55) and Make (3.50) form a middle band within 0.20 of each other, and Workato (3.15) trails. These scores are my judgment, derived from the cited facts. They are not measured values, and no reproducible independent benchmark of these platforms exists [1]. Microsoft leads on governance: its data policies can block individual MCP servers, and every new agent gets an Entra identity [2][3]. n8n leads on workflow depth, has had MCP in both directions since April 2025, and bills per whole-workflow execution [4][5]. It also carries the heaviest vulnerability record of the ranked tools: **22 critical advisories since 2025, one of them in CISA's Known Exploited Vulnerabilities catalog** [6][7]. All 22 were published between December 2025 and May 2026, with none since 13 May 2026; later advisories are rated high or lower [6]. My overall pick is n8n, which also has the top score, for teams that run it on n8n Cloud or patch it weekly. It does not tie you to one vendor's tenant. Inside a Microsoft 365 tenant, pick Microsoft. For the second question, build a mix: keep triggers, routing and delivery deterministic, use an agent only for the open-ended step, and join the two through MCP, which Zapier, n8n and Make all expose [8][9][10]. Code-first agents (Claude Agent SDK, Managed Agents) win when developers own the automation and need git, tests and tracing. Visual platforms win when non-developers maintain it. Two retirements of hosted builders show the lock-in risk: OpenAI's Agent Builder was removed on 30 November 2026, and Pipedream Workflows shuts down on 31 March 2027 [11][12]. Hosted agent harnesses carry the same risk in principle.

## Six criteria, weighted, scored by judgment

Each ranked platform gets a score from 1 (weak) to 5 (strong) on six criteria. The weighted total is the sum of each score times its weight, so the maximum is 5.00.

| Criterion | Weight | What earns a 5 |
|---|---|---|
| Workflow capability | 20% | Branching, loops, error handling, sub-workflows, data stores, and RPA where relevant |
| AI and agent support (incl. MCP and human-in-the-loop) | 20% | Agent steps, MCP as client and server, approval gates, with GA features counting more than previews |
| Reliability and security | 20% | Audited certifications, SSO and audit logs, data residency, admin governance, a clean incident and vulnerability record |
| Pricing and value | 15% | Published prices, a predictable billing unit, low cost at typical volume |
| Ecosystem and integrations | 15% | Connector count (vendor-claimed), MCP reach, community and adoption signals |
| Self-hosting and control | 10% | A self-hosted edition, a permissive license, on-premises or air-gapped options |

**The scores are my judgment derived from the cited facts, not measured values.** Two kinds of evidence that would make them firmer do not exist in usable form. No independent, reproducible benchmark of task success, speed or cost per run was found; the blog comparisons that do exist show no method and contradict each other [1]. User-review sites returned HTTP 403 to automated access, so no G2 or Capterra ratings are used [13].

A one-point change on a 20% criterion moves a total by 0.20. Treat any gap smaller than that as a tie.

## n8n and Microsoft finish 0.15 apart, still a tie

| Rank | Platform | Workflow (20%) | AI/agent (20%) | Reliability/security (20%) | Pricing/value (15%) | Ecosystem (15%) | Self-hosting (10%) | Weighted total |
|---|---|---|---|---|---|---|---|---|
| 1 | n8n | 5 | 5 | 2 | 4 | 4 | 4 | **4.00** |
| 2 | Power Automate + Copilot Studio | 4 | 5 | 4 | 3 | 4 | 2 | **3.85** |
| 3 (tie) | UiPath | 5 | 4 | 4 | 1 | 3 | 5 | **3.70** |
| 3 (tie) | Activepieces | 3 | 4 | 3 | 5 | 3 | 5 | **3.70** |
| 5 | Zapier | 4 | 4 | 4 | 2 | 5 | 1 | **3.55** |
| 6 | Make | 4 | 3 | 4 | 4 | 4 | 1 | **3.50** |
| 7 | Workato | 4 | 4 | 3 | 1 | 4 | 2 | **3.15** |

The table resolves into three bands. n8n and Microsoft tie at the top, with opposite profiles: Microsoft gains 0.40 on reliability and security (4 against n8n's 2), and n8n gains 0.55 back on workflow, price and self-hosting (my own arithmetic from the table). UiPath, Activepieces, Zapier and Make sit within 0.20 of each other, so their order inside that band is within judgment noise. UiPath is the deepest enterprise stack, with no public price for its agent tiers; Activepieces is the cheapest, most open option with less proven depth; Zapier and Make are both SaaS-only, which caps them on control. Workato trails, mainly because it publishes no prices.

## Seven platforms, ranked, with the evidence behind each score

### 1. n8n: the strongest builder's tool, with the heaviest patch load

n8n bills per **workflow execution, whatever the number of steps**: Starter is 20 EUR per month for 2,500 executions and Pro is 50 EUR for 10,000, both on annual billing. The 667 EUR Business plan (40,000 executions) is self-hosted only, and the Community Edition is free [5]. Its Sustainable Use License allows use "for your own internal business purposes" but is not an OSI open-source license, so, read literally, it does not allow reselling or white-labeling without a separate agreement [14].

Its AI support is the oldest and broadest among the workflow tools. n8n added an MCP Client Tool and an MCP Server Trigger in version 1.88.0 on 10 April 2025 [4]. Human approval before an AI agent runs specific tools arrived in 2.6 (26 January 2026), standalone Agents in 2.40 (21 September 2026, still Preview), and the n8n Assistant builder in July 2026 (Preview) [15]. The 3.x line is now stable at 3.4.4 (4 December 2026). It requires Docker, cuts the Code node timeout from 5 minutes to 1, and 1.x support ends on 31 December 2026 [15][16].

The ecosystem score reflects mindshare more than catalog size. n8n has **213,220 GitHub stars, about 8 times Activepieces' 25,911** (my own arithmetic) [17][18]. Its integration count is inconsistent: the directory header says 3,071 entries while the marketing copy says "2,000+" [19].

Security is where n8n loses. Its repository published **246 advisories from April 2025 to 6 December 2026 (14 in 2025, 232 in 2026), 22 of them critical**, mostly sandbox escapes and remote code execution [6]. All 22 criticals were published between December 2025 and May 2026, with none since 13 May 2026; advisories since then have been rated high or lower, though volume remains high [6]. CVE-2025-68613, an expression-injection RCE, was added to CISA KEV on 11 March 2026 [7], and CVE-2026-21858 scores CVSS 10.0 for unauthenticated file access [20]. Even its approval feature has had a flaw: a Send-and-Wait HMAC bypass allowed unauthenticated approval of waiting executions [21]. Enterprise controls are gated high: SSO starts at the 667 EUR Business plan, audit logging is Enterprise-only [5], and multi-main high availability is Enterprise-only [22]. n8n says it aligns to SOC 2 with annual independent audits but does not state Type I or II [23].

### 2. Power Automate with Copilot Studio: the deepest governance, inside Microsoft's tenant

Power Automate has the only full public price list among the enterprise tools: **Premium at $15 per user per month, Process at $150 per bot per month, and Hosted Process at $215 per bot per month**, all paid yearly [24]. Copilot Studio is billed in Copilot Credits at **$200 per pack of 25,000 credits per month**. The unit changed from "messages" to Copilot Credits on 1 September 2025, unused credits do not carry over, and going over capacity can lead to "service denial" [25][26]. The pay-as-you-go price per credit is not on the public pages (not verified). That opacity, plus several stacked meters, is why pricing scores 3.

The agent features are the broadest of any vendor here. Agent-to-agent (A2A) connections went GA in April 2026 and computer use went GA in May 2026 [3]. Agents on the standard harness support MCP tools and resources (not prompts) [27]. Since October 2026, agents can also be published as MCP servers or A2A agents, but that channel is still in preview, as is the new "Copilot harness" (production-ready preview since June 2026) [3]. A "request information" human-in-the-loop action arrived in preview in November 2025 [3].

Governance carries Microsoft's reliability and security score. Power Platform data policies can classify and block connectors, individual actions and MCP servers across Power Apps, Power Automate and Copilot Studio, usually within an hour and at most 24 hours [2]. Every new agent has had an automatic Entra Agent ID since July 2026, and Agent 365 added central governance in August 2026 [3]. Microsoft says its Azure Integration Services (not Power Automate) was named a Leader in the 2026 Gartner Magic Quadrant for iPaaS [28], and secondary press reports Microsoft (for Agent 365) as a Leader in Gartner's first AI Agent Management Platforms quadrant (not verified against Gartner) [29]. Its certification list for these products was not fetched (not verified), and no search was made for Power Platform or Copilot Studio CVEs or incidents. **Microsoft's security score is therefore capped at 4 until its certifications and vulnerability record are checked.**

The ecosystem claim is inconsistent: the same product page says "more than 1,000" and "more than 1,400" connectors [30]. There is no self-hosted edition. On-premises systems are reached through the on-premises data gateway and desktop flows on your own machines [31].

### 3 (tie). UiPath: the enterprise RPA and on-premises agent stack, priced by quote

UiPath publishes only two prices: Community (free) and **Basic, "Starting at $25 per month" with 2 robots**. Standard and Enterprise, where agents and document extraction live, are "Contact Sales", and Basic is marked "evolving" [32]. That earns the lowest pricing score.

Everything else is strong. UiPath made two MCP server types GA in Orchestrator in November 2025 [33], launched the Maestro Flow orchestration canvas on 19 August 2026 [34], and on 23 September 2026 made coding agents GA, added an MCP Connector to Integration Service, and announced LLM-as-Judge guardrails [35]. Among the enterprise suites, it is the only one with **a full self-hosted platform that includes the agentic stack**: Automation Suite on Linux, EKS, AKS or OpenShift, with Linux support for agents arriving in September 2026 [36][35]. New features ship to cloud first [36], and the air-gapped claim is marketing copy (not verified) [37].

Its trust page shows SOC 2, ISO 27001, HIPAA and FedRAMP logos with no dates [38]. UiPath says it was a Leader in the 2025 Gartner RPA quadrant for the seventh year [39] and a Leader in Gartner's Business Orchestration and Automation Technologies (BOAT) quadrant [40] (both vendor-sourced). It reported **$1.998B ARR** for the quarter ended 31 October 2026 [41]. It publishes no connector count, which holds ecosystem at 3.

### 3 (tie). Activepieces: the MIT option with the cheapest SSO and low entry pricing

Activepieces charges per run, not per step: **Free gives 1,000 credits a month, Plus is $20 for 10,000, and Team is $200 for 50,000 with SSO included**, with overage at $0.007 per credit. A run is 1 credit, an AI step costs the model price in credits, and each agent tool call is 1 credit [42]. Its core is **MIT licensed**. Code in the `ee` directories needs a paid license in production, though it is free for development and testing [43][44].

Its 2026 releases were heavily agent-focused: approval actions for Gmail, Outlook, Teams and Telegram (0.78.0) [45]; OAuth on its MCP endpoints so Claude Code can use it (0.81.0, 2 April 2026) [46]; a platform-wide MCP server with server-side approval for destructive actions (0.83.0) [47]; and an MCP client piece plus a guard against instructions hidden in external data (0.86.3, 17 July 2026) [48].

The ecosystem claim is inconsistent: the pieces page says 778 pieces with 7,037 actions, while the README still says "200+" and "280+" [49][50]. It has 25,911 GitHub stars [18]. On security, it published 9 advisories, including one critical (an unauthenticated Bull-Board queue dashboard, fixed in 0.84.1) and one high-severity cross-tenant code-injection flaw [51]. Its "SOC 2 Type 2 audited" claim appears only in the pricing FAQ [42]. Workflow scores 3 because the notes show less evidence of mature branching and error handling than for n8n or Make.

### 5. Zapier: the widest catalog and easiest start, at the highest published unit price

Zapier bills per **task**, meaning each successful action step. Triggers, filters, paths, formatters and looping are free [52]. **Pro starts at $19.99 per month (annual) for 750 tasks, 2,000 tasks cost $49, and Team starts at $69.** Overage runs up to 2.5 times the base rate on monthly plans [52]. Per unit, that is the most expensive of the published prices here.

Its MCP server is the largest: **"10,000+ apps and 90,000+ triggers and actions"** (vendor-claimed), with credentials kept by Zapier and out of the model [8]. MCP calls are free until 5 January 2027 and then cost 1 task each [52][53]. Zapier is folding its standalone Agents product into "AI by Zapier", billed in tasks, where non-default models cost 1, 3 or 5 tasks per AI step [54]. Agent-built "Next Gen Zaps" are in public beta [55], and guest reviewers for approval steps arrived in December 2025 [56].

Zapier holds **SOC 2 Type II and SOC 3**, stores data on AWS in the US only, and does not claim ISO 27001 [57]. A search summary of its Enterprise Agreement FAQ says it offers no HIPAA BAA (not verified) [58]. Its largest recorded incident ran about 37 hours on 20 to 21 October 2025 during an AWS disruption, and "about 89% of polls were skipped" [59]. It claims **10,673+ apps** [60] and was the only workflow tool in Stack Overflow's 2025 agent-orchestration question, used by 11.8% of the 3,758 people who answered it [61]. No self-hosted option is described on its security page [57].

### 6. Make: visual depth and EU data zones, with agent features still arriving

Make replaced "operations" with **credits at a 1:1 ratio** in 2025, with plan prices unchanged [62]. Its dollar prices did not render in the fetched pricing page. Third-party pages put Core at about $9 to $12 per month for 10,000 credits on annual billing, and they disagree with each other (not verified) [63][64]. Agents cost 1 credit per operation plus token-based credits when they use Make's own AI Provider [65].

The workflow toolkit is mature. It includes credit-free error-handler modules (Rollback, Break, Resume, Commit, Ignore), routers, and up to 1,000 data stores per organization [66]. The agent story is half delivered. At Waves '25 in October 2025, Make listed its MCP server and client, and its own AI Provider, as available on all plans [10]. Waves '26 (20 October 2026) shipped agent orchestration and audit logs for agents and MCP, but still lists **MCP toolboxes, human-in-the-loop and agent evals as "coming soon"** [67].

Make holds **SOC 2 Type II, SOC 3 and ISO 27001** and gives Enterprise customers a 99.5% uptime commitment [68]. It offers EU1, EU2, US1 and US2 data zones, but choosing an EU zone "does not automatically mean every request gets processed and stays in the EU": Maia and OpenAI models run in the US [69]. SSO is Enterprise-only [68]. US2 executions were down for about 22 hours on 10 to 11 March 2026, including backlog (my own calculation from the status-page timestamps) [70]. Its app count is inconsistent across pages, from "3,500+" down to "more than 1,000" [71][66]. Its security page describes no self-hosted option [68].

### 7. Workato: the analysts' iPaaS leader, opaque on price

Workato publishes **no prices**: every edition says "Get a quote", and two of the editions are now named around MCP (Business MCP, Enterprise MCP), alongside Workato ONE [72]. It claims 1,200+ pre-built connectors [72]. It announced an "Enterprise MCP Platform" on 1 October 2025 with Anthropic among the launch partners, and an Enterprise MCP Registry with "60+ pre-built servers" in July 2026. Both details come from search-result excerpts of the press releases [73][74].

Analyst standing is its strongest card. Workato says it was a Leader in Gartner's iPaaS quadrant for the eighth consecutive time in 2026 [75] and a Visionary in the 2025 BOAT quadrant [76] (both vendor-sourced). It is SaaS only, with on-premises agents for connectivity and "Virtual Private Workato" as an add-on [72]. Its SOC 2 and ISO certifications and its human-in-the-loop features could not be verified, which holds reliability at 3. With confirmed certifications and a quote in hand, an enterprise buyer would likely score it higher than this table does.

## Advisory counts measure disclosure as much as danger

Raw vulnerability counts need care. A high count partly reflects an open, active disclosure program and a large codebase. Multi-tenant SaaS products rarely get public CVEs at all, because the vendor fixes the service and there is nothing for customers to patch. That point is the research team's observation, not a sourced statistic; the KEV catalog itself contains no Zapier, Make, Workato or Power Automate entry [7]. "No CVEs" for Zapier, Make, Workato or Power Automate is therefore not evidence that they are more secure.

The strongest independent signal is presence in CISA's KEV catalog, which lists vulnerabilities confirmed as exploited in the wild.

| Product | GitHub advisories (all time) | Critical, 2025 to 2026 (sum of per-year counts) | CISA KEV entries | Note |
|---|---|---|---|---|
| n8n | 246 | 22 | 1 (CVE-2025-68613) | All 22 criticals published December 2025 to May 2026, none since 13 May 2026; most need an authenticated workflow editor [6][7] |
| Flowise | 130 | 41 | 0 | CVE-2025-59528 exploited in the wild per press [77][78] |
| Langflow | 40 | 19 | 6 | One (CVE-2025-3248) has known ransomware use [79][7] |
| Activepieces | 9 | 1 | 0 | Critical was an unauthenticated admin dashboard [51] |
| Zapier, Make, Workato, Power Automate, UiPath | not applicable (closed source) | not checked | 0 | KEV matching was by keyword, so a Microsoft CVE filed under a generic product name could be missed [7] |

Two details sharpen the n8n picture. Censys counted about **103,476 potentially vulnerable n8n instances** for CVE-2025-68613 on 22 December 2025 (secondary report via search summary; not verified) [80]. Sources also disagree on that CVE's severity: the GitHub CNA scores it 9.9, NVD scores it 8.8 [81]. The practical reading: self-hosting an open-source builder makes you responsible for patching on the vendor's release cadence, which for n8n in 2026 meant about weekly.

## Six other tools fall out on licensing, shutdowns or exploits

| Tool | Status | Reason, with source |
|---|---|---|
| Gumloop | Also considered | A well-funded SaaS agent builder ($50M Series B, March 2026) [82]. Pro is $37 per month for 20,000 credits, there is no free tier, and agent runs bill tokens, tool calls, compute and an 8% orchestration fee [83]. No self-hosting, and its SOC 2 and approval features are not verified. |
| Dify | Also considered | Strong open LLM-app builder (162,488 stars) [84] with two-way MCP since v1.6.0 [85] and a Human Input node [86]. Its modified Apache 2.0 license forbids multi-tenant use without written permission [87]. Cloud starts at $590 per workspace per year [88]. It is an LLM-app tool, not a general integration platform. CVEs not checked. |
| Langflow | Excluded for exposed production use | MIT and popular (157,118 stars) [89], now under IBM via DataStax [90], but **6 CISA KEV entries**, including CVE-2025-3248, an unauthenticated RCE [7][91]. |
| Flowise | Excluded | Owned by Workday since 14 August 2025 [92], with no pushes to its repository since 13 August 2026 [93]. CVE-2025-59528 (CVSS 10.0, RCE in the CustomMCP node) was reported exploited in April 2026 as its third exploited flaw [94][78]. |
| Pipedream | Excluded for new workflow builds | "Workflows and String are shutting down on March 31, 2027"; the Connect API continues [12]. Workday signed to acquire it on 19 November 2025; the deal's closing is not verified [95]. |
| OpenAI Agent Builder | Excluded (retired) | Removed from the OpenAI platform from 30 November 2026; OpenAI points users to the Agents SDK [11][96]. |

Lindy, Relay.app, Tray.ai and Google's agent workflow products were not researched. Their absence is a coverage gap, not a judgment.

## Where the sources disagree

| Topic | Conflict | How this report handles it |
|---|---|---|
| Make credit switch date | Release-note metadata shows 5 August 2025 with "As of today"; the pricing page says 27 August [62][66] | Most likely announced early August and live 27 August 2025; not verified |
| n8n integration count | "2,000+" in marketing copy vs 3,071 directory entries [19] | Both reported; neither independently counted |
| Zapier SSO tier | Pricing page puts SAML SSO on Team and Enterprise; security page says Enterprise [52][57] | Unresolved; confirm with Zapier before buying Team for SSO |
| Microsoft connector count | "More than 1,000" vs "more than 1,400" on one page [30] | Both reported |
| Activepieces counts | 778 pieces vs README "200+" and "280+" [49][50] | Both reported |
| Zapier MCP cost after 5 January 2027 | Pricing page and docs say 1 task per call [52][53]; a help-center search summary said 2 (not verified) | 1 task used |
| Make MCP toolboxes | A search summary dates them to 10 February 2026 [97]; Waves '26 calls them "coming soon" [67] | Treated as not yet shipped |
| CVE-2025-68613 severity | CNA 9.9 vs NVD 8.8 [81] | Both reported |
| n8n advisory total | One research note's summary says 233 advisories across 2025 to 2026; the per-year counts in both notes sum to 246 [6] | 246 used |
| Gartner BOAT edition | Gartner's inaugural BOAT quadrant was published in October 2025 with 20 vendors including n8n [98]; UiPath's reprint describes a 14 September 2026 edition as the reference [40] | The September 2026 edition is most likely the second; not verified |

## Conclusion for part one: the best platform for each job

| Use case | Best fit | Why | Runner-up |
|---|---|---|---|
| Developer team that wants to self-host | n8n | Free Community Edition, per-execution billing, MCP client and server since 2025 [5][4] | Activepieces |
| Non-technical business users | Zapier | 10,673+ apps, free built-in logic steps, agent features in the same editor [60][52][54] | Make, for visual users who want cheaper units |
| Microsoft 365 shop | Power Automate + Copilot Studio | $15 per user Premium, tenant-wide data policies that cover MCP, Entra identities for agents [24][2][3] | n8n |
| Enterprise RPA and legacy desktop apps | UiPath | Self-hosted Automation Suite with the agentic stack, BOAT Leader (vendor-claimed) [35][40] | Power Automate Process ($150 per bot) [24] |
| Enterprise iPaaS | Workato | Eight straight Gartner iPaaS Leader placements (vendor-claimed), MCP gateway and registry [75][74] | Microsoft (Azure Integration Services is a claimed iPaaS Leader) [28] |
| Open-source MIT option | Activepieces | MIT core, $20 per month for 10,000 credits, an MCP server that Claude Code and other clients can use [43][42][46][50] | None comparable in this set |
| EU data residency on SaaS | Make | EU1 and EU2 zones plus ISO 27001, with the caveat that some AI processing leaves the EU [69][68] | n8n Cloud, hosted in the EU [23] |

**Overall pick: n8n.** It has the top score (4.00 against Microsoft's 3.85), but the 0.15 gap is inside the 0.20 tie rule, so portability is what settles it. Of the two leaders, n8n is the one that runs anywhere, does not require a vendor's identity tenant, and bills a whole multi-step workflow as one execution [5]. It also has the longest-running two-way MCP support of the workflow tools [4], which matters for part two. The condition is firm: run it on n8n Cloud, or keep a weekly patch cadence, put it behind authentication, and never expose the editor to the internet [6][7]. If your company already lives in Microsoft 365, Microsoft's governance outweighs portability and it becomes the pick.

## Workflow platform, Claude Code, or both?

"Visual platform versus code" is no longer the same question as "workflow versus agent". Every major agent framework now ships both explicit workflow primitives and autonomous agent primitives [99][100][101]. Meanwhile every workflow platform above has added agent steps. The real choices are who owns the automation, how it is billed, and where approvals and credentials live. Adoption is real but uneven: 57.3% of respondents to LangChain's survey of agent builders have agents in production, and quality is the top barrier (32%) [102].

### The code-first options run from library to hosted harness

| Option | What it is | Who hosts it | Key limits |
|---|---|---|---|
| Claude API with Tool Runner | SDK helper that runs your tools in a loop and manages conversation state (beta) [103] | You | No built-in approval; Anthropic's docs point to a manual loop when you need human approval or custom logging [103] |
| Claude Agent SDK | Claude Code's tools, agent loop, hooks, subagents, MCP and permissions as a Python or TypeScript library [104] | You (Docker, Modal, Kubernetes) | One session is one CLI subprocess; suggested start is 1 GiB RAM, 5 GiB disk, 1 CPU; no top-level session timeout [105]. Third-party products must use API-key auth, not claude.ai login, unless approved [104] |
| Claude Managed Agents | Anthropic hosts the harness and a per-session sandbox (or you supply the sandbox); versioned agents, cron deployments, vaults, permission policies [106][107] | Anthropic | Beta. Not eligible for Zero Data Retention or a HIPAA BAA [106] |
| Claude Code headless and GitHub Action | `claude -p` with JSON output, or `anthropics/claude-code-action@v1`, built on the Agent SDK, triggered by mentions, events or cron [104][108] | GitHub runners or your CI | No shell or GitHub API access until granted with `--allowedTools`; GitHub disables schedules in public repos after 60 days of inactivity [108] |
| OpenAI Agents SDK | Python library with handoffs, guardrails, tracing, human-in-the-loop and MCP; other models through adapters [109] | You | Defaults to OpenAI's Responses API [109] |
| LangGraph | Low-level graph runtime with durable execution and human-in-the-loop interrupts [101] | You, or LangSmith Agent Server | Hosted pricing not verified |
| Google ADK | Python, TypeScript, Go, Java and Kotlin; sequential, loop, parallel and graph workflows; MCP and A2A; action confirmations [99] | You, Cloud Run, GKE or Google's Agent Runtime | Not assessed in depth |
| Microsoft Agent Framework | Successor to Semantic Kernel and AutoGen; .NET, Python, Go (preview); tool approval, graph workflows, MCP [100] | You | GA status per language not verified |

The split that matters inside code-first is build versus host. Tool Runner, the Agent SDK and the non-Anthropic frameworks are libraries you must host, monitor and secure. Managed Agents removes hosting and adds the things workflow platforms always had: scheduling, a credential store, approval policies and run history [107][110][111].

### Per-execution and per-token meters cross over at session length

Workflow platforms charge per unit of work: Zapier per task, n8n per execution, Make per credit [52][5][62]. The cost of one run is known in advance. Code-first agents charge per token plus a small runtime fee, so cost per run depends on how many turns the agent takes and how much context it carries.

Anthropic publishes one worked example. **A one-hour Managed Agents coding session on Claude Opus 5.5, with 50,000 input and 15,000 output tokens, costs $0.20 + $0.30 + $0.08 runtime = $0.58. With 40,000 of the input tokens served from cache, it costs $0.428** [112]. The runtime fee is $0.08 per session-hour, charged only while the session is running [112]. For a self-hosted Agent SDK container, Anthropic estimates about $0.05 per hour and says tokens usually cost an order of magnitude more [105].

The following comparison is the my own arithmetic from the list prices cited, not a vendor example:

| Item | Calculation (my own) | Cost per run |
|---|---|---|
| Zapier Pro, 2,000 tasks | $49 / 2,000 = about $0.025 per task, so five action steps | about $0.12 [52] |
| n8n Starter, 2,500 executions | 20 EUR / 2,500, any number of steps | about 0.008 EUR [5] |
| Short Claude Haiku 5.5 call, 5,000 in and 500 out | $0.10 and $0.50 per million tokens | about $0.00075 [112] |
| One-hour Opus 5.5 Managed Agents session | Anthropic's own example above | $0.43 to $0.58 [112] |

The ranges overlap. A short, single-model step is cheaper as a direct API call than as platform tasks. A long, multi-turn session on a top model costs far more than any fixed workflow run. A mix pays both meters: an LLM step inside a platform adds token cost through the platform's AI pricing (1, 3 or 5 Zapier tasks per AI step; token credits on Make's AI Provider) or through your own API key [54][65]. Zapier MCP calls from an external agent will also start costing 1 task each on 5 January 2027 [52].

### Each side owns a different half of the operational work

| Dimension | Workflow platform | Code-first agent |
|---|---|---|
| Versioning and testing in git | Often a paid tier: n8n Git version control starts at the 667 EUR Business plan [5]; Activepieces Git Sync is on Ultimate [42]; Zapier added draft and published versions for Agents in beta [56] | Native: code review, unit tests, pull requests. The GitHub Action delivers changes as PRs [108]. Managed Agents pins a deployment to an agent version and can be defined in Terraform [107] |
| Observability | Built-in run history; n8n added OpenTelemetry tracing in 2.15 [15]; Make added Scenario Run Replay [10] | Agent SDK exports OpenTelemetry, with prompt text excluded by default [105]; Managed Agents keeps full event history and webhooks [106] |
| Credentials | Platform credential store; Zapier MCP keeps credentials out of the model [8] | You build an egress proxy (Anthropic's recommendation for the Agent SDK) [105], or use Managed Agents vaults, which swap secrets in at egress so the agent never sees them [110] |
| Approval gates | n8n tool approvals [15]; Activepieces server-side approval [47]; Zapier guest reviewers [56]; Make's is "coming soon" [67] | Managed Agents defaults MCP tools to `always_ask` [111]; Agent SDK permissions and hooks [104]; Tool Runner needs a hand-written loop [103] |
| Who maintains it | Non-developers can | Developers only |
| Lock-in | Proprietary flow formats; Pipedream Workflows is shutting down [12] | Model-agnostic frameworks port across providers; Managed Agents is Anthropic-specific and still beta [106] |
| Security surface | The platform's own vulnerabilities (see n8n, Langflow above); a fixed path limits what injected text can do | You own sandboxing; an agent with broad tools is exactly the goal-hijack and tool-misuse surface |

Security deserves its own note. OWASP's Top 10 for Agentic Applications, published 9 December 2025, puts **Agent Goal Hijack (ASI01) and Tool Misuse (ASI02)** first, followed by Identity and Privilege Abuse, Agentic Supply Chain, Unexpected Code Execution, Memory and Context Poisoning, Insecure Inter-Agent Communication, Cascading Failures, Human-Agent Trust Exploitation and Rogue Agents [113]. The MCP specification says hosts must get explicit user consent before invoking any tool and should treat tool descriptions as untrusted unless the server is trusted, but the protocol itself cannot enforce this [114]. In Stack Overflow's 2025 survey, 81% of developers said they have security or privacy concerns about AI agents [61]. Approval gates help, but they are not enough alone: n8n's own approval mechanism has had a bypass [21]. Least privilege on the tools does more.

The lock-in lesson cuts both ways. OpenAI launched its visual Agent Builder on 6 October 2025 and removed it on 30 November 2026, about 14 months later (my own arithmetic). It also told developers to move prompts into code and retired its hosted Evals product [11][96]. Hosted, beta agent harnesses, including Managed Agents, carry the same retirement risk in principle.

### Recommended approach as of December 2026

Anthropic's "Building effective agents" remains the best guide. Its core advice is "finding the simplest solution possible, and only increasing complexity when needed". Many applications need only a single well-built LLM call. Use workflows when tasks are well defined and need predictability. Use agents for open-ended problems where model-driven decisions are worth the added cost, latency and compounding errors. Start with the LLM APIs directly, because frameworks can hide prompts and make debugging harder [115]. Microsoft's Agent Framework docs give the same split, and add that a plain function beats an agent when one will do [100].

Applied to the tools in this report, that gives five rules:

| Situation | Build it as | Why |
|---|---|---|
| Deterministic integration between SaaS apps, maintained by business users | A workflow platform, with an AI step only where text needs judgment | Predictable per-run cost and maintenance without developers |
| Developer-owned automation with an open-ended step (triage, research, code changes) | Code-first: the Agent SDK in your own infrastructure, or the Claude Code GitHub Action for repository work | Git, review, tests and tracing come free [108][105] |
| Scheduled, long-running agent jobs where data rules allow Anthropic hosting | Managed Agents with a per-run budget cap and vaults | Cron, versioning and credential isolation without running servers [107][110] |
| An agent that must act across many SaaS apps | Agent in code, actions through a platform's MCP server, with writes set to require approval | Reuses the platform's connectors and credential store while keeping agent logic in git [8][9][111] |
| Regulated data that needs Zero Data Retention or a HIPAA BAA | Not Managed Agents; self-host the Agent SDK or use an on-premises platform such as UiPath Automation Suite | Managed Agents is ineligible for ZDR and BAA [106][36] |

**MCP is the bridge that makes the mix practical.** The current specification is dated 28 July 2026, and Anthropic donated the protocol to the Agentic AI Foundation under the Linux Foundation on 9 December 2025 [114][116]. Both directions work today. A code-first agent can call a narrow set of pre-built workflow actions as tools. A workflow can call an agent as one step: n8n's "Message an Agent" node does this, and Copilot Studio added an agent node for agent flows in March 2026 [15][3]. Expose only the specific workflows the agent needs, not the whole account. That is least privilege applied to ASI02.

Two limits apply to this bridge. Make's scenario-run MCP calls time out at about 25 to 40 seconds (partially verified) [117], and n8n in queue mode must route all MCP traffic to a single replica [9]. Long-running workflow steps therefore fit poorly as synchronous MCP tools. Trigger them asynchronously and poll for the result.

## Conclusion

The ranking matters less than the seam between tools. In December 2026 a platform's value increasingly depends on how well it acts as an MCP server for outside agents and as an MCP client for outside tools, because that seam decides whether you can keep agent logic in code you own and treat connectors as replaceable. n8n, Activepieces, Make and UiPath already work in both directions [4][48][10][33][35], and Microsoft does with its server side still in preview [3]. Make is still shipping the governance pieces (MCP toolboxes, human-in-the-loop) [67].

The second takeaway is that security work moves rather than disappears. Self-hosting an open-source builder hands you a vendor-paced patch cycle. Building code-first hands you sandboxing, secrets and approvals. Buying SaaS hands you a vendor whose flaws you will rarely see as CVEs. Pick the burden your team can actually carry. Several dates will change parts of this answer soon: n8n 1.x support ends on 31 December 2026, Zapier MCP calls start costing tasks on 5 January 2027, and Pipedream Workflows shuts down on 31 March 2027 [16][52][12].

## Sources

All sources were accessed on 2026-12-06, as recorded in the research notes.

1. Make vs Zapier vs n8n comprehensive comparison. Automation Atlas. https://automationatlas.io/guides/make-vs-zapier-vs-n8n-comprehensive-comparison/. Accessed 2026-12-06. Note: search snippet; methodology not shown; low quality.
2. Data policies. Microsoft Learn. https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention. Accessed 2026-12-06. Note: updated 2026-10-16.
3. What's new in Copilot Studio. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-copilot-studio/whats-new. Accessed 2026-12-06. Note: updated 2026-12-04.
4. Release n8n@1.88.0. n8n on GitHub. https://github.com/n8n-io/n8n/releases/tag/n8n%401.88.0. Accessed 2026-12-06.
5. n8n pricing. n8n. https://n8n.io/pricing/. Accessed 2026-12-06.
6. n8n security advisories. n8n on GitHub. https://github.com/n8n-io/n8n/security/advisories. Accessed 2026-12-06. Note: counted via the GitHub advisory API.
7. Known Exploited Vulnerabilities catalog (JSON feed v2026.12.04). CISA. https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json. Accessed 2026-12-06.
8. Zapier MCP. Zapier. https://zapier.com/mcp. Accessed 2026-12-06. Note: vendor-claimed counts.
9. MCP Server Trigger node. n8n (docs). https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-langchain.mcptrigger/. Accessed 2026-12-06.
10. Waves '25 product releases. Make blog. https://www.make.com/blog/waves-make-product-releases-2025. Accessed 2026-12-06. Note: published 2025-10-16.
11. Introducing AgentKit (with 2026-06-03 editor's note). OpenAI. https://openai.com/index/introducing-agentkit/. Accessed 2026-12-06.
12. Pipedream pricing (docs). Pipedream. https://pipedream.com/docs/pricing.md. Accessed 2026-12-06.
13. n8n reviews. G2. https://www.g2.com/products/n8n/reviews. Accessed 2026-12-06. Note: returned HTTP 403; no data collected.
14. n8n LICENSE.md (Sustainable Use License v1.0). n8n on GitHub. https://github.com/n8n-io/n8n/blob/master/LICENSE.md. Accessed 2026-12-06.
15. n8n release notes. n8n (docs). https://docs.n8n.io/release-notes/. Accessed 2026-12-06.
16. Introducing n8n v3. n8n blog. https://blog.n8n.io/introducing-n8n-v3. Accessed 2026-12-06.
17. Repository metadata, n8n-io/n8n. GitHub REST API. https://api.github.com/repos/n8n-io/n8n. Accessed 2026-12-06. Note: queried 2026-12-06 05:21 UTC.
18. Repository metadata, activepieces/activepieces. GitHub REST API. https://api.github.com/repos/activepieces/activepieces. Accessed 2026-12-06.
19. n8n integrations directory. n8n. https://n8n.io/integrations/. Accessed 2026-12-06. Note: vendor-claimed counts.
20. CVE-2026-21858. NIST National Vulnerability Database. https://nvd.nist.gov/vuln/detail/CVE-2026-21858. Accessed 2026-12-06.
21. GHSA-728h-pmr2-7cgh: Send-and-Wait HMAC bypass. n8n on GitHub. https://github.com/n8n-io/n8n/security/advisories/GHSA-728h-pmr2-7cgh. Accessed 2026-12-06.
22. Queue mode. n8n (docs). https://docs.n8n.io/hosting/scaling/queue-mode/. Accessed 2026-12-06.
23. n8n security. n8n. https://n8n.io/legal/security/. Accessed 2026-12-06.
24. Power Automate pricing. Microsoft. https://www.microsoft.com/en-us/power-platform/products/power-automate/pricing. Accessed 2026-12-06.
25. Copilot Studio pricing. Microsoft. https://www.microsoft.com/en-us/microsoft-365-copilot/pricing/copilot-studio. Accessed 2026-12-06.
26. Copilot Studio licensing. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-copilot-studio/billing-licensing. Accessed 2026-12-06. Note: updated 2026-11-17.
27. Extend your agent with Model Context Protocol. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-copilot-studio/agent-extend-action-mcp. Accessed 2026-12-06. Note: updated 2026-11-20.
28. Microsoft named a Leader in 2026 Gartner Magic Quadrant for iPaaS. Microsoft Azure blog. https://azure.microsoft.com/en-us/blog/?p=50088. Accessed 2026-12-06. Note: vendor-sourced.
29. Gartner unveils inaugural Magic Quadrant for AI Agent Management. CX Today. https://cxtoday.com/gartner-unveils-inaugural-magic-quadrant-for-ai-agent-management. Accessed 2026-12-06. Note: secondary; search snippet; not verified against Gartner.
30. Power Automate product page. Microsoft. https://www.microsoft.com/en-us/power-platform/products/power-automate. Accessed 2026-12-06. Note: vendor-claimed counts.
31. On-premises data gateway (Power Automate). Microsoft Learn. https://learn.microsoft.com/en-us/power-automate/gateway-reference. Accessed 2026-12-06.
32. UiPath pricing. UiPath. https://www.uipath.com/pricing. Accessed 2026-12-06.
33. Orchestrator release notes, November 2025. UiPath (docs). https://docs.uipath.com/orchestrator/automation-cloud/latest/release-notes/november-2025. Accessed 2026-12-06. Note: via search snippets.
34. UiPath launches Maestro Flow. UiPath newsroom. https://www.uipath.com/newsroom/uipath-launches-maestro-flow. Accessed 2026-12-06.
35. UiPath platform updates (23 September 2026). UiPath newsroom. https://www.uipath.com/newsroom/uipath-platform-updates-fusion. Accessed 2026-12-06.
36. On-premises platforms. UiPath (docs). https://docs.uipath.com/overview/other/latest/overview/on-premises-platforms. Accessed 2026-12-06.
37. UiPath Automation Suite. UiPath. https://www.uipath.com/product/automation-suite. Accessed 2026-12-06. Note: search snippet; air-gap claim not verified.
38. Trust and Security. UiPath. https://www.uipath.com/legal/trust-and-security. Accessed 2026-12-06.
39. UiPath named a Leader in 2025 Gartner Magic Quadrant for RPA. Business Wire (UiPath press release). https://www.businesswire.com/news/home/20250701663839/en. Accessed 2026-12-06. Note: vendor-sourced; search snippet.
40. Gartner Magic Quadrant for BOAT (vendor reprint). UiPath. https://www.uipath.com/resources/automation-analyst-reports/gartner-magic-quadrant-business-orchestration-automation-technologies. Accessed 2026-12-06. Note: vendor-sourced.
41. UiPath reports third quarter fiscal 2027 financial results. UiPath investor relations. https://ir.uipath.com/news/detail/485/uipath-reports-third-quarter-fiscal-2027-financial-results. Accessed 2026-12-06. Note: published 2026-12-03.
42. Activepieces pricing. Activepieces. https://www.activepieces.com/pricing. Accessed 2026-12-06.
43. Activepieces LICENSE. Activepieces on GitHub. https://github.com/activepieces/activepieces/blob/main/LICENSE. Accessed 2026-12-06.
44. Activepieces packages/ee/LICENSE. Activepieces on GitHub. https://raw.githubusercontent.com/activepieces/activepieces/main/packages/ee/LICENSE. Accessed 2026-12-06.
45. Release 0.78.0. Activepieces on GitHub. https://github.com/activepieces/activepieces/releases/tag/0.78.0. Accessed 2026-12-06.
46. Release 0.81.0. Activepieces on GitHub. https://github.com/activepieces/activepieces/releases/tag/0.81.0. Accessed 2026-12-06.
47. Release 0.83.0. Activepieces on GitHub. https://github.com/activepieces/activepieces/releases/tag/0.83.0. Accessed 2026-12-06.
48. Release 0.86.3. Activepieces on GitHub. https://github.com/activepieces/activepieces/releases/tag/0.86.3. Accessed 2026-12-06.
49. Activepieces pieces directory. Activepieces. https://www.activepieces.com/pieces. Accessed 2026-12-06. Note: vendor-claimed counts.
50. Activepieces README. Activepieces on GitHub. https://github.com/activepieces/activepieces. Accessed 2026-12-06.
51. Activepieces security advisories. Activepieces on GitHub. https://github.com/activepieces/activepieces/security/advisories. Accessed 2026-12-06.
52. Zapier pricing. Zapier. https://zapier.com/pricing. Accessed 2026-12-06. Note: page describes itself as last updated 2026-12-05.
53. Zapier MCP usage. Zapier (docs). https://docs.zapier.com/mcp/usage. Accessed 2026-12-06.
54. Zapier Agents is now AI by Zapier. Zapier blog. https://zapier.com/blog/zapier-agents-is-now-ai-by-zapier/. Accessed 2026-12-06. Note: publish date not stated.
55. Agent-built Zaps (Next Gen Zaps public beta). Zapier blog. https://zapier.com/blog/agent-built-zaps/. Accessed 2026-12-06. Note: publish date not stated.
56. December 2025 product updates. Zapier blog. https://zapier.com/blog/december-2025-product-updates/. Accessed 2026-12-06.
57. Zapier Security & Compliance. Zapier. https://zapier.com/security-compliance. Accessed 2026-12-06.
58. Zapier Enterprise Agreement FAQ. Zapier. https://zapier.com/legal/enterprise-agreement-faq. Accessed 2026-12-06. Note: search summary; not verified.
59. Status incident, 20 to 21 October 2025. Zapier status page. https://status.zapier.com/incidents/01K80888CFE3SR935VVYKWGHTM. Accessed 2026-12-06.
60. Zapier app directory. Zapier. https://zapier.com/apps. Accessed 2026-12-06. Note: vendor-claimed count.
61. 2025 Developer Survey: AI. Stack Overflow. https://survey.stackoverflow.co/2025/ai. Accessed 2026-12-06.
62. Introducing credits: new billing unit live in Make. Make Help Center. https://help.make.com/introducing-credits-new-billing-unit-live-in-make. Accessed 2026-12-06.
63. Make pricing explained. Jet Admin. https://www.jetadmin.io/blog/make-pricing/amp/. Accessed 2026-12-06. Note: third party; search summary; not verified.
64. Make pricing. Zapier blog (competitor). https://zapier.com/blog/make-com-pricing/. Accessed 2026-12-06. Note: third party; search summary; not verified.
65. Credit usage for AI agents. Make Help Center. https://help.make.com/credit-usage-for-ai-agents. Accessed 2026-12-06.
66. Make pricing. Make (Celonis). https://www.make.com/en/pricing. Accessed 2026-12-06. Note: dollar prices did not render in fetched text.
67. Waves '26: the glass box for the agentic era. Make blog. https://www.make.com/blog/waves26-the-glass-box-for-the-agentic-era. Accessed 2026-12-06. Note: published 2026-10-20.
68. Make security. Make (Celonis). https://www.make.com/en/security. Accessed 2026-12-06. Note: page may be stale (search tool metadata, not verified).
69. AI providers and data zones in Make. Make Help Center. https://help.make.com/ai-providers-and-data-zones-in-make. Accessed 2026-12-06.
70. Status incident: executions on us2.make.com not working. Make status page. https://status.make.com/incidents/d4rf4b977c1s. Accessed 2026-12-06.
71. Make integrations. Make (Celonis). https://www.make.com/en/integrations. Accessed 2026-12-06. Note: vendor-claimed count.
72. Workato pricing. Workato. https://www.workato.com/pricing. Accessed 2026-12-06.
73. Workato delivers industry's first enterprise MCP platform for AI agents. Business Wire (Workato press release). https://www.businesswire.com/news/home/20251001259763/en. Accessed 2026-12-06. Note: search-result excerpt; full text not opened.
74. Workato Enterprise MCP Registry announcement. Business Wire (Workato press release). https://www.businesswire.com/news/home/20260716488768/en/. Accessed 2026-12-06. Note: search-result excerpt; full text not opened.
75. Workato named a Leader in the 2026 Gartner Magic Quadrant for iPaaS for the 8th consecutive time. Business Wire (Workato press release). https://www.businesswire.com/news/home/20260318294684/en/Workato-Named-a-Leader-in-the-2026-Gartner-Magic-Quadrant-for-iPaaS-for-the-8th-Consecutive-Time. Accessed 2026-12-06. Note: vendor-sourced; search snippet.
76. Gartner Magic Quadrant for BOAT 2025. Workato blog. https://workato.com/the-connector/gartner-magic-quadrant-boat-2025. Accessed 2026-12-06. Note: vendor-sourced; search snippet.
77. Flowise security advisories. FlowiseAI on GitHub. https://github.com/FlowiseAI/Flowise/security/advisories. Accessed 2026-12-06.
78. Flowise AI agent builder under active exploitation. The Hacker News. https://thehackernews.com/2026/04/flowise-ai-agent-builder-under-active.html?m=1. Accessed 2026-12-06.
79. Langflow security advisories. Langflow on GitHub. https://github.com/langflow-ai/langflow/security/advisories. Accessed 2026-12-06.
80. Critical n8n flaw could enable arbitrary code execution. Security Affairs. https://securityaffairs.com/186036/hacking/critical-n8n-flaw-could-enable-arbitrary-code-execution.html. Accessed 2026-12-06. Note: search summary; not verified.
81. CVE-2025-68613. NIST National Vulnerability Database. https://nvd.nist.gov/vuln/detail/CVE-2025-68613. Accessed 2026-12-06.
82. Gumloop lands $50M from Benchmark. TechCrunch. https://techcrunch.com/2026/03/12/gumloop-lands-50m-from-benchmark-to-turn-every-employee-into-an-ai-agent-builder/. Accessed 2026-12-06.
83. Credits. Gumloop (docs). https://docs.gumloop.com/core-concepts/credits. Accessed 2026-12-06.
84. Repository metadata, langgenius/dify. GitHub REST API. https://api.github.com/repos/langgenius/dify. Accessed 2026-12-06.
85. Dify v1.6.0: built-in two-way MCP support. Dify blog. https://dify.ai/blog/v1-6-0-built-in-two-way-mcp-support. Accessed 2026-12-06. Note: dated 2025-07-10.
86. Human Input node. Dify (docs). https://docs.dify.ai/en/use-dify/nodes/human-input. Accessed 2026-12-06.
87. Dify LICENSE. LangGenius on GitHub. https://raw.githubusercontent.com/langgenius/dify/main/LICENSE. Accessed 2026-12-06.
88. Dify pricing. Dify (LangGenius). https://dify.ai/pricing. Accessed 2026-12-06.
89. Repository metadata, langflow-ai/langflow. GitHub REST API. https://api.github.com/repos/langflow-ai/langflow. Accessed 2026-12-06.
90. IBM to acquire DataStax. IBM newsroom. https://newsroom.ibm.com/2025-02-25-ibm-to-acquire-datastax,-deepening-watsonx-capabilities-and-addressing-generative-ai-data-needs-for-the-enterprise. Accessed 2026-12-06.
91. CVE-2025-3248. NIST National Vulnerability Database. https://nvd.nist.gov/vuln/detail/CVE-2025-3248. Accessed 2026-12-06.
92. Workday acquires Flowise. Workday newsroom. https://newsroom.workday.com/2025-08-14-Workday-Acquires-Flowise,-Bringing-Powerful-AI-Agent-Builder-Capabilities-to-the-Workday-Platform. Accessed 2026-12-06.
93. Repository metadata, FlowiseAI/Flowise. GitHub REST API. https://api.github.com/repos/FlowiseAI/Flowise. Accessed 2026-12-06.
94. CVE-2025-59528. NIST National Vulnerability Database. https://nvd.nist.gov/vuln/detail/CVE-2025-59528. Accessed 2026-12-06.
95. Workday signs definitive agreement to acquire Pipedream. Workday newsroom. https://newsroom.workday.com/2025-11-19-Workday-Signs-Definitive-Agreement-to-Acquire-Pipedream?asPDF=1. Accessed 2026-12-06. Note: deal closing not verified.
96. Deprecations. OpenAI (developer docs). https://developers.openai.com/api/docs/deprecations. Accessed 2026-12-06.
97. Make Help Center 2026 release notes. Make Help Center. https://help.make.com/2026. Accessed 2026-12-06. Note: search summary; not verified.
98. Magic Quadrant for Business Orchestration and Automation Technologies (abstract). Gartner. https://www.gartner.com/en/documents/7072898. Accessed 2026-12-06. Note: search snippet; gartner.com returned HTTP 403.
99. Agent Development Kit. Google. https://adk.dev/. Accessed 2026-12-06.
100. Microsoft Agent Framework overview. Microsoft Learn. https://learn.microsoft.com/en-us/agent-framework/overview/. Accessed 2026-12-06. Note: dated 2026-10-23.
101. LangGraph overview. LangChain (docs). https://docs.langchain.com/oss/python/langgraph/overview. Accessed 2026-12-06.
102. State of Agent Engineering. LangChain. https://www.langchain.com/state-of-agent-engineering. Accessed 2026-12-06. Note: survey run 2025-11-18 to 2025-12-02; page shows 2026-06-12.
103. Tool runner. Anthropic (Claude Platform docs). https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner. Accessed 2026-12-06.
104. Agent SDK overview. Anthropic (Claude Code docs). https://code.claude.com/docs/en/agent-sdk/overview. Accessed 2026-12-06.
105. Hosting the Agent SDK. Anthropic (Claude Code docs). https://code.claude.com/docs/en/agent-sdk/hosting. Accessed 2026-12-06.
106. Managed Agents overview. Anthropic (Claude Platform docs). https://platform.claude.com/docs/en/managed-agents/overview. Accessed 2026-12-06.
107. Scheduled deployments. Anthropic (Claude Platform docs). https://platform.claude.com/docs/en/managed-agents/scheduled-deployments. Accessed 2026-12-06.
108. Claude Code GitHub Actions. Anthropic (Claude Code docs). https://code.claude.com/docs/en/github-actions. Accessed 2026-12-06.
109. OpenAI Agents SDK. OpenAI. https://openai.github.io/openai-agents-python/. Accessed 2026-12-06.
110. Vaults. Anthropic (Claude Platform docs). https://platform.claude.com/docs/en/managed-agents/vaults. Accessed 2026-12-06.
111. Permission policies. Anthropic (Claude Platform docs). https://platform.claude.com/docs/en/managed-agents/permission-policies. Accessed 2026-12-06.
112. Pricing. Anthropic (Claude Platform docs). https://platform.claude.com/docs/en/about-claude/pricing. Accessed 2026-12-06.
113. OWASP Top 10 for Agentic Applications. OWASP GenAI Security Project. https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/. Accessed 2026-12-06. Note: published 2025-12-09.
114. Model Context Protocol specification (2026-07-28). Model Context Protocol. https://modelcontextprotocol.io/specification/latest. Accessed 2026-12-06.
115. Building effective agents. Anthropic engineering. https://www.anthropic.com/engineering/building-effective-agents. Accessed 2026-12-06. Note: published 2024-12-19.
116. Donating the Model Context Protocol and establishing the Agentic AI Foundation. Anthropic. https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation. Accessed 2026-12-06. Note: details partly from search summary.
117. Make MCP server. Make Developer Hub. https://developers.make.com/mcp-server/make-mcp-server. Accessed 2026-12-06. Note: search summary, partially verified.

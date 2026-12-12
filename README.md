# biotech-diligence-agents

**12 AI agents that run diligence on a biotech or medtech company and hand back an investment memo with sources.**

![Dashboard](docs/dashboard.png)

> This repo is a showcase: architecture, screenshots and design notes. The source is private.
> Every company, number and finding in the screenshots is synthetic.

## The problem

Diligence on an early-stage life sciences company means reading the science, the patents, the FDA precedents,
the trial registry, the payer landscape, the team and the cap table, then writing it all up. Done well, that's
a couple of weeks of specialist work per company. Most of it is gathering and cross-checking, which is exactly
the part agents are good at.

## What it does

- **Intake from a pitch deck.** Upload a deck and the system extracts company, products, indications and deal
  context into an 8-step intake form you can review and correct.
- **Data room reading.** Supporting documents are parsed and the claims in them are tagged to the agent that should check them.
- **11 specialist agents, run in dependency order.** Competitive landscape, scientific evidence, patents and IP,
  regulatory pathway, clinical trials, reimbursement, market sizing, team, financials and valuation, risk, and
  key opinion leaders. Each one researches its domain, cites sources and flags data gaps.
- **A 12th agent writes the memo.** It reads all eleven reports and compiles a recommendation, a thesis,
  "what has to be true", key risks and valuation.
- **Live progress and follow-up chat.** Agent status streams to the dashboard in real time, and you can ask
  follow-up questions against the full research set.
- **Quality scoring.** Every agent report gets a structural score (schema completeness, citations) and an LLM-judge
  score (evidence quality, reasoning, specificity), so weak sections are visible before anyone relies on them.

## How it works

Agents run in three tiers. Tier 1 agents need nothing upstream and run in parallel. Tier 2 agents read
Tier 1 output (clinical needs the competitive, science and regulatory reports). The valuation agent runs last
because it needs nearly everyone. The memo compiler then reads the full set.

Exact dependencies: Clinical reads Competitive, Science and Regulatory; Reimbursement and Market sizing read
Competitive and Regulatory; Valuation reads Competitive, Patents, Regulatory and all of Tier 2.

```mermaid
flowchart TD
    D[Pitch deck + data room] --> X[Extraction<br/>8-step intake wizard]
    X --> O[Orchestrator<br/>dependency graph + job queue]
    O --> T1

    subgraph T1[Tier 1 · run in parallel]
      direction LR
      A1[Competitive] ~~~ A2[Science] ~~~ A3[Patents & IP] ~~~ A4[Regulatory]
      A8[Team] ~~~ A10[Risk] ~~~ A11[KOL]
    end

    subgraph T2[Tier 2 · reads Tier 1]
      direction LR
      A5[Clinical] ~~~ A6[Reimbursement] ~~~ A7[Market sizing]
    end

    subgraph T3[Tier 3 · reads Tiers 1-2]
      A9[Financial & valuation]
    end

    T1 --> T2 --> T3 --> M[Agent 12 · memo compiler]
    M --> UI[Dashboard · research report · memo · chat]

    S[(Public data<br/>SEC EDGAR · openFDA · PubMed<br/>ClinicalTrials.gov · patents · web)] -.-> T1 & T2 & T3
```

**Inside each agent:** a long system prompt (mission, scope, out-of-scope, biotech vs medtech toggles, output
schema, a worked example), a data-gathering step against the right public sources, upstream context from earlier
tiers, one LLM call, and strict schema validation of the JSON that comes back. Failed validation retries; missing
data is reported as a gap with a recommended next step instead of being papered over.

**Models are pluggable.** Claude, GPT, Gemini and a deep-research provider sit behind one interface, and the model can
be chosen per agent. A batch mode sends whole tiers through the Anthropic Batch API when speed matters less than cost.

## Screenshots

| | |
|---|---|
| ![Agents running](docs/agents-running.png) | ![Research report](docs/research-report.png) |
| Tier 1 agents running while Tier 2 waits on its dependencies | Research report: verdict, rationale and narrative per agent, with sources |
| ![Investment memo](docs/investment-memo.png) | ![Dashboard](docs/dashboard.png) |
| Memo compiled by agent 12 from all eleven reports | Completed analysis with confidence and run time per agent |

## Stack

| Layer | Tools |
|---|---|
| App | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4 |
| Data | PostgreSQL with Prisma 7, Redis |
| Orchestration | BullMQ job queue, dependency graph, server-sent events for live progress |
| LLMs | Claude (Anthropic SDK, incl. Batch API), OpenAI, Gemini, deep-research provider |
| Validation | Zod schemas for intake and for every agent's output |
| Documents | PDF, PPTX, DOCX and XLSX parsing; PDF and Word export |
| Auth | NextAuth with password and SSO (OIDC), team-based access |
| Infra | Docker Compose |
| Tests | Jest unit, integration and smoke suites (100+ test files) |

## What I learned

- **Dependency order beats one giant prompt.** Splitting the work into narrow agents with explicit inputs made
  each report better and made failures easy to localize.
- **Schemas are the contract.** Validating every agent's output against a schema is what makes twelve agents
  composable; without it, the memo compiler gets garbage in.
- **Make gaps first-class.** The most useful output is often "here's what we couldn't verify and who to ask",
  so data gaps get their own field instead of a hedge buried in prose.

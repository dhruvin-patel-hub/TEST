# Firm Structure — GovCon Bidding Operation

Nine roles modeling a small government-contracting firm: `principal`
(coordinator) plus 8 department heads covering capture through post-award
delivery. Each role is defined in `.claude/agents/` and also runs as a live,
standing Claude Code session so departments can message each other directly.

## Two ways to use these roles

1. **Ad hoc, in this conversation**: invoke any role with the `Agent` tool
   (`subagent_type: "capture-manager"`, etc.) — spins up, does the task,
   reports back, exits. Good for one-off questions.
2. **Standing sessions ("chats")**: each of the 8 department heads runs as
   its own persistent Claude Code Remote session, tagged `project:main` and
   `role:<name>`. This conversation is the standing `principal`/coordinator
   session. Sessions reach each other via `SendMessage` (peer-to-peer;
   there's no shared chat room) — see "Team Directory & Cross-Communication"
   in each agent file for the addressing convention.

There is no native "Projects" grouping feature exposed to Claude Code (that's
a separate claude.ai product surface) — `project:main` is a **session tag**,
the closest real equivalent: filterable, not a literal container.

```
                        ┌───────────────────┐
                        │     principal      │   Managing Partner
                        │  bid/no-bid, sign-  │   final sign-off,
                        │  off, coordination  │   strategy, capacity
                        └──────────┬─────────┘
           ┌───────────────┬───────┼───────┬───────────────┐
           │               │       │       │               │
  ┌────────▼───────┐ ┌─────▼────┐ ┌▼────────────────┐ ┌────▼──────────────┐
  │ capture-manager │ │ business-│ │ proposal-manager │ │ compliance-       │
  │ finds & scores  │ │ dev-     │ │ owns response    │ │ contracts-officer │
  │ opportunities   │ │ analyst  │ │ lifecycle        │ │ FAR/DFARS/terms   │
  └─────────────────┘ │ competitor│└────────┬─────────┘ └────────────────────┘
                       │ & teaming│         │
                       └──────────┘   ┌─────┴─────┬─────────────────┐
                                       │           │                 │
                            ┌──────────▼──┐ ┌──────▼───────────┐ ┌───▼─────────────────┐
                            │ pricing-    │ │ technical-        │ │ security-compliance- │
                            │ cost-analyst│ │ solutions-        │ │ lead                 │
                            │ cost volume │ │ architect          │ │ NIST/CMMC/data       │
                            │             │ │ technical volume  │ │ handling             │
                            └─────────────┘ └───────────────────┘ └───────────────────────┘
```

## Roles at a Glance

| Worker | Owns | Key ECC skills used |
|---|---|---|
| `principal` | Bid/no-bid, strategy, final sign-off | `ecc:plan`, `ecc:team-builder`, `ecc:growth-log` |
| `capture-manager` | Opportunity pipeline, qualification scoring | `ecc:market-research`, `ecc:deep-research`, `ecc:lead-intelligence` |
| `business-development-analyst` | Competitive intel, teaming, past performance | `ecc:market-research`, `ecc:competitive-platform-analysis`, `ecc:investor-outreach` |
| `proposal-manager` | Compliance matrix, outline, volume assembly, schedule | `ecc:article-writing`, `ecc:content-engine`, `ecc:living-docs-governance` |
| `compliance-contracts-officer` | Solicitation compliance, terms/T&C risk, certifications | `ecc:master-agreement-generator`, `security-review` |
| `pricing-cost-analyst` | Cost volume, basis of estimate, rate tracking | `ecc:finance-billing-ops`, `ecc:project-flow-ops` |
| `technical-solutions-architect` | Technical/management approach, staffing plan | `ecc:architect`, `ecc:code-architect`, `ecc:api-design` (IT scopes) |
| `security-compliance-lead` | Cybersecurity clauses, NIST/CMMC posture, data handling | `ecc:security-scan`, `security-review` |
| `operations-delivery-manager` | Post-award execution, deliverables, CPARS evidence | `ecc:delivery-gate`, `ecc:project-flow-ops`, `ecc:quality-nonconformance` |

## How to Use

```
# Kick off a new opportunity
Agent(subagent_type: "capture-manager", prompt: "Qualify this Sources Sought notice: <text/link>")

# Once principal approves a bid
Agent(subagent_type: "proposal-manager", prompt: "Build the compliance matrix and outline for <solicitation>")

# Anything with legal/contractual exposure
Agent(subagent_type: "compliance-contracts-officer", prompt: "Review these terms before we sign: <doc>")
```

## Honest Limitations

ECC's 292 skills are built for software engineering, not federal acquisition.
Only a handful genuinely transfer (research, writing, docs, general finance/ops
patterns) — each agent file says explicitly which ones and flags where there's
no ECC skill at all (FAR/DFARS mechanics, CMMC assessment, DCAA-compliant cost
accounting, Truth in Negotiations). Those gaps need a licensed attorney,
certified contracts professional, or qualified accountant — this setup does
not replace them, it gives the firm's own team a faster first pass.

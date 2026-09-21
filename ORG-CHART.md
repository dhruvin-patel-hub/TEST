# Firm Structure — GovCon Bidding Operation

Eight Claude Code subagents (`.claude/agents/`) modeling the roles a small
government-contracting firm needs to identify, qualify, and win federal bids.
Invoke any of them directly with the `Agent` tool using its name below, or let
`principal` coordinate the rest.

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

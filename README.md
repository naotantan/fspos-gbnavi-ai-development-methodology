# FSPOS / GBNavi AI Development Methodology

This repository publishes the AI-assisted development method used for FSPOS / GBNavi work, including FSNavi-labeled work items in the same delivery system.

The goal is to disclose the operating model, not application source code. It explains which AI agents are used, why each tool exists, how quality gates work, how evidence is recorded, and how human approval remains the final release authority.

## Core Idea

AI is useful for speed, coverage, and repeatable checks, but it can still produce plausible mistakes. The method therefore treats AI output as work product that must be proven through role separation, evidence, automated checks, and human approval.

The four pillars are:

| Pillar | What it means |
|---|---|
| Role separation | The AI that builds work cannot be the same authority that gives final approval. |
| Evidence | Every claim must point to durable evidence: commit, test result, review note, status snapshot, or handoff. |
| Automated checks | Repeated gate checks are scripted so process drift is caught mechanically. |
| Human approval | A responsible human approves release after evidence and state are aligned. |

## Repository Map

| File | Purpose |
|---|---|
| [docs/full-methodology.md](docs/full-methodology.md) | End-to-end public explanation of the method. |
| [docs/ai-roles.md](docs/ai-roles.md) | AI roles, review roles, and human responsibilities. |
| [docs/workflow-gates.md](docs/workflow-gates.md) | Work package status, gates, and phase ownership. |
| [docs/tool-catalog.md](docs/tool-catalog.md) | Full catalog of scripts and supporting tools, with purpose and rationale. |
| [docs/review-and-testing.md](docs/review-and-testing.md) | Review/test separation, H/M/L findings, and completion rules. |
| [docs/evidence-and-handoff.md](docs/evidence-and-handoff.md) | Evidence files, indexes, handoffs, watcher model, and archive rules. |
| [docs/security-and-disclosure.md](docs/security-and-disclosure.md) | Public disclosure boundary, secret handling, and unsafe publication examples. |
| [docs/source-map.md](docs/source-map.md) | Sanitized source map for the internal materials used to produce this repository. |
| [templates/](templates/) | Reusable public templates for START logs, handoffs, reviews, and gate checks. |

## Method in One Flow

```mermaid
flowchart LR
  Request["Request / Work Package"] --> Scope["Scope and owner alignment"]
  Scope --> Design["Design / Build readiness"]
  Design --> Build["Build"]
  Build --> SelfTest["Self Test"]
  SelfTest --> PreReview["Owner-side third-party pre-review"]
  PreReview --> FormalReview["Formal third-party review"]
  FormalReview -->|Rejected| Build
  FormalReview -->|Approved| WikiClose["Evidence and index closeout"]
  WikiClose --> UserApproval["Human approval"]
  UserApproval --> Release["Release"]
```

## AI Roles at a Glance

| Role | Typical agent | Responsibility |
|---|---|---|
| Owner AI | Claude Code or Codex | Build or document the change and produce self-test evidence. |
| Owner-side pre-reviewer | Separate AI process/role | Review before formal handoff and force all findings to resolution. |
| Review AI | Usually Codex for Claude-origin work | Perform independent delivery-unit review. |
| Senior System Consultant | Review role | Check architecture, data, integration, authorization, tests, and operability. |
| Senior Cabaret Consultant | Review role | Check real field operations, privacy, money-adjacent risk, legal/audit fit, and UX. |
| User | Human owner | Approve release and business decisions AI cannot own. |

## What Is Published

This repository publishes:

- The AI role model.
- The workflow gates.
- The review and testing separation model.
- The script/tool catalog and why each tool exists.
- The evidence and handoff conventions.
- The public safety and disclosure rules.
- Reusable templates for teams that want to adopt the method.

This repository does not publish:

- Customer data.
- Credentials, tokens, private keys, API keys, or paid LLM keys.
- Proprietary application source code.
- Private infrastructure endpoints.
- Raw internal logs that may contain operational identifiers.

## License

Documentation is released under the Creative Commons Attribution 4.0 International license. See [LICENSE](LICENSE).

